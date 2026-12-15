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

My research investigates the computational and architectural bottlenecks that constrain AI workloads on shared computing infrastructure, particularly accelerator memory capacity, redundant computation, data movement and resource contention.

I design, implement and evaluate systems that challenge conventional execution models. My research interests include partitioning computational graphs into independently executable stages, dynamically allocating computational resources according to workload demands, and reducing redundant computation through shared caching and data reuse.

More recently, I have been investigating distributed execution systems for agentic AI on batch-scheduled HPC infrastructure. I am interested in how dependent model inference and tool-execution tasks can be scheduled across temporarily idle resources, and how KV caches, execution history and tool outputs can be retained or relocated to allow workflows to continue when computational resources are reclaimed.

<section class="research-directions" aria-labelledby="research-directions-heading">
  <div class="research-directions-heading">
    <div>
      <h2 id="research-directions-heading">Research interests</h2>
    </div>
    <a href="{{ '/research/' | relative_url }}">Selected projects &rarr;</a>
  </div>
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
