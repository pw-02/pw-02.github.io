---
layout: about
title: about
permalink: /
nav: false
nav_order: 1
subtitle: Systems research for scalable AI · High-performance and distributed computing

profile:
  align: right
  image: PolishedCorporateHeadshot.png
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

<section class="research-directions" aria-labelledby="research-directions-heading">
  <div class="research-directions-heading">
    <div>
      <span class="research-kicker">Research agenda</span>
      <h2 id="research-directions-heading">Current research</h2>
    </div>
    <a href="{{ '/research/' | relative_url }}">Explore research &rarr;</a>
  </div>
  <div class="home-focus-grid">
    <div class="home-focus-item home-focus-featured">
      <span class="research-kicker">01 / Ongoing direction</span>
      <h3>Distributed systems for agentic AI on HPC</h3>
      <p>Exploring how stateful, multi-stage agentic workflows can execute on temporarily idle HPC resources. Key questions include dependency-aware scheduling, elastic execution, state persistence and recovery when compute capacity is reclaimed.</p>
    </div>
    <div class="home-focus-item">
      <span class="research-kicker">02 / Inference</span>
      <h3>Elastic LLM serving</h3>
      <p>Prefill–decode disaggregation, KV-cache management, and dynamic accelerator allocation under fluctuating demand and fragmented GPU capacity.</p>
    </div>
    <div class="home-focus-item">
      <span class="research-kicker">03 / Training</span>
      <h3>Distributed ML infrastructure</h3>
      <p>Shared data paths, online resource profiling, mini-batch reuse and contention-aware scheduling to improve accelerator utilisation.</p>
    </div>
    <div class="home-focus-item">
      <span class="research-kicker">04 / Verifiable computation</span>
      <h3>Efficient zero-knowledge ML</h3>
      <p>Computational graph partitioning, arithmetic circuit decomposition and the computation–memory trade-offs of cryptographic proof generation.</p>
    </div>
  </div>
</section>
