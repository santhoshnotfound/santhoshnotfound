<!--
  Profile README for santhoshnotfound.
  Items marked TODO need your confirmation before publishing (see bottom of file).
-->

<img src="assets/banner.svg" alt="Santhosh Sivaprakasam. AI research, computer vision, machine learning." width="100%">

<p>
  <a href="#current-focus"><code>01 focus</code></a> &nbsp;
  <a href="#selected-work"><code>02 work</code></a> &nbsp;
  <a href="#research"><code>03 research</code></a> &nbsp;
  <a href="#toolkit"><code>04 toolkit</code></a> &nbsp;
  <a href="#outside-the-editor"><code>05 outside</code></a> &nbsp;
  <a href="#contact"><code>06 contact</code></a>
</p>

Second-year computer science student at Chennai Institute of Technology. I like finding out how models actually behave, by running the experiment, rather than trusting the claim. Right now that means lightweight vision-language models, quantization, and time-series forecasting. I'm looking for research internships in AI and computer vision.

<br>

<img src="assets/kicker-01.svg" alt="01 Now" width="100%">

## Current focus

Four directions. Not all of them are active projects; the first two are research questions I'm working through, the others are work I've built and am still learning from.

| | | |
|---|---|---|
| `01` | **Efficient vision-language models** | How small VLMs behave on real tasks such as OCR when compute is limited. |
| `02` | **Quantization and evaluation** | What FP16, INT8 and INT4 change, and whether the answer depends on the architecture. |
| `03` | **Statistical and neural forecasting** | Whether a neural network can still extract signal from a statistical model's residuals. |
| `04` | **Practical AI engineering** | Turning an idea into something that runs end to end, with a working interface. |

<br>

<img src="assets/kicker-02.svg" alt="02 Work" width="100%">

## Selected work

### 01 &nbsp; Vision-language model quantization

`AI RESEARCH` · `COMPUTER VISION`

<img src="assets/viz-quantization.svg" alt="Schematic grid of four small vision-language models against FP16, INT8 and INT4 precision, with stacked outlines for random seeds. No results shown." width="100%">

**Question.** Do lightweight VLMs lose accuracy at lower precision in the same way, or does it depend on the architecture?

**Approach.** Post-training quantization of four small models (SmolVLM, TinyLLaVA, LLaVA-OneVision, Moondream2) at FP16, INT8 and INT4, evaluated with OCR-related tasks across multiple random seeds.

**Status.** Experimental. Results are specific to the models, settings and tasks tested, and I don't claim they generalise.

<details>
<summary><code>Experimental design</code></summary>

<br>

| | |
|---|---|
| Models | SmolVLM · TinyLLaVA · LLaVA-OneVision · Moondream2 |
| Precision | FP16 · INT8 · INT4 |
| Evaluation | OCR-related tasks |
| Repetition | Multiple random seeds |
| Focus | Architecture-specific robustness |

</details>

<!-- TODO: add repository link and paper link for the VLM quantization work -->

<br>

### 02 &nbsp; Reservoir forecasting

`TIME SERIES` · `MACHINE LEARNING`

<img src="assets/viz-forecast.svg" alt="Schematic with synthetic curves: observed series, SARIMA baseline, SARIMA with neural residual correction, and residual bars. Illustrative, not data." width="100%">

**Question.** For Chennai reservoir storage, can a neural network improve on a SARIMA model by learning from its residuals?

**Approach.** Three models compared on monthly storage data: SARIMA, SARIMA-ANN and SARIMA-LSTM, with a Streamlit dashboard to explore the outputs.

**What I took from it.** The answer depended on how the SARIMA baseline was set up. With a carefully specified rolling baseline the residuals left little for a neural model to learn, so the evaluation setup mattered as much as the model.

<details>
<summary><code>Implementation notes</code></summary>

<br>

- Models: SARIMA, SARIMA-ANN, SARIMA-LSTM
- Data: monthly reservoir storage, 2003–2021
- Demo: Streamlit app (`app.py`)
- Evaluation: rolling and static SARIMA baselines compared

</details>

[`santhoshnotfound/reservoir-forecasting`](https://github.com/santhoshnotfound/reservoir-forecasting)

<br>

### 03 &nbsp; Career Architect

`AI ENGINEERING`

<img src="assets/viz-career.svg" alt="Schematic of a prerequisite graph with topic nodes and one highlighted path from start to goal. Illustrative." width="100%">

**Problem.** Learning plans are usually flat lists. Topics depend on each other, so the order matters.

**Approach.** Model topics as a prerequisite graph and generate a learning roadmap by finding a path through it.

<details>
<summary><code>Stack</code></summary>

<br>

Python · NetworkX · FastAPI · SQLAlchemy · Dijkstra's algorithm · D3.js · ReportLab

</details>

[`santhoshnotfound/career-architect`](https://github.com/santhoshnotfound/career-architect)

<br>

<img src="assets/kicker-03.svg" alt="03 Research" width="100%">

## Research

Themes: efficient vision-language models · post-training quantization · model evaluation · hybrid time-series forecasting · neural residual modelling.

| Ref | Title | Area | Status |
|---|---|---|---|
| R1 | *When Does Neural Residual Correction Help? Evaluating SARIMA-Neural Reservoir Storage Hybrids* | Time series | Manuscript written (TODO: confirm status) |
| R2 | Post-training quantization of lightweight vision-language models | Vision-language models | Manuscript written (TODO: confirm title and status) |

Neither entry is listed as published. Links will go here once there is something public.

<br>

<img src="assets/kicker-04.svg" alt="04 Toolkit" width="100%">

## Toolkit

Things I have used in the projects above, not a list of things I claim to master.

| | |
|---|---|
| **Language** | Python |
| **ML** | PyTorch · Transformers · quantization · vision-language models |
| **Forecasting** | Statsmodels · NumPy · Pandas · Scikit-learn |
| **Backend and tools** | FastAPI · SQLAlchemy · NetworkX · Streamlit · Git |

<!-- TODO: confirm PyTorch/Transformers/Scikit-learn against the actual repositories -->

<br>

<img src="assets/kicker-05.svg" alt="05 Outside" width="100%">

## Outside the editor

- Interested in Japan and the Japanese language; took part in an international Japan Global Exposure Program.
- Finalist and presenter at AI for Sustainability 2026 and at CreateX.

<br>

<img src="assets/kicker-06.svg" alt="06 Contact" width="100%">

## Contact

[GitHub](https://github.com/santhoshnotfound)

<!-- TODO: add LinkedIn and email lines here once confirmed -->
