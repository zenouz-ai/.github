<p align="center">
  <img src="assets/zenouz-logo.png" width="560" alt="ZENOUZ.ai organization logo" />
</p>

<h1 align="center">Inspectable AI systems with accountable control</h1>

<p align="center">
  Applied research and open-source products by Kayvan Zenouz, Director of AI.<br/>
  Built to keep people capable, curious, and in control.
</p>

<p align="center">
  <a href="https://zenouz.ai"><img src="https://img.shields.io/badge/Website-zenouz.ai-0B0B0C?style=for-the-badge&logo=safari&logoColor=2DD4BF" alt="Website" /></a>
  <a href="https://linkedin.com/in/kayvan-zenouz"><img src="https://img.shields.io/badge/Kayvan_Zenouz-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Kayvan Zenouz on LinkedIn" /></a>
</p>

## Purpose

ZENOUZ.ai is a public AI lab for agentic systems, applied research, and product
experiments. Models can research, reason, and explain, while deterministic
software and human review retain authority over consequential decisions.

Work spans investing, insurance pricing, careers, energy, robotics, generative
art, and pure mathematics. It draws on current enterprise AI leadership as Director of AI in
commercial insurance, earlier roles in FTSE-100 financial services and Big Four
consulting, and a research background in pure mathematics.

## How the systems are built

- **Inspectable:** reasoning, evidence, costs, and state changes remain reviewable
- **Human-controlled:** operators can pause, correct, approve, or reject external action
- **Deterministic at the boundary:** code, not model confidence, enforces hard constraints
- **Evidence-led:** evaluations and failure cases matter more than activity or marketing metrics

## Portfolio map

<p align="center">
  <img src="https://img.shields.io/badge/1-Model_reasoning-7C3AED?style=for-the-badge" alt="Step 1: model reasoning" />
  <img src="https://img.shields.io/badge/2-Evidence_and_evaluation-2563EB?style=for-the-badge" alt="Step 2: evidence and evaluation" /><br/>
  <img src="https://img.shields.io/badge/3-Deterministic_controls-0891B2?style=for-the-badge" alt="Step 3: deterministic controls" />
  <img src="https://img.shields.io/badge/4-Human_decision-D97706?style=for-the-badge" alt="Step 4: human decision" />
</p>

The same control pattern appears across investing, career workflows, forecasting,
pricing, governed memory, simulation-first robotics, generative video, and formal
mathematics. Each project changes the
domain while keeping authority, evidence, and failure handling explicit.

## Open-source systems

### [ZenInvest](https://github.com/zenouz-ai/zeninvest)

<a href="https://github.com/zenouz-ai/zeninvest">
  <img src="assets/zeninvest-poster.png" width="100%" alt="ZenInvest project poster: a committee of three AI models and fixed risk rules, with the published result, 37.8% winning trades against about 57% needed to break even" />
</a>

An open, audited experiment in where LLMs add value to investment decisions.
A multi-LLM committee traded a paper account for six months, and an audit of 278
realised trades found no evidence of an entry edge; the result is published as a working paper. The redesign, ZEN-2, would test a
thesis-driven agent against index and rules-only arms under a decision rule
frozen in advance, while deterministic code keeps capital constraints, execution,
and the final veto.
Live operation has been paused since December 2026, and the project is kept as an
open research archive.

**Pattern:** published negative results · control arms · deterministic risk controls<br/>
**Explore:** [repository](https://github.com/zenouz-ai/zeninvest) · [project brief](https://zenouz.ai/projects/zeninvest/) · [working paper](https://github.com/zenouz-ai/zeninvest/blob/main/docs/HONEST_AI_VALUE_REVIEW.md)

<sub>Research proof of concept on a paper-trading account, now paused. Not financial advice.</sub>

### [ZenGrowth](https://github.com/zenouz-ai/zengrowth)

<a href="https://github.com/zenouz-ai/zengrowth">
  <img src="assets/zengrowth-poster.png" width="100%" alt="ZenGrowth project poster showing an auditable career operating system and evidence-grounded application workflow" />
</a>

A local-first career operating system for role discovery, evidence-grounded
applications, interviews, offers, and later career transitions. Grounding gates
block unsupported claims, while audit trails and human approval keep external
actions under operator control.

**Pattern:** verified evidence · explainable ranking · human-controlled workflow<br/>
**Explore:** [repository](https://github.com/zenouz-ai/zengrowth) · [project brief](https://zenouz.ai/projects/zengrowth/) · [working paper](https://github.com/zenouz-ai/zengrowth/blob/main/output/pdf/zengrowth-grounded-not-automated-v0.4.pdf)

<sub>Working system under prospective evaluation. Generated materials require human review.</sub>

## Mathematics and formal proof

### [Skew braces of order p³](https://github.com/zenouz-ai/skew-braces-p3)

<a href="https://github.com/zenouz-ai/skew-braces-p3">
  <img src="assets/skew-braces-poster.png" width="100%" alt="Skew braces of order p³: the symmetric table of results beside the Heisenberg group with 125 elements and its mirror image in a bronze gear ring" />
</a>

A thesis in pure mathematics, reworked with AI agents and checked by the Lean
proof assistant. The work corrected two values in the thesis and led to a
duality that explains why its tables are symmetric. A second paper records
how the agents were organised, with the time, the tokens and the errors.

**Pattern:** AI writes the formal proofs · Lean checks them · a person chooses the questions and approves the main statements<br/>
**Explore:** [repository](https://github.com/zenouz-ai/skew-braces-p3) · [paper on arXiv](https://arxiv.org/abs/2612.43968) · [project brief](https://zenouz.ai/writing/skew-braces-thesis-to-lean/) · [process paper](https://github.com/zenouz-ai/skew-braces-p3/blob/main/process/main.pdf) · [archive](https://doi.org/10.5281/zenodo.25665168)

<sub>By Kayvan Nejabati Zenouz. Preprints, not yet peer reviewed.</sub>

## Generative art and investigation

### [Other People's Windows](https://github.com/zenouz-ai/other-peoples-windows)

<a href="https://zenouz.ai/projects/other-peoples-windows/">
  <img src="assets/other-peoples-windows.jpg" width="100%" alt="Other People's Windows: six AI-generated London windows at dusk, a chip shop, a café, a high-rise, a florist, a basement kitchen and a front room with a dog" />
</a>

A generative video artwork and an open investigation into directing image and
video models: thirty AI-generated London windows at dusk, from closing time to
bedtime, toured by a virtual camera. Image and video models were compared on the
same prompts, and every take is measured for camera drift, tremble, and unwanted
sound before it is repaired and looped in code.

**Pattern:** models compared on fixed prompts · measured quality checks · a ledger of every paid call<br/>
**Explore:** [repository](https://github.com/zenouz-ai/other-peoples-windows) · [project page](https://zenouz.ai/projects/other-peoples-windows/) · [film](https://youtu.be/0D90ZbpSdlI) · [findings](https://github.com/zenouz-ai/other-peoples-windows/blob/main/docs/FINDINGS.md)

<sub>Every person and place is AI-generated. Code under MIT; the artwork is all rights reserved.</sub>

### [The Loom of Verrow](https://github.com/zenouz-ai/loom-of-verrow)

<a href="https://zenouz.ai/projects/loom-of-verrow/">
  <img src="assets/loom-of-verrow.jpg" width="100%" alt="The Loom of Verrow, a still from the film: young engineers in dark clothes lean over a machine whose light falls on their faces, in teal and mustard screenprint style" />
</a>

A 24-minute animated fable, adapted from Kayvan Zenouz's own book and made by one person with
generative AI. A great House sells a machine that nobody can explain. The pictures,
moving shots, and voices are AI-generated; every spoken word comes from the book, and
code checks each line against it. New spending was about $41.

**Pattern:** every line checked against the book · a dry run and a budget before every paid call · costs and failures published<br/>
**Explore:** [repository](https://github.com/zenouz-ai/loom-of-verrow) · [how it was made](https://zenouz.ai/projects/loom-of-verrow/) · [findings](https://github.com/zenouz-ai/loom-of-verrow/blob/main/docs/FINDINGS.md)

<sub>The film is finished and not yet public. Code under MIT; the film and book are all rights reserved.</sub>

### [Ah Innocent People of the Mountains](https://github.com/zenouz-ai/innocent-people)

<a href="https://zenouz.ai/projects/innocent-people/">
  <img src="assets/innocent-people.jpg" width="100%" alt="Ah Innocent People of the Mountains, a still from the film: a hooded figure in charcoal wool stands in a doorway, seen from behind, and a crowd of small felt puppets in bright colours have all turned to look" />
</a>

A five-minute puppet film from Kayvan Zenouz's own story in verse, made by one person with
generative AI. A man climbs with no map, harness or suncream; a crowd that has
everything watches one another. The pictures, some of the movement, and the voices are
AI-generated; the words were written in 2021 without AI, and code checks that every one
is spoken. New spending was about $5.

**Pattern:** the whole story spoken, unchanged · code moves what the video model could not · costs and failures published<br/>
**Explore:** [repository](https://github.com/zenouz-ai/innocent-people) · [how it was made](https://zenouz.ai/projects/innocent-people/) · [findings](https://github.com/zenouz-ai/innocent-people/blob/main/docs/FINDINGS.md)

<sub>No puppets were built. The film is finished and not yet public. Code under MIT; the film and story are all rights reserved.</sub>

## Research track

<p>
  <img src="https://img.shields.io/badge/Governed_memory-7C3AED?style=flat-square" alt="Governed memory" />
  <img src="https://img.shields.io/badge/Forecasting-2563EB?style=flat-square" alt="Forecasting" />
  <img src="https://img.shields.io/badge/Pricing-0891B2?style=flat-square" alt="Pricing" />
  <img src="https://img.shields.io/badge/Robotics-059669?style=flat-square" alt="Robotics" />
  <img src="https://img.shields.io/badge/Evaluation-D97706?style=flat-square" alt="Evaluation" />
</p>

- **[ZenArena](https://zenouz.ai/writing/zenarena-governed-memory/):** tests whether a frozen model improves through governed memory alone
- **[ZenForecast](https://zenouz.ai/writing/zenforecast-agentic-forecasting/):** combines probabilistic forecasts with leakage-resistant evaluation and an append-only record
- **[ZenRate](https://zenouz.ai/writing/zenrate-agentic-pricing/):** keeps deterministic pricing maths separate from agent advice, explanation, and audit
- **[ZenLab](https://zenouz.ai/writing/zenlab-agentic-sandbox/):** qualifies agentic techniques through small, reproducible experiments and promotion gates
- **[Stitch](https://zenouz.ai/writing/stitch-digital-twin/):** tests a wildlife-safe canal-cleaning robot in simulation before hardware spend
- **[Matroid grid RL](https://zenouz.ai/writing/matroid-grid-rl-negative-result/):** a pre-registered study of a solver-free graph-theoretic mask for grid-control RL, reported as a negative result
- **[Insurance models](https://zenouz.ai/writing/insurance-foundation-model-ranking/):** a test of a foundation model against the standard motor pricing method on public data, with a mixed result

Explore the [project index](https://zenouz.ai/projects/),
[research and publications](https://zenouz.ai/research/), and
[R&D writing](https://zenouz.ai/writing/) for architecture, evidence, and caveats.

> **Independent work.** ZENOUZ.ai is personal, non-commercial research and
> development, separate from professional employment. It is shared for research
> and demonstration.

---

<p align="center"><i>Building AI that makes humans more capable, curious, and in control.</i></p>
