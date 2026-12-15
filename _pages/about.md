---
layout: about
title: about
permalink: /
nav: false
nav_order: 1
subtitle: Systems research for scalable AI · High-performance and distributed computing

profile:
  align: right
  image: headshot.jpg
  image_circular: false

news: false
latest_posts: false
selected_papers: false
social: false
---

I am a Ph.D. candidate in Computer Science and Engineering at the University of Nevada, Reno, working at the intersection of **machine learning systems, distributed computing, and high-performance computing**.

My research investigates the systems-level bottlenecks that constrain modern AI workloads: memory capacity, data movement, computational graph execution, and dynamic resource allocation.

I design and build systems that rethink how computation, memory, and accelerator resources are organised, scheduled, and shared. My work spans elastic LLM serving, shared training data infrastructure, and scalable cryptographic proof generation for machine learning.

My current focus is on execution systems for stateful AI workloads, including how multi-stage agentic workflows can exploit transient resources in shared HPC environments.

<section class="research-directions research-editorial" aria-labelledby="research-directions-heading">
  <h2 id="research-directions-heading">Research interests</h2>
  <p>My research focuses on the design of distributed systems and execution runtimes for AI workloads, particularly where computation, memory and resource availability constrain performance.</p>

  <div class="research-interest">
    <h3>Opportunistic execution of agentic workflows</h3>
    <p>Executing multi-stage AI workflows on intermittently available supercomputing resources. I am interested in how workflow dependencies, intermediate state and heterogeneous computational demands influence scheduling and execution when resources can be reclaimed during execution.</p>
  </div>
  <div class="research-interest">
    <h3>Elastic LLM inference</h3>
    <p>Exploiting fragmented GPU capacity in batch-scheduled HPC systems through dynamic worker allocation, prefill–decode disaggregation and the decoupling of KV-cache state from worker lifetimes.</p>
  </div>
  <div class="research-interest">
    <h3>Data systems for distributed machine learning</h3>
    <p>Understanding how contention across CPU preprocessing, storage I/O, memory and network bandwidth limits accelerator utilisation, and how shared data pipelines and intermediate data reuse can improve multi-job training throughput.</p>
  </div>
  <div class="research-interest">
    <h3>Systems for verifiable machine learning</h3>
    <p>Investigating how computational graph structure, arithmetic circuit granularity and memory requirements influence the cost and scalability of zero-knowledge proof generation.</p>
  </div>
  <a href="{{ '/research/' | relative_url }}">Explore research projects &rarr;</a>
</section>
