---
layout: page
permalink: /code/
title: Code
nav: true
nav_order: 3
---

Below are some of the research software projects I develop and contribute to. A fuller list is on my [GitHub](https://github.com/JacobTutt).

<hr>

<div class="code-entry">
  <div class="code-img">
    {% include figure.liquid loading="eager" path="assets/img/publication_preview/jaxmg_logo.png" alt="JAXMg logo" zoomable=true avoid_scaling=true %}
  </div>
  <h3>JAXMg</h3>
  <p class="code-links">
    <i class="fa-brands fa-github"></i> <a href="https://github.com/flatironinstitute/jaxmg">github/flatironinstitute/jaxmg</a>
    &nbsp;|&nbsp; <i class="fa-solid fa-book"></i> <a href="https://flatironinstitute.github.io/jaxmg/latest/">docs</a>
    &nbsp;|&nbsp; <i class="fa-brands fa-python"></i> <a href="https://pypi.org/project/jaxmg/">PyPI</a>
    &nbsp;|&nbsp; <i class="fa-solid fa-file-lines"></i> <a href="https://arxiv.org/abs/2601.14466">paper</a>
    &nbsp;&nbsp;<a href="https://github.com/flatironinstitute/jaxmg/stargazers" class="code-badge"><img src="https://img.shields.io/github/stars/flatironinstitute/jaxmg?style=social" alt="GitHub stars"></a>
    &nbsp;<a href="https://pypi.org/project/jaxmg/" class="code-badge"><img src="https://img.shields.io/badge/downloads-22k-blue" alt="22k PyPI downloads"></a>
  </p>
  <p class="code-stack">Python · JAX · C++/CUDA · XLA FFI</p>
  <p>JAXMg started when both Roeland Wiersema at the Flatiron Institute and I found ourselves bottlenecked by the same problem in completely different domains of computational physics. Roeland needed to solve the large dense linear systems that arise in variational Monte Carlo for quantum many-body physics (see e.g. <a href="https://arxiv.org/abs/2603.18148">Wan, Wiersema &amp; Zhang 2026</a>), while I needed them for large-scale Bayesian inference workflows in cosmology. In both cases, there was no way to scale these solves across multiple GPUs without leaving JAX.</p>
  <p>JAXMg connects JIT-compiled JAX programs to NVIDIA's cuSOLVERMp. You pass in an ordinary sharded JAX array and get back distributed linear solves and eigenvalue, singular-value and QR decompositions, on matrices approaching the combined memory of every GPU you have. It has since grown into a general tool used across computational science, from the large dense systems behind computational electromagnetics to tensor networks and time-dependent variational Monte Carlo. It is now integrated into major variational Monte Carlo libraries including <a href="https://www.netket.org/">NetKet</a> and <a href="https://github.com/tachys-dev/tachys">tachys</a>, with support planned for <a href="https://github.com/markusschmitt/vmc_jax">jVMC</a>.</p>
</div>

<hr>

<div class="code-entry">
  <div class="code-img">
    {% include figure.liquid loading="eager" path="assets/img/publication_preview/bayeseor_pipeline.png" alt="BayesEoR forward model and inference workflow" zoomable=true avoid_scaling=true %}
  </div>
  <h3>BayesEoR-JAX</h3>
  <p class="code-links">
    <i class="fa-brands fa-github"></i> <a href="https://github.com/JacobTutt/BayesEoR-JAX">github/JacobTutt/BayesEoR-JAX</a>
    &nbsp;|&nbsp; <i class="fa-solid fa-book"></i> <a href="https://jacobtutt.github.io/BayesEoR-JAX/dev/">docs</a>
  </p>
  <p class="code-stack">Python · JAX · JAXMg · Nested Sampling · Distributed Linear Algebra · Multi-GPU</p>
  <p>BayesEoR is a Bayesian forward-modelling framework for recovering the cosmological 21-cm power spectrum from interferometric observations. It models the cosmological signal and radio foregrounds jointly through the instrument response, analytically marginalising high-dimensional nuisance parameters to recover the power spectrum and Bayesian evidence for model comparison.</p>
  <p>This accelerated version combines JAXMg's distributed linear algebra with a statistically optimal, observation-specific latent space. A noise-informed Karhunen–Loève decomposition retains only the foreground modes resolvable above the thermal noise, so the dimensionality reflects the information content of the data rather than the resolution of the model. Constructed once, the basis is amortised across subsequent likelihood evaluations, reducing the full-field coefficient space from over 300,000 to under 10,000. This enables power-spectrum recovery and Bayesian evidence evaluation in around 20 GPU-minutes, with an estimated 830-fold computational saving relative to the unreduced GPU implementation.</p>
  <p class="code-papers-title">Related papers</p>
  <ul class="code-papers">
    <li><a href="https://arxiv.org/abs/2612.15383">A Latent Space for Amortised Bayesian Uncertainty Quantification and Evidence Evaluation in Interferometric Visibilities</a> <span class="code-venue">Submitted to MNRAS</span></li>
  </ul>
</div>

<hr>

<div class="code-entry">
  <div class="code-img">
    {% include figure.liquid loading="eager" path="assets/img/publication_preview/beam_surrogate_pipeline.png" alt="REACH GPU forward model and inference workflow" zoomable=true avoid_scaling=true %}
  </div>
  <h3>REACH GPU Data Analysis Pipeline</h3>
  <p class="code-links">
    <i class="fa-solid fa-lock"></i> private repository (active research)
    &nbsp;|&nbsp; <i class="fa-brands fa-github" aria-hidden="true"></i> <a href="https://github.com/JacobTutt/global-21cm-inference-benchmark">benchmark repository</a>
  </p>
  <p class="code-stack">Python · JAX · BlackJAX · Nested Sampling · Neural Emulation · Multi-GPU</p>
  <p>Detecting the global 21-cm signal requires separating a faint cosmological signal from radio foregrounds around ten thousand times brighter, observed through a complex and uncertain antenna response. Reliable inference therefore requires these contributions to be modelled jointly, propagating uncertainty through the full observational chain—a task that is computationally prohibitive with conventional simulators.</p>
  <p>The REACH pipeline provides a flexible, differentiable and GPU-accelerated modelling and inference framework. Supported approaches include neural emulation of the cosmological signal, physics-informed foreground parameterisations and learned latent representations of antenna-beam uncertainty, with analytical marginalisation where the model structure permits. Coupled to GPU-accelerated nested sampling, this enables increasingly detailed uncertainty modelling and Bayesian model validation. In the configuration presented in our NeurIPS work, the combined forward model achieves a speed-up of 7.2 &times; 10<sup>7</sup> relative to the original simulators.</p>
  <p class="code-papers-title">Related papers</p>
  <ul class="code-papers">
    <li><a href="https://doi.org/10.1093/mnras/stag1101">Optimising Foreground Modelling for Global 21cm Cosmology with GPU-Accelerated Nested Sampling</a> <span class="code-venue">MNRAS, 2026</span></li>
    <li><a href="https://arxiv.org/abs/2608.18962">Towards end-to-end Bayesian forward models in global 21-cm cosmology: surrogate modelling and marginalisation of beam uncertainty</a> <span class="code-venue">In review at MNRAS</span></li>
    <li><a href="https://arxiv.org/abs/2611.30444">A Cross-Domain Simulator and Benchmark for Uncertainty Quantification in Global 21-cm Inference</a> <span class="code-venue">Sim2Science, NeurIPS 2026</span></li>
    <li><a href="https://arxiv.org/abs/2606.16525">Scalable Bayesian data curation for next-generation radio experiments</a> <span class="code-venue">In review at MNRAS</span></li>
    <li><a href="https://arxiv.org/abs/2603.26489">Conditional Neural Bayes Ratio Estimation for Experimental Design Optimisation</a> <span class="code-venue">In review at IEEE TNNLS</span></li>
  </ul>
</div>
