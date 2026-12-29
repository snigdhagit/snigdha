+++
# Research section: recent research (always visible) and foundational contributions (expandable).

widget = "blank"  # See https://sourcethemes.com/academic/docs/page-builder/
headless = true  # This file represents a page section.
active = true  # Activate this widget? true/false
weight = 25  # Order that this section will appear.

title = "**Research highlights**"
subtitle = ""

[design]

  # Choose how many columns the section has. Valid values: 1 or 2.
  columns = "1"

[design.background]
  # Apply a background color, gradient, or image.
  #   Uncomment (by removing `#`) an option to apply it.
  #   Choose a light or dark text color by setting `text_color_light`.

  #   Any HTML color name or Hex value is valid.

  # Background color.
  # color = "navy"

  # Background gradient.
  gradient_start = "White"
  gradient_end = "Snow"

  # Background image.
  # image = "image.jpg"  # Name of image in `static/media/`.
  # image_darken = 0.6  # Darken the image? Range 0-1 where 0 is transparent and 1 is opaque.
  # image_size = "cover"  #  Options are `cover` (default), `contain`, or `actual` size.
  # image_position = "center"  # Options include `left`, `center` (default), or `right`.
  # image_parallax = true  # Use a fun parallax-like fixed background effect? true/false

  # Text color (true=light or false=dark).
  text_color_light = false

[design.spacing]

  # Customize the section spacing. Order is top, right, bottom, left.
  padding = ["20px", "0", "20px", "0"]

[advanced]
 # Custom CSS. 
 css_style = ""

 # CSS class.
 css_class = ""

+++

<div class="sp-research">
<div class="sp-recent">
<h2 class="sp-h">Recent work</h2>
<div class="sp-group">
<h3 class="sp-gh">Interpretable and trustworthy predictions from black-box AI<span class="sp-idea">DRF-PI</span><span class="sp-idea">local distillation</span></h3>
<ul class="sp-list">
<li><a href="https://arxiv.org/pdf/2612.19021" target="_blank" rel="noopener">Individualized predictive uncertainty via distributional random forests</a><span class="sp-with">(with Erin Craig and Jeffrey Näf)</span><span class="sp-meta">Preprint · 2026<span class="sp-links"><a href="https://arxiv.org/pdf/2612.19021" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Nonparametric prediction intervals around any base model, including pretrained foundation models, that adapt to unknown heterogeneity and come with interpretable local diagnostics.</span></li>
<li><a href="https://arxiv.org/pdf/2608.23538" target="_blank" rel="noopener">Interpretable AI with local distillation</a><span class="sp-with">(with Erin Craig and Yiling Huang)</span><span class="sp-meta">Preprint · 2026<span class="sp-links"><a href="https://arxiv.org/pdf/2608.23538" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">At each query point, an AI teacher guides a sparse linear student that matches its accuracy, with stable feature selection and coefficients that can be directly interpreted.</span></li>
</ul>
</div>
<div class="sp-group">
<h3 class="sp-gh">Flexible selective inference: making full use of the data<span class="sp-idea">exponential mechanism</span><span class="sp-idea">randomized clustering</span><span class="sp-idea">transport maps</span></h3>
<ul class="sp-list">
<li><a href="https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2771550" target="_blank" rel="noopener">Flexible selective inference with flow-based transport maps</a><span class="sp-with">(with Sifan Liu)</span><span class="sp-meta">Journal of the American Statistical Association · 2026<span class="sp-links"><a href="https://www.tandfonline.com/doi/full/10.1080/01621459.2026.2771550" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/pdf/2506.01150" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Flow-based generative models approximate complex conditional distributions, enabling valid inference even when the selection event lacks an analytical description.</span></li>
<li><a href="https://arxiv.org/pdf/2607.18545" target="_blank" rel="noopener">Flexible inference for winners with conditional validity</a><span class="sp-with">(with Soham Bakshi, Lingjun Gao, and Zijun Gao)</span><span class="sp-meta">Preprint · 2026<span class="sp-links"><a href="https://arxiv.org/pdf/2607.18545" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">A data-adaptive exponential mechanism corrects the overoptimism of the winner's curse, yielding shorter intervals than existing methods while selecting nearly as well as standard top-k.</span></li>
<li><a href="http://arxiv.org/abs/2512.06522" target="_blank" rel="noopener">Hierarchical clustering with confidence</a><span class="sp-with">(with Di Wu and Jacob Bien)</span><span class="sp-meta">Preprint · 2025<span class="sp-links"><a href="http://arxiv.org/abs/2512.06522" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Valid p-values at every merge of the dendrogram, used to estimate the number of clusters with a probabilistic guarantee against overestimation and to identify stable clustering structure.</span></li>
</ul>
</div>
<div class="sp-group">
<h3 class="sp-gh">Rethinking cross-validation: beyond sample splitting<span class="sp-idea">antithetic CV</span></h3>
<ul class="sp-list">
<li><a href="https://academic.oup.com/jrsssb/article/88/5/1785/8677829" target="_blank" rel="noopener">Cross-validation with antithetic Gaussian randomization</a><span class="sp-with">(with Sifan Liu and Jake Soloff)</span><span class="sp-meta">Journal of the Royal Statistical Society Series B · 2026<span class="sp-links"><a href="https://academic.oup.com/jrsssb/article/88/5/1785/8677829" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/2412.14423" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">A simple, principled, and computationally efficient approach to cross-validation for settings where sample splitting fails, with near-zero bias at no cost in variance.</span></li>
<li><a href="https://arxiv.org/pdf/2608.08089" target="_blank" rel="noopener">On the optimality of antithetic randomization for cross-validation</a><span class="sp-with">(with Srijan Chattopadhyay and Sifan Liu)</span><span class="sp-meta">Preprint · 2026<span class="sp-links"><a href="https://arxiv.org/pdf/2608.08089" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">The antithetic Gaussian scheme is minimax optimal, with rates that extend to nonsmooth estimators.</span></li>
</ul>
</div>
</div>
<h2 class="sp-h sp-h2">Earlier work</h2>
<details class="sp-theme">
<summary><span class="sp-st">Tractable and powerful selective inference<span class="sp-idea">Bayesian selective inference</span><span class="sp-idea">exact pivot</span><span class="sp-idea">selective MLE</span></span><span class="sp-count">3 papers</span></summary>
<ul class="sp-list">
<li><a href="https://projecteuclid.org/journals/annals-of-statistics/volume-49/issue-5/Integrative-methods-for-post-selection-inference-under-convex-constraints/10.1214/21-AOS2057.short" target="_blank" rel="noopener">Integrative methods for post-selection inference under convex constraints</a><span class="sp-with">(with Jonathan Taylor and Asaf Weinstein)</span><span class="sp-meta">Annals of Statistics · 2021<span class="sp-links"><a href="https://projecteuclid.org/journals/annals-of-statistics/volume-49/issue-5/Integrative-methods-for-post-selection-inference-under-convex-constraints/10.1214/21-AOS2057.short" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/1605.08824" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">A tractable selective likelihood, built with convex optimization tools, that brings the full Bayesian machinery to post-selection inference.</span></li>
<li><a href="https://www.tandfonline.com/doi/full/10.1080/01621459.2022.2081575" target="_blank" rel="noopener">Approximate selective inference via maximum likelihood</a><span class="sp-with">(with Jonathan Taylor)</span><span class="sp-meta">Journal of the American Statistical Association · 2022<span class="sp-links"><a href="https://www.tandfonline.com/doi/full/10.1080/01621459.2022.2081575" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/1902.07884" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Wald-type inference from an approximate selective MLE and Fisher information, both computed by a convex program grounded in large-deviation theory.</span></li>
<li><a href="https://academic.oup.com/biomet/advance-article-abstract/doi/10.1093/biomet/asae019/7639974" target="_blank" rel="noopener">Exact selective inference with randomization</a><span class="sp-with">(with Kevin Fry and Jonathan Taylor)</span><span class="sp-meta">Biometrika · 2024<span class="sp-links"><a href="https://academic.oup.com/biomet/advance-article-abstract/doi/10.1093/biomet/asae019/7639974" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/2205.14220" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">A conditioning set that yields a pivot in closed form, enabling exact selective inference with randomization.</span></li>
</ul>
</details>
<details class="sp-theme">
<summary><span class="sp-st">Selective inference beyond polyhedral constraints<span class="sp-idea">randomized lasso</span></span><span class="sp-count">3 papers</span></summary>
<ul class="sp-list">
<li><a href="https://www.jmlr.org/papers/volume24/21-1186/21-1186.pdf" target="_blank" rel="noopener">Approximate post-selective inference for regression with the group LASSO</a><span class="sp-with">(with Peter MacDonald and Daniel Kessler)</span><span class="sp-meta">Journal of Machine Learning Research · 2023<span class="sp-links"><a href="https://www.jmlr.org/papers/volume24/21-1186/21-1186.pdf" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/2012.15664" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Consistent Bayesian selective inference after group selection, enabling reliable interval estimation even when the selection event is not polyhedral.</span></li>
<li><a href="https://projecteuclid.org/journals/electronic-journal-of-statistics/volume-19/issue-2/Selective-inference-using-randomized-group-lasso-estimators-for-general-models/10.1214/25-EJS2416.pdf" target="_blank" rel="noopener">Selective inference using randomized group lasso estimators for general models</a><span class="sp-with">(with Yiling Huang, Sarah Pirenne, and Gerda Claeskens)</span><span class="sp-meta">Electronic Journal of Statistics · 2025<span class="sp-links"><a href="https://projecteuclid.org/journals/electronic-journal-of-statistics/volume-19/issue-2/Selective-inference-using-randomized-group-lasso-estimators-for-general-models/10.1214/25-EJS2416.pdf" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/pdf/2306.13829" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Selective inference from a selective likelihood, beyond Gaussian models, covering a broad class of M-estimation problems.</span></li>
<li><a href="https://arxiv.org/abs/2503.24311" target="_blank" rel="noopener">Selective inference in graphical models via maximum likelihood</a><span class="sp-with">(with Sofia Guglielmini and Gerda Claeskens)</span><span class="sp-meta">Preprint · 2025<span class="sp-links"><a href="https://arxiv.org/abs/2503.24311" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Valid inference on functionals of edge values after randomized graphical lasso selection, through a selective likelihood and its maximum likelihood estimate.</span></li>
</ul>
</details>
<details class="sp-theme">
<summary><span class="sp-st">Distribution-free selective inference<span class="sp-idea">data carving</span><span class="sp-idea">semiparametric inference</span></span><span class="sp-count">3 papers</span></summary>
<ul class="sp-list">
<li><a href="https://projecteuclid.org/journals/annals-of-statistics/volume-51/issue-6/Carving-model-free-inference/10.1214/23-AOS2318.short" target="_blank" rel="noopener">Carving model-free inference</a><span class="sp-meta">Annals of Statistics · 2023<span class="sp-links"><a href="https://projecteuclid.org/journals/annals-of-statistics/volume-51/issue-6/Carving-model-free-inference/10.1214/23-AOS2318.short" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/1811.03142" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">The first theoretical basis for data carving, which, like data splitting, selects on a subset of the data but, unlike splitting, uses the full dataset for inference.</span></li>
<li><a href="https://arxiv.org/abs/2411.15908" target="_blank" rel="noopener">Selective inference for time-varying effect moderation</a><span class="sp-with">(with Soham Bakshi and Walter Dempsey)</span><span class="sp-meta">Preprint · 2024<span class="sp-links"><a href="https://arxiv.org/abs/2411.15908" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Valid inference for causal effect moderators, uncovering signals that high-dimensional analyses bury in noise while guarding against the false positives of marginal analyses.</span></li>
<li><a href="https://www.jmlr.org/papers/v26/23-0309.html" target="_blank" rel="noopener">Selective inference with distributed data</a><span class="sp-with">(with Sifan Liu)</span><span class="sp-meta">Journal of Machine Learning Research · 2025<span class="sp-links"><a href="https://www.jmlr.org/papers/v26/23-0309.html" target="_blank" rel="noopener">paper</a> <a href="https://arxiv.org/abs/2301.06162" target="_blank" rel="noopener">arXiv</a></span></span><span class="sp-desc">Communication-efficient selective inference for distributed data, using low-dimensional summaries to quantify uncertainty after model selection.</span></li>
</ul>
</details>
</div>
<style>
.sp-research { --sp-accent: #1B5E3A; --sp-rule: rgba(127,127,127,.22); --sp-muted: rgba(100,100,100,.85); }
body.dark .sp-research { --sp-accent: #6fbf8f; --sp-muted: rgba(200,200,200,.7); }
.sp-research .sp-h { font-size: 1.6rem; font-weight: 700; margin: 0 0 1.25rem; }
.sp-research .sp-h2 { margin-top: 2.75rem; }
.sp-research .sp-group { margin-bottom: 1.75rem; }
.sp-research .sp-gh { font-size: 1.1rem; font-weight: 700; color: var(--sp-accent); margin: 0; padding-left: .75rem; border-left: 3px solid var(--sp-accent); }
.sp-research .sp-gt { font-style: italic; font-size: .92rem; color: var(--sp-muted); margin: .2rem 0 .5rem; padding-left: calc(.75rem + 3px); }
.sp-research .sp-lead { padding-left: 0; margin-top: -.75rem; margin-bottom: .75rem; }
.sp-research .sp-list { list-style: none; margin: 0; padding: 0 0 0 calc(.75rem + 3px); }
.sp-research .sp-list li { padding: .7rem 0; border-bottom: 1px solid var(--sp-rule); line-height: 1.5; }
.sp-research .sp-list li:last-child { border-bottom: 0; }
.sp-research .sp-list li > a:first-child { font-weight: 700; color: inherit; text-decoration: none; }
.sp-research .sp-list li > a:first-child:hover { color: var(--sp-accent); text-decoration: underline; }
.sp-research .sp-with { font-size: .88rem; color: var(--sp-muted); margin-left: .35rem; }
.sp-research .sp-meta { display: block; font-size: .82rem; color: var(--sp-accent); margin: .1rem 0 .2rem; }
.sp-research .sp-links { margin-left: .6rem; }
.sp-research .sp-links a { color: var(--sp-accent); border: 1px solid var(--sp-accent); border-radius: 3px; padding: 0 .35rem; margin-right: .3rem; font-size: .75rem; text-decoration: none; }
.sp-research .sp-links a:hover { background: var(--sp-accent); color: #fff; }
.sp-research .sp-desc { display: block; font-size: .95rem; }
.sp-research .sp-companion { display: block; font-size: .85rem; color: var(--sp-muted); margin-top: .3rem; }
.sp-research .sp-companion a { color: inherit; text-decoration: underline; }
.sp-research .sp-theme { border-top: 1px solid var(--sp-rule); }
.sp-research .sp-theme:last-of-type { border-bottom: 1px solid var(--sp-rule); }
.sp-research .sp-theme summary { display: flex; justify-content: space-between; align-items: baseline; gap: 1rem; padding: .8rem 0; cursor: pointer; list-style: none; }
.sp-research .sp-theme summary::-webkit-details-marker { display: none; }
.sp-research .sp-st { font-weight: 700; font-size: 1.02rem; }
.sp-research .sp-st::before { content: "+"; display: inline-block; width: 1.25rem; color: var(--sp-accent); font-weight: 700; }
.sp-research .sp-theme[open] .sp-st::before { content: "\2212"; }
.sp-research .sp-theme summary:hover .sp-st { color: var(--sp-accent); }
.sp-research .sp-count { font-size: .8rem; color: var(--sp-muted); white-space: nowrap; }
.sp-research .sp-theme .sp-list { padding-left: 1.25rem; padding-bottom: .5rem; }
.sp-research .sp-all { margin-top: 1.25rem; font-size: .92rem; }
.sp-research .sp-all a { color: var(--sp-accent); }
.sp-research .sp-recent { background: rgba(27,94,58,.045); border: 1px solid rgba(27,94,58,.14); border-radius: 12px; padding: 1.5rem 1.6rem .4rem; box-shadow: 0 1px 3px rgba(0,0,0,.04); }
body.dark .sp-research .sp-recent { background: rgba(111,191,143,.07); border-color: rgba(111,191,143,.22); }
.sp-research .sp-recent .sp-list li > a:first-child { font-size: 1.04rem; }
.sp-research .sp-recent .sp-desc { font-size: .97rem; }
.sp-research .sp-theme .sp-desc { font-size: .9rem; color: var(--sp-muted); }
.sp-research .sp-theme .sp-list li > a:first-child { font-size: .96rem; }
.sp-research .sp-gh .sp-idea, .sp-research .sp-st .sp-idea { font-size: .7rem; }
.sp-research .sp-st .sp-idea::before { content: none; }
.sp-research .sp-idea { display: inline-block; font-size: .72rem; font-weight: 600; letter-spacing: .02em; color: var(--sp-accent); background: rgba(27,94,58,.10); border-radius: 999px; padding: .05rem .55rem; margin-left: .45rem; vertical-align: .12em; white-space: nowrap; }
body.dark .sp-research .sp-idea { background: rgba(111,191,143,.16); }
</style>
