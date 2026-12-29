---
layout: post
title: "What State Does an Agent Sandbox Really Hold?"
date: 2026-12-28
---

**TL;DR**

- **An idle agent's "memory state" is close to zero.** The hundreds of MiB that stay resident after a tool call are almost entirely free pages and page cache, and dropping the page cache adds only **1.5–3%** to end-to-end latency.
- **Linux itself brings a lot of memory overhead.** Free page reporting is limited by its 2 MiB granularity and its timing, so it cannot clean up well. DAX adds metadata of its own. And beyond the user's state, an 8 GiB microVM still carries **163 MiB of kernel metadata that is hard to get rid of**, 128 MiB of it `struct page`.
- **Agents give us a chance to rebuild the whole system stack.** Cloud computing went from selling virtual machines to selling abstract "compute" with serverless, which let providers reach higher utilization. With agents, users move from delivering code to typing prompts, and that opens up far more room to optimize.

## Introduction

As everyone knows, to give an agent a clean, isolated place to run, we usually give each agent its own sandbox. And as everyone also knows, most agent workloads consume resources in an extremely bursty way: the agent does a little work once every few seconds or tens of seconds of model inference, goes silent as soon as it finishes, and then waits for the model again until the next tool call arrives.

From the system's point of view, CPU usage is a series of spikes that rise and fall with each command and each tool call. Memory is the exact opposite: whether or not the agent is working, it sits steadily on hundreds of MiB. (See [this DeepSeek DSec figure, which I have cited countless times](#dsec).)

Clearly, the most common setup today, a dedicated microVM for every agent session, is extremely inefficient for this kind of workload. Anyone with a bit of cloud background who sees it will probably slap their thigh in excitement: unpredictable arrivals, short executions. Isn't this the serverless / FaaS (Function as a Service) model we know by heart? Just schedule by tool call and release the memory when nobody is using it, and utilization goes through the roof, right?

In practice, though, people who attempt this optimization fall roughly into two camps. One camp is very cautious. Google's Substrate, for example, offers Actor and Worker abstractions that decouple the sandbox's lifecycle from the agent's, in the hope of raising cluster utilization. But when it comes to storing memory state, what it supports is still a straight memory snapshot, hundreds of MiB to several GiB, restored when needed.

The other camp is extremely aggressive. The Qoder team, for example, shared their Serverless Harness, which throws away all memory state in the gaps while the AI thinks.

"Boss, boss, why would throwing away memory be a problem?" the young engineer, fresh out of school, eagerly asked DeepSeek.

"Ah, young one," said the wise Fat Fish, stroking its tail, "much of the beauty of serverless comes from workloads being stateless. But what this sandbox keeps in memory is precisely the state the agent needs to run."

"What is the state an agent needs?" The young engineer's eyes shone with a thirst for knowledge.

"Uh... uh..." The Fat Fish looked a little embarrassed. "That... I'm not so sure either."

**So between two tool calls, what state is there, really?**

## What State Does an Agent Need to Keep?

If we think about the state in an agent sandbox from first principles, it falls roughly into three kinds.

The first is persistent state: the code files the agent modified, the research report it generated for the user, and so on.

The second is what we call external state: the agent called an API to send an email for you, or bought you a bubble tea on a delivery app. This state is not stored locally at all. It lives in the external services the agent interacts with.

The third is memory state: a server the agent started, or some in-memory configuration it changed. This state must be kept between steps, or the agent will have a hard time carrying on.

Of these, memory state is the only one we need to worry about. Persistent state is usually saved as files, and we have mature architectures that store files cheaply, with almost none of the sandbox provider's precious memory and compute. External state is an age-old problem in distributed systems and has to be managed together with the external services, so we leave it aside for now.

So we designed an experiment to study this question. The figure below shows the memory of three agents as they solve Multi-SWE-bench tasks. Each agent runs in its own Cloud Hypervisor (CLH) microVM, driven by our beloved Fat Fish (the flash edition), and after every tool call we scan the memory of the entire microVM:

![Memory of the microVM after each tool call, for three tasks](/assets/img/agent-state/memory-over-calls.png)

The first thing you may notice is the difference between languages. Both `cli` (Go) and `fmt` (C++) jump sharply partway through, when the agent has finished editing code and starts compiling and running tests. `django` is a Python project whose tests run interpreted, so its resource usage is much milder. But all three tasks have one thing in common: **between tool calls, there is basically no memory state at all.** Once a tool call ends, two things always make up the vast majority of memory: **free pages** and the **page cache**. The free pages come from anonymous memory released when the tool's processes exit, and the page cache is what the operating system keeps in memory to speed up file access. The sliver of process memory and kernel objects left in the figure is basically small resident processes such as the shell, plus the kernel's own odds and ends.

At this point you may be thinking: you called everyone here just to say that? Who doesn't know that memory is freed when a command finishes? Isn't this exactly what the well-worn combination of free page reporting and DAX page cache sharing already solves? Why not just throw away all the memory between tool calls and be done with it?

Not so fast. Look at the next figure. Our further analysis exposes a fundamental mismatch between today's system abstractions and the way agents execute. On the same three trajectories, we compared an always-on sandbox with three ways of reclaiming memory:

1. Default free page reporting (FPR);
2. Free page reporting plus a page cache shared through pmem/DAX;
3. Our extreme baseline: at the end of every call, manually drop the page cache and trigger free page reporting.

![Host memory an idle sandbox holds under four configurations](/assets/img/agent-state/reclaim.png)

The results are quite surprising.

First, default free page reporting alone simply cannot clean up the free pages a tool call leaves behind. The reason hurts: Linux reports free pages in **contiguous 2 MiB blocks** by default. But the pages freed at the end of a tool call are mixed into the same 2 MiB blocks as live page cache and kernel objects. As long as even a few live pages are pinned in a block, the whole block cannot be reported, and it just sits there taking up space on the host.

DAX + pmem is even more interesting. This approach, widely used in RL training environments, comes with a sizable metadata cost of its own. On the `cli` trajectory it does squeeze 200 MiB of page cache down to about 50 MiB, but then it brings in about 50 MiB of metadata. What it saves with the left hand, it gives back with the right.

And when we go to the extreme, forcibly dropping the page cache at every tool call boundary and then reporting free pages, the page cache that clogged the 2 MiB blocks is gone, and the fragmented free pages instantly join into whole blocks and are swept away. The memory of the entire virtual machine is finally squeezed down to that little pinch of process memory and kernel objects...

Wait, what is that red block at the bottom, **more than 160 MiB** of it?

> PS: Dropping the whole page cache on every call sounds like heresy, but in our measurements, even clearing it before every single tool call makes the whole session only **1.5–3%** slower. Most of an agent's commands are very light, and most of a session is spent waiting for the model to think. Besides, under memory pressure, colder page cache is quickly evicted anyway, so in a dense deployment, even if you keep the page cache, the next access has to read it back from disk.

![The same figure with the kernel metadata highlighted](/assets/img/agent-state/reclaim-metadata.png)

That's right. Back in 2017, someone working on Xen already declared *My VM is Lighter (and Safer) than your Container* (LightVM, Manco et al., SOSP 2017), and AWS turned lightweight VMs into the foundation of Lambda with Firecracker (Agache et al., NSDI 2020). Yet **Linux single-handedly makes sure that a VM can never truly be lighter than a container.** What these efforts cut is the VMM's own overhead. The metadata that the guest kernel preallocates according to its configured memory is entirely outside what VMM developers can optimize. The mechanisms of an ancient operating system like Linux, designed for the age of physical machines, struggle to fit today's computing needs.

![Breakdown of the 163 MiB of kernel metadata in an 8 GiB VM](/assets/img/agent-state/metadata-table.png)

The table above breaks down these **163 MiB** of kernel metadata. The kernel image itself is only 18.1 MiB, and even with the file system hash tables and other odds and ends, it all comes to about 35 MiB. What really eats the memory is Linux's page descriptors, `struct page`: a full **128 MiB**.

A quick explanation for readers less familiar with the kernel: Linux manages physical memory in units of 4 KiB, and every page needs a 64-byte `struct page` to keep its books: who is using this page, what for, whether it is referenced, whether it is dirty, whether it can be reclaimed. It touches almost every subsystem in the operating system. Whenever the kernel allocates, reclaims or swaps out memory, it has to look up, read or modify this object. For a virtual machine configured with 8 GiB of memory, that is exactly **128 MiB** of metadata. And this cost depends only on how much memory you **configured**, not on how much you **actually** use. Even if the VM uses less than 1 GiB, even if the VMM outside has not backed the rest of the memory at all, the guest kernel still has to pay the full 128 MiB of `struct page`, including for the 7 GiB that do not exist.

In Linux's architecture, `struct page` is so fundamental and so deep down that, unless we find some way (say, with AI) to reliably refactor Linux from the bottom up, there is little hope of a future update fixing it.

So, adding it all up, while an agent is spacing out and waiting for the model to think, the memory state that truly belongs to it is...

![A meme from the Chinese sitcom My Own Swordsman, subtitled "It's actually zero!"](/assets/img/agent-state/zero.jpg)

"It's actually zero!" (from the Chinese sitcom *My Own Swordsman*)

To be more rigorous: after the cleanup, of the ~220 MiB an idle VM still holds, 163 MiB is kernel metadata, and the memory state that is really alive is only **~45 MiB** (of which user-space process memory is just **~14 MiB**, basically the executor and the shell). All changes to code and files land on the overlay disk. This also confirms why many agent sandbox frameworks offer the option of keeping only the file system when they suspend a VM.

Of course, this only represents the few ordinary coding trajectories we analyzed, and none of them happened to start background tasks. We also analyzed some trajectories that do. If we widen the view to more general scenarios, the so-called important "state" that really survives across calls also falls into two kinds:

1. **Real state that cannot be lost.** For example, a Flask service running in the background (holding a 337 MiB model), a running QEMU process, or eBPF program state attached in the kernel. These directly determine whether later results are correct, so they must be kept.
2. **"Pseudo-state" dressed up as a process.** It is part of process memory, but semantically it is still a performance cache that has nothing to do with state. Because it belongs to a process, though, the operating system does not dare touch it. The **Gradle daemon** in Java projects, for example, claims a lot of memory and manages its own caches to speed up builds.

Unfortunately, with today's operating system abstractions we have no way at all to tell the two apart. Even with a fine-grained, process-level persistence mechanism like CRIU, we still have to pay extra. Overall, though, in the trajectories we have observed so far, those that need background services are a very, very small fraction. If such cases are common in real production environments, it may be worth designing a separate interface for controlling their resources.

## What Should an Agent Sandbox Look Like?

The conclusion we reached after this long detour may be a little comical, but throughout the study you can feel it very clearly: between agent workloads and the current system stack, there is a structural mismatch from top to bottom.

Traditionally, the operating system has exclusive ownership of all physical resources, so its design philosophy is "never waste a byte of physical memory." That is why Linux stuffs memory with page cache and preallocates `struct page` for the maximum memory. User-space software like Gradle, in pursuit of the fastest possible builds, fences off a big chunk of memory from the operating system and manages it on its own. Every layer optimizes for a single tenant that owns everything, and the VMM underneath is caught in the middle.

In the pre-agent era, there were reasons to live with this friction. The contract between cloud providers and users was tied to resources and interfaces: if a user bought a virtual machine with 4 cores and 8 GiB, you had to deliver that spec, and the guest OS inside belonged to the user, so you had to reproduce Linux's behavior 100%. The evolution of cloud computing over the past decade or so has essentially been a gradual loosening of this contract. From virtual machines to cloud native, what providers deliver has gone from "a complete operating system" to "compute resources started on demand," and that made room to resolve the friction underneath.

Agent workloads push this abstraction up another big step. What users now hand to the platform is no longer even code or executables, but tool calls, or just a prompt in natural language. The hard constraint between the cloud platform and its users used to be the POSIX API. What an agent wants now is just a set of tool services it is allowed to operate.

In the short term, the inside of a tool still has to be compatible with the existing Linux toolchain and ecosystem. But from the perspective of how systems evolve, **the entire implementation beneath the tool interface can now be redesigned as a whole**:

- For example, we can be more aggressive in connecting the semantics of applications with the layers underneath. For all the caches that are "rebuildable and only affect performance," instead of having every layer stake out its own territory and second-guess the others, let applications expose the boundary between "real state" and "rebuildable cache" to the layer below, which schedules everything together according to the cluster's memory level and the cost of rebuilding. When memory is plentiful, everyone stays warm together.
- For another example, we can replace the separate memory managers scattered across the stack with one unified memory service. Microkernels were criticized for years for their IPC overhead. But when thousands of sandboxes need to share and move memory efficiently in the gaps between calls, a unified memory service across sandboxes may be the more natural choice compared with the repeated VM exits of a virtualized environment.
- And for yet another example, the semantics of isolation can be divided up anew. Under the new abstraction of tool calls, we no longer have to agonize over containers versus virtual machines, or keep patching security policies onto a bloated, messy pile of syscalls and POSIX APIs. We can design from scratch a tool-call interface with clear semantics and clear boundaries, one that could even be formally verified, and isolate tenants in a much cleaner way.

Maybe we finally have a chance to walk away from creaky old POSIX and see what a new world born for agents looks like.

## Appendix: Our Attempts at an Agent Sandbox

We have already made some attempts to remove these overheads and offer agent sandboxes in a serverless way, but none of them has been especially satisfying.

Beyond dropping the page cache and free pages as soon as a command finishes, we tried:

1. Plugging memory on demand in the Linux kernel, using NUMA nodes to split memory management by lifetime. This lets the guest kernel unplug whole blocks of memory when a tool call ends, which clears out both process memory and metadata and keeps only the necessary kernel and process state, minimizing memory while the agent thinks.
2. Stopping the virtual machine completely while the agent thinks, with cold boots and a variety of snapshot, restore and prefetch strategies, to reduce the memory held during thinking.

So far, the best results have come from the simplest approach of all: dropping the page cache and free pages when a tool call returns. On a set of light Python tasks, it reached 2.2× the total throughput of plain per-session microVMs. The extra mechanisms in 1 and 2 at best matched simply dropping things. Because of the overhead of moving memory back and forth or starting VMs, neither showed a clear advantage over the simple approach in dense deployments.

If you are also interested in this direction or in the details of our experiments, I would love to hear from you.

And finally, a little advertisement for myself. I am a Ph.D. candidate in Computer Science at Virginia Tech working on operating systems, expecting to graduate in December 2027. My main focus right now is agent sandboxes. I am actively looking for a Summer 2027 internship and full-time positions after that, and I welcome all kinds of systems-related opportunities. You can reach me through [my homepage](/).

<a id="dsec"></a>

![CPU and memory of a representative agent session, from DeepSeek DSec](/assets/img/agent-state/dsec.png)
