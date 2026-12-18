---
layout: homepage
---

<!-- Fixed-width badge column so publication titles line up (no teaser images). -->
<style>
  .publications ol.bibliography li .abbr.no-teaser { flex: 0 0 7.5rem; }
</style>

<nav style="display:flex; flex-wrap:wrap;
  justify-content:center; gap:8px 1.4em;
  padding:14px 0; margin-bottom:30px;
  border-bottom:1px solid #88a6a6;
  font:600 15px/1.6 Arial,sans-serif;">

  <a href="/">Home</a>
  <a href="#research-interests">Research</a>
  <a href="#news">News</a>
  <a href="#publications">Publications</a>
  <a href="/oslo-oellm.html">Blog</a>

</nav>

## About Me

I am a PhD candidate in the [AMOR/e Lab](https://amore-labs.github.io/website/) advised by [Joaquin Vanschoren](https://joaquinvanschoren.github.io/home/) and part of [OpenEuroLLM](https://openeurollm.eu/), the EU consortium building open, multilingual European foundation models. My research contributes to the pretraining efforts of the project, where I collaborate closely with [Aaron Klein](https://aaronkl.github.io/) (ELLIS Institute Tübingen) and other researchers and engineers across Europe.

Within the consortium, I lead the multilingual scaling laws research: deriving loss and hyperparameter scaling laws from large Megatron-LM training sweeps across European supercomputers (LUMI, Leonardo, MareNostrum 5). My PhD research also covers making scaling laws cheaper to construct with Bayesian optimization, and diffusion language models as a faster-inference alternative to autoregressive LLMs. More broadly, I am interested in model exploration for pretraining: finding architectures that train more efficiently, scale better, and are faster at inference, including less conventional designs that rethink how language models generate text.

Before my PhD, I completed an MSc in Data Science and Artificial Intelligence (cum laude) at TU/e, with a thesis at [SURF](https://www.surf.nl/en) on score matching for generating large geometric graphs in cosmology.

I am open to internships, collaborations and research visits. Feel free to reach out: d.onutu@tue.nl.

## Research Interests

I study how to pretrain LLMs efficiently, from predicting how models scale to deciding which models to scale:

- **Scaling laws:** Predicting loss and optimal hyperparameters across scales, and making these predictions cheaper to obtain with Bayesian optimization.
- **Model exploration:** Finding architectures that train efficiently, scale well and are fast at inference, including diffusion language models.


## Compute Grants

- **NWO Large Compute Grant**, 250,000 H100 GPU-hours on Snellius for LLM and multimodal research for the AMOR/e Lab; lead writer (2026)
- **NWO SURF Grant EINF-10541**, 5,000 H100 GPU-hours on Snellius; lead writer (2024, during MSc)


## News

- **[Dec. 2026]** Presented our multilingual scaling laws results and led a special interest group on diffusion language models at the OpenEuroLLM consortium meeting in Oslo. [Read my blog post →](/oslo-oellm.html)
- **[Sep. 2026]** *Amortizing Scaling Law Construction Costs* is out on [arXiv](https://arxiv.org/abs/2609.05016) and accepted at the NeurIPS 2026 AXIOM Workshop.
- **[Aug. 2026]** *Deriving Scaling Laws for OpenEuroLLM Models* is out on [arXiv](https://arxiv.org/abs/2608.28308). All pretraining runs are [open-sourced](https://huggingface.co/openeurollm/dense_english_scaling_laws).
- **[Jul. 2026]** Research visit to Aaron Klein's lab at the ELLIS Institute Tübingen.
- **[May 2026]** Panelist at SURF Research Day on sovereign LLM development in Europe.
- **[Mar. 2026]** Awarded an NWO Large Compute Grant of 250,000 H100 GPU-hours on Snellius for LLM and multimodal research at the AMOR/e Lab (lead writer).
- **[Sep. 2025]** *Score Matching on Large Geometric Graphs for Cosmology Generation* published at Discovery Science 2025.
- **[Apr. 2025]** Started my PhD at TU/e within OpenEuroLLM.

{% include_relative _includes/publications.md %}
