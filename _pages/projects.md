---
layout: page
title: research
permalink: /research/
description:
nav: true
nav_order: 2
---

My research focuses on the execution and resource-management infrastructure underlying modern AI, from stateful distributed workflows and elastic inference to training data systems and verifiable computation. A recurring theme is how to exploit available computation and memory more effectively under changing workload demands and resource constraints.

<section class="research-project research-ongoing" aria-labelledby="agentic-research-heading">
  <div class="research-project-header">
    <div>
      <span class="research-kicker">Ongoing research · Agentic AI · HPC</span>
      <h3 id="agentic-research-heading">Distributed execution systems for agentic AI</h3>
      <p class="research-project-subtitle">Opportunistic execution of stateful AI workflows on temporarily idle supercomputing resources</p>
    </div>
  </div>
  <p>Agentic workloads extend beyond individual model inference requests: they can involve iterative reasoning, tool execution, stateful interactions and dependent computation stages. These workloads raise new systems questions when deployed on batch-scheduled HPC infrastructure, where unused resources may be available intermittently and reclaimed by queued jobs.</p>
  <p>My ongoing research explores how distributed execution architectures can exploit this transient capacity while accommodating workflow dependencies, changing resource availability and heterogeneous execution requirements. I am particularly interested in scheduling across inference and tool-execution stages, preserving workflow state across worker lifetimes, and adapting execution to resource reclamation.</p>
  <div class="research-questions">
    <div><strong>Execution &amp; scheduling</strong><span>How should dependent workflow stages be placed and scheduled as resources become available?</span></div>
    <div><strong>State &amp; resilience</strong><span>How can useful intermediate state survive worker removal and execution resume elsewhere?</span></div>
    <div><strong>Resource efficiency</strong><span>How can fragmented capacity be exploited while respecting primary HPC workloads?</span></div>
  </div>
  <div class="research-tags">
    <span>agentic workflows</span><span>elastic execution</span><span>distributed scheduling</span><span>state management</span><span>HPC</span>
  </div>
</section>

<h2 class="research-section-title">Selected research projects</h2>

<div class="research-project">
  <div class="research-project-header">
    <div>
      <span class="research-kicker">LLM inference · HPC · resource management</span>
      <h3>OPSERVE</h3>
      <p class="research-project-subtitle">Opportunistic LLM inference over fragmented GPU capacity in HPC systems</p>
    </div>
  </div>

  <p>
    Batch schedulers allocate GPUs according to the resource requirements of queued jobs, leaving fragmented capacity that conventional long-running inference services cannot reliably exploit. OPSERVE investigates how to expose this volatile capacity to latency-sensitive LLM inference without treating transient GPUs as persistent serving resources.
  </p>

  <p>
    OPSERVE combines persistent and transient GPU workers in an elastic serving architecture. It dynamically reconfigures workers between colocated, prefill-only, and decode-only execution to adapt to changing demand and GPU availability. A shared KV-cache layer decouples completed prefill state from individual worker lifetimes, allowing that state to survive resource reclamation. The central systems challenge is to balance inference-stage capacity while preserving reusable state under volatile resource availability.
  </p>

  <div class="research-results">
    <div><strong>9.81%</strong><span>of operational node-hours observed as unallocated in a year-long Polaris trace</span></div>
    <div><strong>1.5–2.1×</strong><span>lower p95 end-to-end latency versus static prefill/decode allocation when both sustain load</span></div>
    <div><strong>14.3×</strong><span>lower observed p95 latency under overload in the evaluated scenarios</span></div>
  </div>

  <div class="research-tags">
    <span>LLM serving</span><span>KV cache</span><span>prefill/decode</span><span>malleable systems</span><span>HPC</span>
  </div>
</div>

<div class="research-project">
  <div class="research-project-header">
    <div>
      <span class="research-kicker">Training systems · data pipelines · scheduling</span>
      <h3>BatchFlow</h3>
      <p class="research-project-subtitle">Benefit-aware data pipeline allocation and batch reuse for multi-job training</p>
    </div>
    <a class="research-project-link" href="https://github.com/pw-02/BatchFlow" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
  </div>

  <p>
    Training throughput depends on the rate at which input pipelines can deliver prepared mini-batches to accelerators. Concurrent jobs introduce contention across CPU preprocessing, storage I/O, network bandwidth, and memory, making independent per-job data pipelines an inefficient way to provision shared resources.
  </p>

  <p>
    BatchFlow moves data preparation into a shared cluster service and uses online profiling to estimate the throughput benefit of allocating additional data workers to individual jobs. Benefit-aware scheduling coordinates worker allocation with prefetching and cache management, enabling reuse of prepared mini-batches across concurrent training jobs and reducing redundant data-path work. The design targets the coupling between input-pipeline throughput, resource allocation, and accelerator utilisation.
  </p>

  <div class="research-results">
    <div><strong>3.8×</strong><span>higher aggregate training throughput in the evaluated multi-job workloads</span></div>
    <div><strong>2.1×</strong><span>higher cost efficiency relative to the evaluated prior systems</span></div>
    <div><strong>Shared</strong><span>worker allocation, prefetching, and reusable mini-batch caching across training jobs</span></div>
  </div>

  <div class="research-tags">
    <span>training systems</span><span>data pipelines</span><span>batch reuse</span><span>resource allocation</span><span>PyTorch</span>
  </div>
</div>

<div class="research-project">
  <div class="research-project-header">
    <div>
      <span class="research-kicker">Zero-knowledge ML · model partitioning · proving efficiency</span>
      <h3>zkInfer</h3>
      <p class="research-project-subtitle">Fine-Grained Partitioning for Scalable Zero-Knowledge Machine Learning Inference</p>
    </div>
  </div>

  <p>
    In zero-knowledge machine learning (zkML), neural network computations are encoded as arithmetic circuits. Monolithic circuit construction and proof generation impose substantial computational and peak-memory costs, limiting the model sizes that can be proved on available hardware.
  </p>

  <p>
    zkInfer represents model execution as a directed acyclic graph of operators and tensor dependencies, partitioning the topologically ordered operators into independently provable arithmetic circuits using EZKL and Halo2. It systematically examines the trade-off between circuit granularity and the number of proofs, comparing operator-count and prover-time-aware partitioning. Across MobileNetV2, NanoGPT, and TinyBERT, operator-level decomposition yields the best aggregate proving time and peak memory among the evaluated strategies, even with sequential execution. Profiling individual operators alone does not reliably predict the cost of combined circuits.
  </p>

  <div class="research-results">
    <div><strong>5.2×</strong><span>reduction in aggregate proving time compared with monolithic proving, up to</span></div>
    <div><strong>71.3×</strong><span>reduction in peak memory consumption compared with monolithic proving, up to</span></div>
    <div><strong>Scalable</strong><span>proof generation for models exceeding monolithic memory limits</span></div>
  </div>

  <div class="research-tags">
    <span>zkML</span><span>model partitioning</span><span>verifiable inference</span><span>Halo2 / EZKL</span>
  </div>
  <p>ACM SAC 2027 · DADS Track · Accepted poster paper</p>
</div>
