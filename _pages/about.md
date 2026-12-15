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
      <h2 id="research-directions-heading">Research interests</h2>
    </div>
    <a href="{{ '/research/' | relative_url }}">Selected projects &rarr;</a>
  </div>
  <p>My interests span distributed systems, high-performance computing and the computational infrastructure underlying modern AI, with an emphasis on execution architectures, memory and resource management.</p>
  <div class="home-focus-grid">
    <div class="home-focus-item home-focus-featured">
      <h3>Distributed execution &amp; agentic systems</h3>
      <p>Stateful workflow execution, dependency-aware scheduling, transient compute resources and elastic execution on HPC infrastructure.</p>
    </div>
    <div class="home-focus-item">
      <h3>AI inference systems</h3>
      <p>Disaggregated execution, KV-cache management and dynamic accelerator allocation.</p>
    </div>
    <div class="home-focus-item">
      <h3>Distributed ML systems</h3>
      <p>Data movement, shared execution pipelines, resource contention and computational efficiency.</p>
    </div>
    <div class="home-focus-item">
      <h3>Verifiable computation</h3>
      <p>Computational graph decomposition, cryptographic computation and memory-efficient proof generation.</p>
    </div>
  </div>
</section>
