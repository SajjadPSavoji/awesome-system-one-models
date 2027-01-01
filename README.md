<div align="center">

# Awesome System-1 Decision Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Models that make structured, probabilistic choices among query-specified options in a single forward pass, with no autoregressive reasoning or text generation.**

[![Last commit](https://img.shields.io/github/last-commit/SajjadPSavoji/awesome-system-1-decision-models?color=green)](https://github.com/SajjadPSavoji/awesome-system-1-decision-models/commits/main)
![Entries](https://img.shields.io/badge/entries-363-blue)
![Updated](https://img.shields.io/badge/updated-daily-orange)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/SajjadPSavoji/awesome-system-1-decision-models/blob/main/CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

> **This is a mirror of [awesome-system-1-decision-models](https://github.com/SajjadPSavoji/awesome-system-1-decision-models).** Same content, rebuilt from the same data. Please star and open pull requests there.

Models that make structured, probabilistic choices among query-specified options in a single forward pass, with no autoregressive reasoning or text generation. They act as fast actors, judges or teachers inside long-horizon LLM agents. The term took off with [SO-Arena: Benchmarking the Capability Spectrum and Reliability of System One Models](https://arxiv.org/abs/2611.15777). This list tracks the papers, code, benchmarks and critiques that follow. It is rebuilt from [`data/entries.json`](https://github.com/SajjadPSavoji/awesome-system-1-decision-models/blob/main/data/entries.json).

## 🔥 Recently Added

- **2027-01-01** · [SingGuard-RSI: A Unified Policy-Adaptive Decision Guardrail with Co-Evolving Harness](https://arxiv.org/abs/2612.49854) (Judge / Verifier)
- **2027-01-01** · [Mentioum/decision-mcp](https://github.com/Mentioum/decision-mcp) (APIs & Specifications)
- **2027-01-01** · [SoundBlaster/SwiftDecision](https://github.com/SoundBlaster/SwiftDecision) (APIs & Specifications)
- **2027-01-01** · [Thinking Fast About Claims: System One Models versus Small LLMs for Zero-Shot Fact-Checking Verdicts](https://github.com/lucasfrag/fact-checking-system-one) (Capability Spectrum)
- **2026-12-31** · [QuantumHW/DCRM](https://arxiv.org/abs/2611.00774) (Actor)
- **2026-12-31** · [RestoreJev: Learning Agentic Image Restoration with System One Decisions](https://arxiv.org/abs/2612.49100) (Actor)
- **2026-12-30** · [SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models](https://arxiv.org/abs/2612.46406) (Capability Spectrum)
- **2026-12-30** · [Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346) (Judge / Verifier)
- **2026-12-30** · [M0-AR/ghariza](https://github.com/M0-AR/ghariza) (Actor)
- **2026-12-30** · [strands-agents/strands-decider](https://github.com/strands-agents/strands-decider) (Actor)
- **2026-12-29** · [A Second Look at System One: What Reranking Benchmarks Miss](https://arxiv.org/abs/2612.45640) (Calibration & Reliability)
- **2026-12-29** · [Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games](https://arxiv.org/abs/2612.43281) (Capability Spectrum)

## Contents

- [🧠 Models & Methods](#-models--methods) (99)
  - [Distillation & Adaptive Computation](#distillation--adaptive-computation) (56)
  - [Hybrid Fast/Slow Decision Making](#hybrid-fastslow-decision-making) (39)
  - [Security & Provenance](#security--provenance) (2)
- [🤖 Roles in Agents](#-roles-in-agents) (130)
  - [Actor](#actor) (64)
  - [Judge / Verifier](#judge--verifier) (63)
  - [Teacher for RL](#teacher-for-rl) (3)
- [⚙️ Inference Systems](#-inference-systems) (20)
  - [State Forking & Prefix Reuse](#state-forking--prefix-reuse) (8)
  - [APIs & Specifications](#apis--specifications) (12)
- [📊 Benchmarks & Evaluation](#-benchmarks--evaluation) (96)
  - [Capability Spectrum](#capability-spectrum) (54)
  - [Calibration & Reliability](#calibration--reliability) (42)
- [🧪 Speech & Audio](#-speech--audio) (3)
- [🧪 Embodied & Driving](#-embodied--driving) (3)
- [🧪 Wireless & Radio Frequency](#-wireless--radio-frequency) (2)
- [🧪 Medical & Clinical](#-medical--clinical) (2)
- [📚 Foundations and Related Fields](#-foundations-and-related-fields) (8)
- [Legend](#legend)
- [How This List Is Maintained](#how-this-list-is-maintained)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [Citation](#citation)

## 🧠 Models & Methods

*Building and training System One decision models.*

<details>
<summary><b>General (2)</b></summary>

- **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416)**  
  Tiancheng Zhao, Peng Liu, Yibo Ma, Chunxin Fang, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11416)]  
  Maps instructions and multimodal context to probabilities over candidates in one forward pass, using a Mixture of Readouts. Introduces MADI, a benchmark of 4,400 image and video decisions. VLX-Decide-27B scores 85.9 on MADI, leading 29 baselines; the 2B model scores 80.4.

- **[FinJev: A System One Model for Multi-Task Financial Risk Scoring](https://arxiv.org/abs/2612.07148)**  
  Yaodong Yang, Hongyao Tang, Yi Ma, Xingyu Fan, et al. · *Preprint* · 2026-12-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.07148)]  
  Fine-tunes Clef-Flash (9B) to return event probabilities as financial risk scores, evaluated on JevFinBench (39,914 test cases, 31 tasks). Reports macro ROC-AUC rising from 0.6449 to 0.7805, and macro recall at a 10% review budget from 22.5% to 38.5%, relative to Clef-Flash.

</details>

<a id="distillation--adaptive-computation"></a>

<details>
<summary><b>Distillation & Adaptive Computation (56)</b></summary>

- **[When Do System One Models Pay Off? Diagnosing and Adapting Typed Decision Models for Code-Mixed Classification](https://arxiv.org/abs/2612.37559)**  
  Mahindra University · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37559)]  
  Studies typed decision models on 13 code-mixed classification datasets in 8 language pairs. Proposes Translate and Refit, which keeps the model frozen. With 8 labels per class, Kev-9B with it beats tuned XLM-R and SetFit by 13.9 and 11.6 macro-F1 points. With 32 labels it is non-inferior to both encoders.

- **[INSTINX (EttinSetNet-48M)](https://github.com/maavu/INSTINX)**  
  maavu · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/maavu/INSTINX)] [[Project](https://huggingface.co/spaces/msvishnu/INSTINX)] [[Model](https://huggingface.co/msvishnu/ettin-setnet-48m)] ![GitHub stars](https://img.shields.io/github/stars/maavu/INSTINX?style=social)  
  48M-parameter System One decision model that scores up to 256 candidates in a single non-autoregressive forward pass over 7,999 tokens, supporting choice, yes/no and score primitives. Reports a public index of 13.37 on Decision Index 0.3 (37 benchmarks) and runs 4.6x to 7.6x faster than an unshared bidirectional cross-encoder.

- **[Highly Efficient Cache-Compliant Sequence Labelling Using Parallel Decision Probes](https://arxiv.org/abs/2612.24258)**  
  Rishi Ravikumar, Riza Batista-Navarro · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24258)]  
  Sequence labelling with decoder LLMs using independent probes that decide a label for each token in parallel on the KV cache. Reports labelling up to 63× faster and training up to 2.8× faster, matching or exceeding fine-tuned LLM baselines across four open-weight models and three benchmarks. Probe independence enables early exit and streaming.

- **[Valen-Decision-1.5 Technical Report](https://arxiv.org/abs/2612.19976)**  
  Valen-Team · *Preprint* · 2026-12-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.19976)] [[Code](https://github.com/Valen-Team/Valen)] [[Project](https://valen-team.github.io/)] [[Model](https://huggingface.co/Valen-Team)] ![GitHub stars](https://img.shields.io/github/stars/Valen-Team/Valen?style=social)  
  Open family of five System One multimodal decision models (0.8B to 27B) that return probabilities for predicates, choices and ordinal scores in one forward pass, with an anchor-free grounding head. The 27B model leads five 27B-class peers on eight of nine shared tracks, scoring 82.8 on Decision Index Vision and 74.6 on Text. Released under Apache 2.0.

- **[tunsuy/system-one](https://github.com/tunsuy/system-one)**  
  tunsuy · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Code](https://github.com/tunsuy/system-one)] [[Model](https://huggingface.co/tsmarshal/System-One-0.8B-v2.2)] ![GitHub stars](https://img.shields.io/github/stars/tunsuy/system-one?style=social)  
  0.8B decision model for agent loops on Qwen3.5-0.8B-Base: tool selection, routing, calibrated candidate scoring. Trains per-candidate branches, infers with shared-prefix forking, reads layer 16 of 24. Reports Decision Index 0.3 public index 21.27 on a locally rebuilt suite (not official), in-domain ECE 0.027, median latency ~54ms.

- **[JevPTS: Prefill Time Scaling for System-1 Decision Models](https://arxiv.org/abs/2612.15110)**  
  Yuheng Lu, Zeming Liu, Zeyang Lei, Yunhong Wang et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15110)]  
  Training-free prefill-time scaling: the model rereads decision-relevant input fields without generating tokens, then gives one readout. This improves 29 of 32 evaluation scores over the native layout. JevPTS-Adaptation uses mixed-budget training and reaches 90.48% on JevBench. JevPTS-Gating improves token efficiency. Layerwise analyses study cross-copy evidence integration.

- **[tkhshtsh0917/torenia](https://github.com/tkhshtsh0917/torenia)**  
  tkhshtsh0917 · *GitHub* · 2026-12-06 · `💻 code / results`  
  [[Code](https://github.com/tkhshtsh0917/torenia)] ![GitHub stars](https://img.shields.io/github/stars/tkhshtsh0917/torenia?style=social)  
  Toolchain for a small Japanese decision model for search agents that returns the probability that retrieved evidence satisfies a question, so the agent can stop or keep searching. Covers synthetic data, Qwen3.5-4B LoRA training, GGUF export for llama.cpp, and threshold calibration. No trained model is published yet.

- **[prompt2adapter: From a Task Description to a System 1.5 Adapter](https://arxiv.org/abs/2612.08325)**  
  IBM Research · *Preprint* · 2026-12-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.08325)] [[Code](https://github.com/IBM/prompt2adapter)] ![GitHub stars](https://img.shields.io/github/stars/IBM/prompt2adapter?style=social)  
  Turns a task description and few examples into LoRA adapters, with three open-weight teachers labeling data. On toxic comments, adapters from four examples without review come within 1.5 to 2.5 points of a reasoning student, using 2 output tokens against 543.

- **[Beyond Reweighting: Architectural Post-Training for Reasoning LLMs](https://arxiv.org/abs/2612.02014)**  
  BoHao Chen · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.02014)]  
  Proposes Architectural Post-Training: freeze a pretrained backbone and train only inserted modules. One case attaches a decision head to a long-context reasoning model so it emits probabilities over a small action set in one step, using tacit self-distillation. Another loops a frozen middle core for latent computation. Specifies evaluation on a public leaderboard and SWE-bench Verified (wall-clock and tokens). Includes a reference implementation.

- **[izam-mohammed/decisionsmith](https://github.com/izam-mohammed/decisionsmith)**  
  izam-mohammed · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/izam-mohammed/decisionsmith)] ![GitHub stars](https://img.shields.io/github/stars/izam-mohammed/decisionsmith?style=social)  
  Python library that starts with an LLM teacher, logs its typed decisions from Pydantic schemas, calibrates and fine-tunes a System One student (Jev, Laya) on them, and moves fields to the student by confidence threshold and audit. README cites Laya benchmarks of 0.36 accuracy before fine-tuning and 0.77 after.

- **[JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search](https://arxiv.org/abs/2611.37474)**  
  Nanjing University; Shanghai AI Laboratory · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37474)]  
  A coding agent proposes and refines decision procedures for training-free decision models, and an independent judge admits only candidates that rely on the model. One procedure found on one model transfers to five open models and six unseen tasks, raising average score from 51.9% (LLM2Jev) to 60.0% while running 5.3 times faster.

- **[Training decision models for simulating human respondents](https://arxiv.org/abs/2611.31613)**  
  McGill University · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31613)]  
  Updates decision-model (System One) weights on historical respondent-level choice microdata by conditional maximum likelihood, without target-study data. Across three model scales, training on two discrete choice experiments lowers treatment-effect error by 22% to 89% on four held-out studies from new domains. A small choice-trained model beats a larger off-the-shelf model on three of four.

- **[Jeveration: System One Models Now Generate](https://arxiv.org/abs/2611.24738)**  
  National University of Singapore · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.24738)] [[Code](https://github.com/Carol-lyh/Jeveration)]  
  Builds on a frozen vision-language model and conditions all positions on a shared random state, so one checkpoint does text-to-image, image-to-image and dense prediction, each in one forward pass. Generates a 512x512 image in 78 ms, up to 122x faster than existing unified models, with competitive image quality.

- **[MedJev: A System One Vision-Language Decision Model for Fast and Effective Medical Image Understanding](https://arxiv.org/abs/2611.20992)**  
  Fan Zhang, Hao Wu, Jinyang Wu, Hongyu Qu, et al. · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20992)] [[Code](https://github.com/zfkarl/MedJev)] ![GitHub stars](https://img.shields.io/github/stars/zfkarl/MedJev?style=social)  
  MedJev maps medical images, questions and candidate answers to decisions in one multimodal forward pass. It removes the upper language layers and generative output, and adds a query-key decision head with an MLP residual. MedJev-4B, built on Qwen3.5-4B, gains 7.93% absolute accuracy and 6.04x end-to-end speedup across four medical benchmarks.

- **[Teloplex-Inc/reflex](https://github.com/Teloplex-Inc/reflex)**  
  Teloplex-Inc · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/Teloplex-Inc/reflex)] ![GitHub stars](https://img.shields.io/github/stars/Teloplex-Inc/reflex?style=social)  
  Open learning layer for agent stacks. Reads agent traces into a local ledger, finds recurring work, and is designed to move it to code and small calibrated decision models once outcome evidence supports it. Trace ledger, importers and analysis are built; decision models run in shadow. Pre-1.0.

- **[ooo-hq/zils-agent-skills](https://github.com/ooo-hq/zils-agent-skills)**  
  ooo-hq · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/ooo-hq/zils-agent-skills)] ![GitHub stars](https://img.shields.io/github/stars/ooo-hq/zils-agent-skills?style=social)  
  Claude Code and Cursor plugin with zils-fit and zils-train skills, plus an MCP server. It finds decision calls in a repository, measures Zils on them, prepares data, trains a custom Zils decision model under an approved cost limit, and calls it.

- **[UltraBERT-JEV: Encoder models for System One Applications](https://arxiv.org/abs/2611.17867)**  
  Astarag Mohapatra · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.17867)]  
  Compares four fine-tuning recipes for UltraBERT-380M that pick one of several options in one forward pass with one mask per option. Trained on the same data as Qwen3-0.6B (67.6% test accuracy), the encoder reaches 69.7% to 72.1%. It takes 29 ms per decision against 68 ms on an A100.

- **[S1Pert: Scalable Target-Specific Gene Response Prediction with System-One Intelligence](https://arxiv.org/abs/2611.17705)**  
  South China University of Technology · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.17705)]  
  A System-One framework for target-specific gene response prediction with non-autoregressive online inference. A frozen System-One encoder extracts reusable representations; pair interactions are cached offline and a lightweight hierarchical cross-attention decoder integrates them. Reports improved response discrimination with efficient inference across cellular contexts.

- **[From Large Language Models to Efficient System One Models via Adaptive Computation](https://arxiv.org/abs/2611.16321)**  
  Minh-Anh Nguyen · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16321)] [[Code](https://github.com/minhkks/NestOne)]  
  Finds decision information concentrated in intermediate layers, with the final six layers removable without loss. Proposes NestOne, which jointly trains a full model with prefix sub-models sharing a decision head via self-distillation, plus a gate at each exit. Matches or outperforms independently trained models at every depth across seven decision benchmarks.

- **[Blackteaxx/DecisionForge](https://github.com/Blackteaxx/DecisionForge)**  
  Blackteaxx · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/Blackteaxx/DecisionForge)] ![GitHub stars](https://img.shields.io/github/stars/Blackteaxx/DecisionForge?style=social)  
  Turns a decision scenario into JEV-format Choice, Noul and Score data with checker-based repair, trains native decision models (Unsloth, ms-swift, Laya, OpenJev) and evaluates them against Jev, LLM2Jev, AnyJev and chat baselines over 7 domains and 15 benchmarks. Driven by coding-agent skills.

- **[Small Heads, Strong Decisions: A Controlled Study of Typed-Decision Models](https://arxiv.org/abs/2611.15592)**  
  Ritvik Rastogi · *Preprint* · 2026-11-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.15592)]  
  Re-implements five readouts under one protocol (same backbone, 15 public training sources, recipe, seed). On Qwen3-0.6B every readout reaches 81.3-82.0% in-domain accuracy; a 0.5M-parameter cosine head matches a 27M joint schema head at half the inference time. Moving to Qwen3-4B adds 4 points in-domain and 11 on held-out sources.

- **[VizuaraAI/system-one-from-scratch](https://github.com/VizuaraAI/system-one-from-scratch)**  
  VizuaraAI · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/VizuaraAI/system-one-from-scratch)] ![GitHub stars](https://img.shields.io/github/stars/VizuaraAI/system-one-from-scratch?style=social)  
  A rebuild of CLM-8B, with frozen Qwen3-8B and two small state/action heads, reconstructing the pre-, mid- and post-training stages from the authors' public checkpoint settings. Includes a verifier fine-tune on DeepSWE steps and held-out evaluation scripts.

- **[Towards Foundation Decision Models: Drex](https://arxiv.org/abs/2611.07854)**  
  Nischay Dhankhar, Alisher Amantay, Zhanibek Datbayev, Darkhan Akhmetov, et al. · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.07854)] [[Code](https://github.com/nace-ai/drex-decision-models)] [[Model](https://huggingface.co/nace-ai)]  
  Four open decision models (8B, 9B, 35B-A3B, 27B) trained with SFT plus reinforcement learning from adjusted feedback (RLAF). On Decision Index 0.4.1, Max scores 67.52 on the public suite vs 60.70 for Jev 1.14.0, and answers a typical request in 183 ms.

- **[Every Pixel Is an Option: A System One Model for Medical Ultrasound Biometry](https://arxiv.org/abs/2611.03360)**  
  Moein Heidari, Junbo Rao, Yudan Chen, Yasamin Medghalchi, et al. · *Preprint* · 2026-11-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.03360)]  
  Kev-Bio, a vision-language model that uses decision representations of the language model to generate queries per caliper endpoint, matched against dense ultrasound features to produce spatial probability maps. On the nine-view FU/GU Biometry 2026 dataset it reaches a mean radial error of 22.50 pixels and measurement MAE of 15.38.

- **[Honest Small Decision Models for Finance: Scale, Specialization Collapse, and Mixed-Corpus Remediation](https://arxiv.org/abs/2611.03755)**  
  Ajitabh Kumar · *ICAIF 2026 Workshop* · 2026-11-02 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2611.03755)]  
  Trains System-1 decision models across two families and nine rungs from 0.8B to 32B with one LoRA recipe on a public benchmark and two finance corpora. Narrow fine-tuning costs general decision competence 9-45 points; on reality-labeled outcomes every rung lands at the prior baseline (accuracy 0.37-0.38) with calibrated flat probabilities.

- **[Endgame-Labs/understudy](https://github.com/Endgame-Labs/understudy)**  
  Endgame-Labs · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/Endgame-Labs/understudy)] ![GitHub stars](https://img.shields.io/github/stars/Endgame-Labs/understudy?style=social)  
  CPU-only drop-in proxy for System One models (Jev, Rune, Clef). It forwards requests to the lead model and trains small CPU 'understudents' on the answers. Eleven designs compete per question type. A student that reaches near-parity with the lead graduates and answers itself. Sampled audits against the lead demote students that slip.

- **[EDU-Jev Training System-One Decision Models for Education](https://arxiv.org/abs/2610.41079)**  
  King's College London · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.41079)]  
  A family of 0.8B, 2B and 4B single-pass decision models with a pointer head, trained in one supervised stage with soft cross-entropy. Across twelve education benchmarks EDU-Jev 4B averages 67.6% accuracy, 9.4 points above the strongest of five commercial decision APIs. The 2B model processes about 150 decisions per second on one H100.

- **[agentscope-ai/Piccolo](https://github.com/agentscope-ai/Piccolo)**  
  agentscope-ai · *GitHub* · 2026-10-26 · `💻 code / results`  
  [[Code](https://github.com/agentscope-ai/Piccolo)] [[Project](https://decisionplayground.agentscope.io/)] [[Model](https://huggingface.co/agentscope-ai/Piccolo-27B)] ![GitHub stars](https://img.shields.io/github/stars/agentscope-ai/Piccolo?style=social)  
  4B, 9B and 27B decision models (plus VL variants) returning structured decisions and candidate probabilities for agent tool review, context retention and data workflows. Piccolo-27B-VL scores 75.59 on Decision Index Vision Full, reported as first on the leaderboard.

- **[A general-purpose System One decision model for clinical records](https://arxiv.org/abs/2610.27099)**  
  Andrew Zhang, Trinh T. L. Vuong, Sophia J. Wagner, Dongmin Bang, et al. · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.27099)]  
  Clinical System One (CS1), a 4B decision model trained on 12.4 million questions from 3.6 million patients. On 963,408 held-out patients it outperformed open decision models up to 27B on 13 of 14 tasks, with 6.4-fold faster inference on a matched workload. Paired with an LLM agent, it uses 690-fold fewer LLM tokens in trial screening.

- **[UniJev: Separating Accuracy from Calibration in Trimodal System One Decision Models](https://arxiv.org/abs/2610.25784)**  
  Jianing Wang, Youwen Jian, Derong Wang, Jinyang Yu, et al. · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25784)]  
  A shared-head framework for text, image and video decisions. SFT improves accuracy across all three modalities while existing RLCD algorithms change accuracy little. Proposes Cora, which aligns binned confidence with empirical accuracy and lowers image and video ECE at 2B and 9B while preserving accuracy.

- **[Narrow Decision Models: A System-1 Architecture for Calibrated, Typed Decisions](https://arxiv.org/abs/2610.25553)**  
  Carlos André Antunes, Aldry Albuquerque, Gabriel de Melo Schmith, Natã Batista, et al. · *Preprint* · 2026-10-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25553)]  
  Describes small, organization-specific decision models with a prefix-tree serialization and block attention mask so answers are invariant to option order and independent of other questions. A first instance trained on real legal documents agrees with the production LLM classifier on 91% of held-out documents.

- **[JEV InvariantOne: Order-Equivariant Decision Model & Zero-Bias Action Routing for AI Agents](https://github.com/tradertanmay/InvariantOne)**  
  tradertanmay · *GitHub* · 2026-10-17 · `💻 code / results`  
  [[Code](https://github.com/tradertanmay/InvariantOne)] [[Model](https://huggingface.co/TanmaySah/InvariantOne-v1)] ![GitHub stars](https://img.shields.io/github/stars/tradertanmay/InvariantOne?style=social)  
  Decision model that encodes each candidate option independently on a Qwen3.5-4B-Base backbone with LoRA and a comparative head, so scores are permutation-equivariant by construction. Audit: distributional TVD 0.000000 across tested permutations; 1.56% top-choice flip rate in tied cases. Output probabilities use a frozen temperature of 1.0091.

- **[MJev-Spatial: System One Spatial Intelligence via Native Attention Matching](https://arxiv.org/abs/2610.22276)**  
  Luozheng Qin, Yuhan Zhu, Changhai Zhou, Qian Qiao, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22276)] [[Code](https://github.com/Fr0zenCrane/MJev-Spatial)]  
  Scores each candidate with the backbone's pretrained query and key projections without adding parameters, with coarse-to-fine classification for numeric and point prediction. Built on Qwen3.5-4B, it scores 65.64% overall among eight models, ranks first on seven of twelve benchmarks, and runs 2.5 times faster than the fastest autoregressive baseline.

- **[Intern-Decision: Efficient Multimodal Decision Making with Autoregressive Masked Language Modeling](https://arxiv.org/abs/2610.22131)**  
  Shanghai AI Lab · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22131)] [[Code](https://github.com/InternLM/Intern-Decision)]  
  0.8B, 2B and 4B multimodal decision models using one decision placeholder per field in a JSON skeleton, evaluated in a single causal forward pass. The 4B model averages 90.02% across seven suites vs 88.74% for Jev v1.13.0, with 44.16 ms latency for a 289-token request on an RTX 4090.

- **[Audio System One Model: Typed Probabilistic Perception of Emotion in Speech](https://arxiv.org/abs/2610.22401)**  
  Jaime Bellver-Soler, Iván Martín-Fernández, Anmol Guragain, Luis Fernando D'Haro · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22401)]  
  ASOM answers choice, score and yes/no questions about speech in one pass using frozen encoders and a 6.2M-parameter reader. On MSP-Podcast it leads the best of 6 zero-shot audio LMs by 0.072 and answers 20 questions in 13.1 ms, 17-41 times faster than the ALMs.

- **[LEV: Thinking Fast and Deep with Looped Decision Models](https://arxiv.org/abs/2610.20951)**  
  Dingjie Song, Zhiling Yan, Yuxuan Zhang, Lichao Sun · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.20951)] [[Code](https://github.com/OpenLAIR/lev)]  
  A decision model that reruns its layers in a loop, reading options after every step. A 2.6B LEV goes from 63.2% at depth one to 76.2% at depth four on JevBench; per-question depth saves 15% to 24% of computation at under one accuracy point cost.

- **[Jeva: System One Models from First Principles](https://arxiv.org/abs/2610.18773)**  
  National University of Singapore · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18773)] [[Code](https://github.com/LiQiiiii/Jeva)]  
  A decision-native architecture that is null-aware, permutation-invariant, option-scalable and cacheable: a shared encoder represents the request and each option independently while a compact stack refines only the request state. Reports no decision flips under tested permutations and scaling to thousands of candidates.

- **[A System One Approach to General Protein Evolution](https://arxiv.org/abs/2611.05396)**  
  Yibo Wen, Han Liu · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05396)]  
  Pev, a mutation policy that encodes a parent sequence once and returns calibrated probabilities for choosing an edit or stopping. In ten-well screens on held-out families it finds 3.3x as many beneficial mutations as random selection and 1.8x as many as zero-shot ESM-2; shared encoding gives over 800x throughput at 1,000 candidates.

- **[Releasing the Inner Jev: A Simple Recipe for Open Decision Models](https://arxiv.org/abs/2610.17205)**  
  Jonathan Geuter, Andrew Cheng, David Alvarez-Melis · *Preprint* · 2026-10-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.17205)]  
  Shows open instruction-tuned LMs can act as decision models without training by reading letter logits, and adds LoRA fine-tuning with a decision head. Gemma 4 31B scores 79.6 on the new OpenDecisions set zero-shot (Jev 80.1) and 84.4 after fine-tuning; models, serving code and OpenDecisions released.

- **[FunDM: Cheap & Label-Free Decision Models from Frozen Language Models](https://arxiv.org/abs/2610.17175)**  
  Ujjawal K. Panchal · *Preprint* · 2026-10-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.17175)] [[Code](https://github.com/Ujjawal-K-Panchal/FunDM)]  
  A decision head trained label-free via KL divergence to a frozen LM's answer probabilities recovers about 99% of its multiple-choice accuracy using two-thirds of its layers. The +1T variant using 24 of Qwen3-8B's 36 layers reaches 75.0% mean accuracy over eight benchmarks vs 75.7% for the full model.

- **[MetaEncoder: Exploring the Limit of Bi-Encoders for Multimodal System One Decision Making with Natural Language Interface](https://arxiv.org/abs/2610.11316)**  
  Meta AI · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.11316)] [[Code](https://github.com/facebook/meta-encoder-eval)] [[Model](https://huggingface.co/facebook/meta-encoder)]  
  Compares bi-encoders, cross-encoders and constrained decoders adapted from a pre-trained decoder. Cross-encoders are most accurate; bi-encoders keep near-constant latency as candidate pools grow. MetaEncoder, a 30B decoder fine-tuned by contrastive learning, outperforms multimodal embedding baselines on decision tasks and MMEB-v3 retrieval.

- **[SanSi: A Looped Typed Decision Model for System 1.5 Thinking](https://arxiv.org/abs/2610.07730)**  
  Shuyu Gan, Young-Jun Lee, Dongyeop Kang · *Preprint* · 2026-10-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.07730)] [[Code](https://github.com/minnesotanlp/Sansi)] [[Project](https://minnesotanlp.github.io/Sansi/)]  
  Turns a pre-trained looped LM into a typed decision model, reading option probabilities after every loop. On 10,027 test decisions from 59 sources it reaches 72.0% accuracy, 13.5 points above a non-looped model of the same shape. As an RL judge without gold answers, it raises correct answers from 37% to 52%.

- **[LLM-as-Jev: LLMs Are Already Jev-Style Decision Models -- When and How to Fine-Tune Them](https://arxiv.org/abs/2610.02076)**  
  Yinheng Li, Justin Wagle · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.02076)]  
  A training-free inference recipe and a fine-tuning objective with KL-divergence anchors, tested on Qwen3.5-4B and Qwen3-0.6B. Frozen models match or exceed existing training-free readouts, scale to arbitrary option counts, handle multimodal decisions, and can use budgeted thinking mode for harder tasks.

- **[strands-labs/strands-decider](https://github.com/strands-labs/strands-decider)**  
  strands-labs · *GitHub* · 2026-09-29 · `💻 code / results`  
  [[Code](https://github.com/strands-labs/strands-decider)] ![GitHub stars](https://img.shields.io/github/stars/strands-labs/strands-decider?style=social)  
  A small decision model for agentic workflows that picks among options or rates on a scale with a calibrated confidence per decision. Ships a CLI and server; reports answers at confidence ≥0.9 are right about 95% of the time on unseen short classification tasks.

- **[lawrence3699/jev-style](https://github.com/lawrence3699/jev-style)**  
  lawrence3699 · *GitHub* · 2026-09-25 · `💻 code / results`  
  [[Code](https://github.com/lawrence3699/jev-style)] ![GitHub stars](https://img.shields.io/github/stars/lawrence3699/jev-style?style=social)  
  A family of small decision models (0.8B and 2B, fine-tuned from Qwen3.5) plus a toolkit: text/JSON and image input with typed questions, a calibrated probability per option in one forward pass, a local systemone-compatible server, MCP tools and a Claude Code guard.

- **[sivamatic/Keel](https://github.com/sivamatic/Keel)**  
  sivamatic · *GitHub* · 2026-09-25 · `💻 code / results`  
  [[Code](https://github.com/sivamatic/Keel)] [[Model](https://huggingface.co/neerumsr/keel-pro)] ![GitHub stars](https://img.shields.io/github/stars/sivamatic/Keel?style=social)  
  Open-weight System One decision models speaking the TypeSafe wire format. Keel-Pro, a Qwen3.5-27B LoRA, scores 62.73 on the Decision Index 0.3 public suite (139,677 requests) versus 60.70 for Jev 1.14, with 245 ms median latency on one RTX 5090. Small CPU ONNX variants (Keel-3, Keel-2) are also provided.

- **[Contrastive-LM/CLM](https://github.com/Contrastive-LM/CLM)**  
  Contrastive-LM · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/Contrastive-LM/CLM)] ![GitHub stars](https://img.shields.io/github/stars/Contrastive-LM/CLM?style=social)  
  Contrastive Language Models, a System One model class trained with a contrastive objective connecting states and actions. CLM-8B is pre-trained on 60M Nemotron Q&A pairs, mid-trained on 30M hard negatives and post-trained on 1M agentic trajectories, served behind a TypeSafe-compatible API with cached embeddings.

- **[Mushroom-Systems/lichen-v1](https://github.com/Mushroom-Systems/lichen-v1)**  
  Mushroom-Systems · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/Mushroom-Systems/lichen-v1)] ![GitHub stars](https://img.shields.io/github/stars/Mushroom-Systems/lichen-v1?style=social)  
  A drop-in, API-compatible local replacement for Jev serving /v1/systemone with open-weight models; supports image state. With gemma-4-26B-A4B it answers 204 to 207 of 231 JevBench public decisions vs 200 for Jev 1.13, with 56 ms median per decision on vLLM.

- **[adventists-ai/duplexjev](https://github.com/adventists-ai/duplexjev)**  
  adventists-ai · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/adventists-ai/duplexjev)] ![GitHub stars](https://img.shields.io/github/stars/adventists-ai/duplexjev?style=social)  
  DuplexJev-32B and 4B, speech System One models that take raw audio and return typed decisions (turn end, interruption, emotion) in one forward pass via a single-token readout from a frozen speech LLM, served with vLLM. Reports 10 decisions in 92 ms and Pipecat and LiveKit plugins.

- **[laya-forge](https://github.com/devjothish/laya-forge)**  
  devjothish · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/devjothish/laya-forge)] [[Model](https://huggingface.co/Jojoarumugam/laya-agentguard)] ![GitHub stars](https://img.shields.io/github/stars/devjothish/laya-forge?style=social)  
  One-command loop to fine-tune, temperature-calibrate and threshold-fit Laya, an open-weights System One model, on your own decisions. A gate against stock Laya on a holdout fails the run if the model is not good enough. Exports a checkpoint and a guard that allows, escalates or blocks agent tool calls; laya-agentguard is published.

- **[Shanghua-Gao/RSI-Jev](https://github.com/Shanghua-Gao/RSI-Jev)**  
  Shanghua-Gao · *GitHub* · 2026-09-22 · `💻 code / results`  
  [[Code](https://github.com/Shanghua-Gao/RSI-Jev)] ![GitHub stars](https://img.shields.io/github/stars/Shanghua-Gao/RSI-Jev?style=social)  
  A recursively self-improving agent loop that builds Jev-style decision models: agents propose hypotheses, register predictions, run experiments and retire their own champions. Publishes 9 releases and 801 experiments; v7.0-VL 4B scores 60.63 on the public Decision Index 0.3, with effort levels selecting layer depth.

- **[alanhuangyoo/OpenJev](https://zenodo.org/records/22941164)**  
  alanhuangyoo · *GitHub* · 2026-09-22 · `💻 code / results`  
  [[Paper](https://zenodo.org/records/22941164)] [[Code](https://github.com/alanhuangyoo/OpenJev)] [[Model](https://huggingface.co/collections/alanhuangya/openjev-6ab4eb5d872c9ae9fd68faa6)] ![GitHub stars](https://img.shields.io/github/stars/alanhuangyoo/OpenJev?style=social)  
  Open-source local System-One decision models (1.7B, 4B, 8B) answering the /v1/systemone request shape for general decisions and browser-agent steps. Reports 79% on browser steps on unseen websites and 39–41 of 153 live tasks completed for OpenJev-4B v0.2.

- **[PsiACE/dohnuts](https://github.com/PsiACE/dohnuts)**  
  PsiACE · *GitHub* · 2026-09-21 · `💻 code / results`  
  [[Code](https://github.com/PsiACE/dohnuts)] [[Model](https://huggingface.co/PsiACE/Dohnuts-0.1.0-0.8B)] ![GitHub stars](https://img.shields.io/github/stars/PsiACE/dohnuts?style=social)  
  Small multimodal models for direct decisions: choose, judge or score over text, documents or images in one forward pass with multiple questions sharing the input. Includes training, inference, evaluation and agent integration; the 0.8B model runs on a consumer GPU.

- **[malevrigns/agent-jev](https://github.com/malevrigns/agent-jev)**  
  malevrigns · *GitHub* · 2026-09-21 · `💻 code / results`  
  [[Code](https://github.com/malevrigns/agent-jev)] [[Project](https://malevrigns.github.io/agent-jev/)] [[Model](https://huggingface.co/aimeigaoshou/agent-jev)] ![GitHub stars](https://img.shields.io/github/stars/malevrigns/agent-jev?style=social)  
  AgentJev-0.6B, a Qwen3-0.6B-based decision model that takes unstructured state (diffs, traces, logs) and structured questions and returns calibrated distributions in one forward pass with zero decoded tokens. Reports 79.25% top-1 on 2,000 typed decisions.

- **[S1LV3RJ1NX/openjev](https://github.com/S1LV3RJ1NX/openjev)**  
  S1LV3RJ1NX · *GitHub* · 2026-09-20 · `💻 code / results`  
  [[Code](https://github.com/S1LV3RJ1NX/openjev)] [[Model](https://huggingface.co/s1lv3rj1nx/openjev-general-lora)] ![GitHub stars](https://img.shields.io/github/stars/S1LV3RJ1NX/openjev?style=social)  
  Open System One models answering typed questions (choice, rubric score, yes/no probability) in one forward pass, trainable on your own data. Default is a rank-16 LoRA on Qwen3-1.7B, which won an architecture ablation against a ModernBERT encoder on all seven held-out benchmarks.

- **[webfold-ai/autofold](https://github.com/webfold-ai/autofold)**  
  webfold-ai · *GitHub* · 2026-07-23 · `💻 code / results`  
  [[Code](https://github.com/webfold-ai/autofold)] ![GitHub stars](https://img.shields.io/github/stars/webfold-ai/autofold?style=social)  
  Rust library that distills an agent or LLM's routing, classification and extraction behavior into a gradient-boosted-tree decision model. A split-conformal admission guard decides per input whether the distilled model may answer. It also has a determinism census, a ratchet and a contract gate. Preview build; the README says it does not reproduce the source paper's claims.

</details>

<a id="hybrid-fastslow-decision-making"></a>

<details>
<summary><b>Hybrid Fast/Slow Decision Making (39)</b></summary>

- **[S1bylSense: Recursive Verifier Improvement with System 1 as Compute Investor](https://arxiv.org/abs/2612.39510)**  
  Yifei Xu, Rakshanda Agarwal, Leonardo de Oliveira Nunes, Emre Kıcıman, et al. · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.39510)]  
  Frames verifier grounding as a compute-investment problem. A single-pass System 1 decision model decides where to spend System 2 sandbox exploration and verifier revision, with adversarial probing. On all six enterprise domains of AutomationBench it outperforms ground-truth-free baselines in discriminativeness and guidance quality.

- **[Interrogate, Then Read: Selective Observation Access for LLM Agents](https://arxiv.org/abs/2612.38798)**  
  Mahindra University · *Findings of AAMAS 2027* · 2026-12-23 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2612.38798)]  
  The agent asks typed questions about a tool output. An open-weight System 1 decision model returns answer probabilities and a trained controller decides whether to read the full text. Compared with full reading, fixed thresholds and summaries on task completion, input tokens and latency across web shopping, clinical records and a science simulator.

- **[jmorenobl/aipr](https://github.com/jmorenobl/aipr)**  
  jmorenobl · *GitHub* · 2026-12-22 · `💻 code / results`  
  [[Code](https://github.com/jmorenobl/aipr)] ![GitHub stars](https://img.shields.io/github/stars/jmorenobl/aipr?style=social)  
  Runner for Agent Instruction Protocol procedures: scripts handle hard rules, a decision model handles judgment calls, and an agent is called only where text is needed. On 30 expense claims against a 17-rule policy, each run 5 times with Claude Haiku, 0/45 clean claims were escalated versus 5/45 for a prose SOP.

- **[vvweeks/hr-email-agent](https://github.com/vvweeks/hr-email-agent)**  
  vvweeks · *GitHub* · 2026-12-21 · `💻 code / results`  
  [[Code](https://github.com/vvweeks/hr-email-agent)] ![GitHub stars](https://img.shields.io/github/stars/vvweeks/hr-email-agent?style=social)  
  HR email agent built as LLM, decision model, keyword baseline and four hybrids. On 100 held-out emails the decision model chose the correct action 83% of the time versus 85% for the LLM and 73% for keywords, at $0.0002 versus $0.025 per email and 0.2 s versus 7.7 s median. It passed 20/20 attack emails.

- **[Obs-ReAct: Environment Observing Agents with System-One Decision Models](https://github.com/redromnon/Obs-ReAct)**  
  redromnon · *GitHub* · 2026-12-11 · `💻 code / results`  
  [[Code](https://github.com/redromnon/Obs-ReAct)] ![GitHub stars](https://img.shields.io/github/stars/redromnon/Obs-ReAct?style=social)  
  Adds an Observation Decision Gate to the ReAct loop. A System-One decision model scores each observation for unexpectedness, usefulness and plan-revision need, combined by geometric mean. Above a threshold, the agent gets a plan-revision message. Compared with ReAct and ReflAct baselines on AppWorld with solution injection.

- **[Tool-Prune: Calibrated Schema Pruning, Sub-Millisecond Offline Quantized Retrieval, and Confidence-Gated Tool Routing for AI Agents](https://arxiv.org/abs/2612.12523)**  
  Hemanth HM · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12523)]  
  Open-source library for tool selection and schema pruning with three tiers: offline quantized retriever, on-device decision models, and a cloud System One model (Jev) with calibrated probabilities. Confidence-gated dispatch bypasses the LLM above tau = 0.85. On a 60-tool benchmark, pruning lifts Gemma 3 1B from 15.2% to 96.2%.

- **[DeciderGraph: Efficient Execution of Multi-step Agentic Tasks with Decision Models and Procedural Graphs](https://arxiv.org/abs/2612.12067)**  
  Hannah Sansford, Peter A. Devine, Nick Ryan, Ben Sirb, et al. · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12067)]  
  Framework that executes a procedural graph with a small decision model acting as a classifier over the options each node allows. On two benchmarks, generative LLM baselines incur 9-170 times the inference cost per correct answer of DeciderGraph with the 9B Elephant-1. LoRA adaptation or selective escalation to a reasoning model can raise accuracy.

- **[Where the Tokens Go: Decision Models and Harness Optimizations in a Production Coding Agent](https://arxiv.org/abs/2612.11850)**  
  Hakan Torun, Ali Yılmaz · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.11850)]  
  Cost study of the puq code terminal coding agent over 504 test-graded sessions. A small decision model picks tools, search results, effort and model. With its router choosing Sonnet, puq code finished a real-world benchmark for 65% less than Claude Code on Opus; all decisions together cost under 0.1% of a session.

- **[ADLIB: Agentic Motion Adaptation on Demand for Humanoid Loco-Manipulation with Improvised Behaviors](https://arxiv.org/abs/2612.05833)**  
  Georgia Institute of Technology · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.05833)] [[Project](https://dnjsxor999.github.io/Agentic-Motion-Adaptation/)]  
  Humanoid loco-manipulation system where a language agent picks a motion from a library and a fast non-generative vision-language decision model edits it to the scene, silently re-edits it as the scene changes, and asks for rethinking only when no fit remains. Succeeds in 80.7% of episodes on 15 simulated tasks versus at most 36.7% for two agentic policies.

- **[ReSOAR: Towards Responsive and Self-organizing Agentic Robot Systems](https://arxiv.org/abs/2612.02952)**  
  CSIRO Technology · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.02952)]  
  Agentic robot framework that keeps the LLM out of the control loop. A fast decision model drives background reflexes, and an OS-style interrupt hierarchy halts, resumes, preempts or redirects the robot. An MLLM planner builds semi-formal task graphs and is consulted only when needed. Demonstrated with the Razmo sensor head on a Unitree G1 humanoid.

- **[When Jev Helps and Hurts: Delegating High-Level Decisions in LLM Agent Workflows](https://arxiv.org/abs/2611.39088)**  
  Tongxi Wu, Kai Chen, Yukun Wang, Xinfeng Li, et al. · *Preprint* · 2026-11-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39088)]  
  Organizes ten high-level decision functions and evaluates delegating them to Jev, a System One model, across six host LLMs on OfficeQA Pro, ALFWorld and SpreadsheetBench. Delegation gains depend on host and workflow, can reverse across workflows, and adding more decisions may not improve performance or save host tokens.

- **[Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models](https://arxiv.org/abs/2611.37204)**  
  Riccardo Terrenzi · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37204)]  
  In agentic knowledge graph QA, an LLM navigator plans the search while a decision model behind the tools chooses relations and judges rows. On four Freebase benchmarks the agent performs comparably to Search-on-Graph, the strongest training-free agent, while its LLM reads 4 to 6 times fewer tokens.

- **[siddharthprakash1/surety](https://github.com/siddharthprakash1/surety)**  
  siddharthprakash1 · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/siddharthprakash1/surety)] ![GitHub stars](https://img.shields.io/github/stars/siddharthprakash1/surety?style=social)  
  Web computer-use agent harness. A local decision model (Kev-4B) picks each step's action from an enumerated list, and a conformal risk-control gate either acts or escalates to an LLM supervisor. On WebJev, test_shift ECE goes from 0.114 (first run) to 0.077 (debiased with temperature scaling).

- **[Don't Sleep, Keep Watch: Proactive Perception for Computer-Use Agents](https://arxiv.org/abs/2611.28947)**  
  Jiaqi Su, Jie-Jing Shao, Yichen Liu, Long-Kai Huang, et al. · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28947)] [[Code](https://github.com/SuJQ0722/NightWatch)] ![GitHub stars](https://img.shields.io/github/stars/SuJQ0722/NightWatch?style=social)  
  NightWatch pairs a VLM computer-use agent with NightWatch-0.8B, a System-1 model that monitors the interface stream and wakes or interrupts the agent. On OSWorld-Verified it cuts non-reasoning wall-clock time by 33% and wasted time by 53% at on-par success; DynaCU-Bench success rises from 39.5% to 44.2%.

- **[Smart Request Router: System 1 / System 2](https://github.com/Leito2/smart-request-router)**  
  Leito2 · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/Leito2/smart-request-router)] ![GitHub stars](https://img.shields.io/github/stars/Leito2/smart-request-router?style=social)  
  Fintech support router where a calibrated decision model answers confident cases and escalates the rest to a LangGraph agent. SetFit System 1 resolves 53-66% of messages at about 87-88% selective accuracy, p95 about 50 ms. Fine-tuned Laya did not beat SetFit (test coverage 54% vs 66%); a small local LLM as System 2 did not significantly beat System 1.

- **[Stop Going in Circles:Loop-Triggered Routing for System 1 Decision Agents](https://arxiv.org/abs/2611.25363)**  
  Zeming Yu, Huamin Ma, Yingyu Chen, Yuan Sun, et al. · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.25363)]  
  LoopRoute lets the decision model act by default and hands control to an LLM when recurring state-action pairs signal a stall, then returns control. It needs no training or confidence calibration. Across three benchmarks and seven LLMs, mean gains over standalone Jev are 21.0% (ALFWorld), 60.1% (MapReader) and 30.1% (TextWorld cooking).

- **[FinVeriQA: Financial Research Agents for Question Answering: Routing, Retrieval, MCP Tool Use, and Provenance-Aware Evidence Verification](https://arxiv.org/abs/2611.25071)**  
  Meenakshi Rajpurohit, Anna Phan, Ravikumar Komandur Narayanan, Gunanidhi Ramakrishnan, et al. · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.25071)] [[Code](https://github.com/SJSU-CMPE259/AI-Stock-Research-and-Earnings-Assistant)]  
  A financial QA prototype where a compact typed-decision model (Laya) routes questions and screens advice requests, Python computes numbers, and Mistral-7B writes cited answers. In live experiments Laya routed better than Mistral-7B (0.85 vs. 0.52; overall 0.86 vs. 0.68). DeepSeek-R1-8B decided better (0.79 vs. 0.68) but about 9.9 times more slowly.

- **[allenporter/home-assistant-laya](https://github.com/allenporter/home-assistant-laya)**  
  allenporter · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/allenporter/home-assistant-laya)] ![GitHub stars](https://img.shields.io/github/stars/allenporter/home-assistant-laya?style=social)  
  Home Assistant Assist conversation agent on Laya, a non-autoregressive decision model, scoring intents and exposed entities in one forward pass locally. Compound or open-ended requests escalate to a fallback LLM. Reports about 100–250 ms on GPU in the full Assist pipeline.

- **[ziptie-soft/local-decider](https://github.com/ziptie-soft/local-decider)**  
  ziptie-soft · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/ziptie-soft/local-decider)] ![GitHub stars](https://img.shields.io/github/stars/ziptie-soft/local-decider?style=social)  
  Local gateway where a small System One decision model answers routine coding-agent questions: permission prompts, command risk, model routing and turn outcomes. YAML policies turn confident answers into actions; uncertain cases fall through to the user or large model. Works with Paseo, Claude Code and Codex; policies start in shadow mode.

- **[loadout](https://github.com/erik-hedstrom/loadout)**  
  erik-hedstrom · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/erik-hedstrom/loadout)] ![GitHub stars](https://img.shields.io/github/stars/erik-hedstrom/loadout?style=social)  
  Uses Jev to pick skills, MCP servers and a model tier for each coding-agent session from a large library. Benchmarks report that 50 installed skills added 8,049 input tokens per Claude Code request, and routing costs about $0.001 per decision. Tier-choice quality is not evaluated.

- **[nace-ai/Drexcules](https://github.com/nace-ai/Drexcules)**  
  Nace.AI · *GitHub* · 2026-11-13 · `💻 code / results`  
  [[Code](https://github.com/nace-ai/Drexcules)] ![GitHub stars](https://img.shields.io/github/stars/nace-ai/Drexcules?style=social)  
  Dual-process coding agent harness. System 1, a Drex decision model, finds and opens files, chooses checks, monitors commands and decides when to stop; System 2, the user's LLM, is called for edits, custom commands or answers. README states Drex Max v2 ranks #5 of 41 models on the Artificial Analysis Decision Index.

- **[The Value of Thinking: Learning When to Reason in Hybrid Decision Models](https://arxiv.org/abs/2611.16961)**  
  Zhengxu Yu, Ke Xu, Meng Fang, Haitham Ammar, et al. · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16961)] [[Code](https://github.com/zhengxuyu/HDM-code)]  
  A hybrid decision model where one frozen backbone serves a zero-token fast mode and full autoregressive reasoning, chosen by a self-routing block estimating the value of thinking. On JevBench HDM-4B scores 0.857 vs Jev's 0.851 at median 0.179 s vs 0.652 s; on MiniWoB HDM-27B cuts token cost by 80.1%.

- **[Xunzhuo/dsh-system-one-plugin](https://github.com/Xunzhuo/dsh-system-one-plugin)**  
  Xunzhuo · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/Xunzhuo/dsh-system-one-plugin)] ![GitHub stars](https://img.shields.io/github/stars/Xunzhuo/dsh-system-one-plugin?style=social)  
  @vllm-sr/dsh plugin for DeepSeek Harness. Fast decision models triage requests, guard risky tool calls, shield and mask data and check each step, while vllm-sr/auto acts as System Two. Demo cards show triage of an unclear request and a guard score of 2.00 of 3 on a dangerous command.

- **[llm-model-router](https://github.com/dmoonat/llm-model-router)**  
  dmoonat · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/dmoonat/llm-model-router)] ![GitHub stars](https://img.shields.io/github/stars/dmoonat/llm-model-router?style=social)  
  Google ADK plugins that route each request between gemini-3.1-flash-lite and gemini-3.1-pro-preview with zero output tokens, using local Laya (about 103ms) or hosted gemini-decision-1 (about 607ms). Includes a 5-arm multi-agent evaluation suite and report.

- **[LoMASA: A Local Multi-Agent Sales Assistant with Confidence-Gated Delegation for B2B Quoting](https://arxiv.org/abs/2611.11234)**  
  Yu Liu, Xingbang Du · *Preprint* · 2026-11-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11234)]  
  A 35B MoE System-1 model makes each decision in one forward pass with confidence read from option probabilities; a 27B model writes replies when unsure. On 500 simulated episodes (1,512 decisions) 38.0% are settled automatically at median 2.67 s, with accuracy equal to a rule baseline (0.894).

- **[Tanguille/8-ball](https://github.com/Tanguille/8-ball)**  
  Tanguille · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Tanguille/8-ball)] ![GitHub stars](https://img.shields.io/github/stars/Tanguille/8-ball?style=social)  
  Rust tool serving typed yes/no, choice and score judgments over MCP, REST and CLI to gate and triage agent work, with an unsure verdict and caching. A 1,119-case public benchmark reports d3 as accurate as Qwen3.8 27B on the cases it decides, at 15 times the speed; the 27B handles unsure cases.

- **[semantic-router/dsh-system-one-plugin](https://github.com/semantic-router/dsh-system-one-plugin)**  
  semantic-router · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/semantic-router/dsh-system-one-plugin)] ![GitHub stars](https://img.shields.io/github/stars/semantic-router/dsh-system-one-plugin?style=social)  
  Plugin for DeepSeek Harness that adds a System One layer of fast decision models to the agent loop. They triage requests, guard tool calls, shield, mask and check each step, while System Two (vllm-sr/auto) does the slower reasoning. Distributed as an npm package with a live demo.

- **[aws-samples/sample-decision-models-on-amazon-eks](https://github.com/aws-samples/sample-decision-models-on-amazon-eks)**  
  AWS · *GitHub* · 2026-10-26 · `💻 code / results`  
  [[Code](https://github.com/aws-samples/sample-decision-models-on-amazon-eks)] ![GitHub stars](https://img.shields.io/github/stars/aws-samples/sample-decision-models-on-amazon-eks?style=social)  
  Sample that runs the Strands Decider 2B decision model on Amazon EKS Auto Mode, on Graviton or optional GPU nodes. A Strands triage agent escalates low-confidence answers to Amazon Bedrock. Reported on the routing-100 test set: 0.81 route accuracy, about 0.47 s per decision on CPU and about 0.16 s on an A10G GPU.

- **[CovNav: Conformal Prediction-Guided Adaptive Inference for Object Goal Navigation](https://arxiv.org/abs/2610.27677)**  
  Pengying Wu, Zhejia Wen, Kang Ding, Kangjie Zhou, et al. · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.27677)]  
  Casts spatial queries as structured binary decisions answered by a fast-mode local LLM; conformal prediction converts token probabilities into prediction sets and only ambiguous queries escalate to slow reasoning. Improves success rate by 0.8 and 1.7 points on HM3D v1 and v2 while invoking slow reasoning for 12.4% of queries.

- **[SOMA: Continuous Monitoring and Intervention for System Two Reasoning with System One Models](https://arxiv.org/abs/2610.26793)**  
  Ruizhi Qian, Lei Shi, Tianyu Hu, Bo Yan, et al. · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.26793)]  
  A training-free framework where an S1 model monitors a reasoning model and intervenes through scenario, awareness and control layers. It cuts reasoning tokens by up to 36% while improving average accuracy on overthinking, and raises abstention on unanswerable questions from 70.5% to 87.2%.

- **[Truncated Reasoning Under a Budget: Evaluating System-1 Models as Decision-Makers](https://arxiv.org/abs/2610.25768)**  
  Zhongyin Wang, Zhaoqian Xue, Junting Mu, Haozheng Liu, et al. · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25768)]  
  Evaluates Jev as a reader of truncated reasoning across seven LLM reasoners and five benchmarks. At a 1,500-token budget Jev improves accuracy by 4.1 points overall and 8.6 on truncated questions; a trained policy saves 71.3% of estimated full-run cost with a 0.58 point accuracy loss.

- **[System X: An LLM Decision Model That Replies from Its Own KV Cache](https://arxiv.org/abs/2610.25456)**  
  Syed Usama Khalid Bukhari, Syed Safwan Khalid, Muhammad Aamir · *Preprint* · 2026-10-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25456)]  
  Adds a text-reply option to the LLM-as-Jev readout; when it wins or confidence is low, the model continues from the decision's KV cache. On Qwen3-0.6B, ECE falls from 0.292 to 0.169 and cache reuse saves 15-37% latency; the v4 1.7B model raises JevBench accuracy from 55.0% to 61.0%.

- **[CT0: Cybersecurity Transformer](https://arxiv.org/abs/2610.16550)**  
  Alias Robotics · *Preprint* · 2026-10-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.16550)]  
  A ~4B-parameter model serving two modes from one set of weights: System 1 answers typed security decisions in one forward pass, System 2 is a tool-using agent, and a confidence gate spends generation where the fast path is unsure. It flags jailbreak requests at AUROC 0.966 in 8 ms and solves 21.1% of cybench-subtask vs 7.6% for its base.

- **[aiappsgbb/think-slow-act-fast](https://github.com/aiappsgbb/think-slow-act-fast)**  
  aiappsgbb · *GitHub* · 2026-10-08 · `💻 code / results`  
  [[Code](https://github.com/aiappsgbb/think-slow-act-fast)] ![GitHub stars](https://img.shields.io/github/stars/aiappsgbb/think-slow-act-fast?style=social)  
  A pattern and skill for real-time multi-agent AI: an LLM plans slowly, a fast decision model (Microsoft-Decision-1 on Foundry) makes in-the-moment choices from options code has checked, and code owns facts and rules. Includes a warehouse starter and an early-handoff voice example.

- **[System Switch: When Should a Fast Decision Model Stop and Think?](https://arxiv.org/abs/2610.09683)**  
  Gian Luca Bailo · *Preprint* · 2026-10-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.09683)] [[Code](https://github.com/dexmac221/system-switch)]  
  Studies a fast decision-model actor handing control to a reasoning VLM when a gate opens, in closed-loop Doom. Offline, deferring the least confident 30% of decisions gains over random deferral in proportion to the actor's AUROC (rank correlation 0.87); in closed loop (33 games) no variant reaches the exit.

- **[firelex/jeff-code](https://github.com/firelex/jeff-code)**  
  firelex · *GitHub* · 2026-10-01 · `💻 code / results`  
  [[Code](https://github.com/firelex/jeff-code)] ![GitHub stars](https://img.shields.io/github/stars/firelex/jeff-code?style=social)  
  A fork of Pi where Jeff, a 0.8B decision model, takes routine steps itself and decides whether Qwen 3.8-27B needs full thinking on each turn. In paired runs pass rate is 62.4% vs 62.8%, with time per task 0.68x on average.

- **[agent-ix/sapho](https://github.com/agent-ix/sapho)**  
  agent-ix · *GitHub* · 2026-09-30 · `💻 code / results`  
  [[Code](https://github.com/agent-ix/sapho)] ![GitHub stars](https://img.shields.io/github/stars/agent-ix/sapho?style=social)  
  Rust library and CLI for compound decisions with System One models such as Jev. It splits a decision into small questions, gets answer probabilities from the model, and combines them with user-written rules (and, or, min, max) in a YAML or JSON decision graph. It keeps a trace of intermediate results.

- **[Mnemon: Raw Records, Fast Judgments, Slow Thoughts](https://arxiv.org/abs/2609.36059)**  
  Guangren Wang · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.36059)] [[Code](https://github.com/Grivn/mnemon-memory-agent)]  
  A memory agent where an LLM plans searches over raw dated records and Jev judges what they return, with rules turning judgments into a small View. With gpt-4.1-mini answering, it scores 91.7% on LoCoMo and 83.8% on LongMemEval-S from under 4k context tokens per question.

- **[jev-harness](https://github.com/PromtEngineer/jev-harness)**  
  PromtEngineer · *GitHub* · 2026-09-24 · `💻 code / results`  
  [[Code](https://github.com/PromtEngineer/jev-harness)] ![GitHub stars](https://img.shields.io/github/stars/PromtEngineer/jev-harness?style=social)  
  Pi agent harness using TypeSafe Jev for four decisions: model-tier router, runbook context picker, tool-call gate (allow, checkpoint, ask, block) and report verifier. Tested on a Postgres store with a Neon branch per run. Includes the benchmark, a dashboard and results.

</details>

<a id="security--provenance"></a>

<details>
<summary><b>Security & Provenance (2)</b></summary>

- **[asguardjs/asguard](https://github.com/asguardjs/asguard)**  
  asguardjs · *GitHub* · 2026-12-25 · `💻 code / results`  
  [[Code](https://github.com/asguardjs/asguard)] ![GitHub stars](https://img.shields.io/github/stars/asguardjs/asguard?style=social)  
  TypeScript library of purpose-scoping guardrails for LLM agents. An embedding fast path scores each user turn, ambiguous turns go to a calibrated yes/no decision judge, and out-of-scope requests get a deterministic redirect. Injectable encoders, decision models and stores; fail-open, shadow mode by default.

- **[PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions](https://arxiv.org/abs/2612.34308)**  
  Xin Guo, Huajie Chen, Qianyu Chen, Shang Wang et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.34308)]  
  Proposes PACT, a watermarking framework for System One decision models such as Jev. Secret pseudo-word markers tag statements, and a secret key sets whether each marker affirms or negates. Ownership is verified from a suspicious application's actions with a randomization test. Training uses Reinforcement Learning for Calibrated Decisions.

</details>

## 🤖 Roles in Agents

*Actor, judge and teacher uses.*

<a id="actor"></a>

<details>
<summary><b>Actor (64)</b></summary>

- **[QuantumHW/DCRM](https://arxiv.org/abs/2611.00774)**  
  QuantumHW · *GitHub* · 2026-12-31 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2611.00774)] [[Code](https://github.com/QuantumHW/DCRM)] [[Model](https://huggingface.co/CullenYap/DCRM-8B)] ![GitHub stars](https://img.shields.io/github/stars/QuantumHW/DCRM?style=social)  
  Official implementation of DCRM, a calibrated decision model for scientific agents. Takes a research state, a decision question and options, scores all options in one forward pass and returns a probability per option. Includes LoRA adapters on Qwen3 bases (0.6B to 8B), calibration code and an RD-Bench evaluation script.

- **[RestoreJev: Learning Agentic Image Restoration with System One Decisions](https://arxiv.org/abs/2612.49100)**  
  Song Fei, Tian Ye, Sicheng Yang, Wenxue Li, et al. · *Preprint* · 2026-12-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49100)] [[Code](https://github.com/W2GenAI-Lab/RestoreJev)] [[Project](https://w2genai-lab.github.io/RestoreJev/)]  
  Reformulates agentic image restoration as sequential decision making. Predicts a probability distribution over 23 tools plus a stop option in one forward pass, trained on goal-conditioned targets from offline trajectories. Reports lowest LPIPS in balanced mode across three MiO100 degradation groups and about 60x speedup over 4KAgent, 15x over AgenticIR.

- **[Decision Models in Web Crawling: A Case Study on Low-Resource Languages](https://arxiv.org/abs/2612.43458)**  
  University of Passau · *Preprint* · 2026-12-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43458)]  
  Uses decision models as link scorers for focused crawling on GlotCrawl-60, new snapshots of sites in 60 languages. On 40 test languages, Jev finds 1.38 times as many target-language pages as a BFS crawler. Perplexity Decider finds 1.34 times, and a small zero-shot learning scorer finds 1.33 times. A live crawl of five languages is also run.

- **[M0-AR/ghariza](https://github.com/M0-AR/ghariza)**  
  M0-AR · *GitHub* · 2026-12-26 · `💻 code / results`  
  [[Code](https://github.com/M0-AR/ghariza)] [[Project](https://m0-ar.github.io/ghariza/)] [[Model](https://github.com/M0-AR/ghariza/releases/tag/v6)] ![GitHub stars](https://img.shields.io/github/stars/M0-AR/ghariza?style=social)  
  Open 1.7B decision model for agents that picks a tool or none, finds skills, blocks prompt injection and routes turns in about 50 ms. Compared with OAra-Instinct-1.7B on 13 public benchmark suites with the same harness: 19 clear wins, 4 clear losses; tool choice 93.2% vs 77.0%, attack blocking 98.8% vs 70.5%.

- **[alexandrelam/decision-browser](https://github.com/alexandrelam/decision-browser)**  
  alexandrelam · *GitHub* · 2026-12-21 · `💻 code / results`  
  [[Code](https://github.com/alexandrelam/decision-browser)] ![GitHub stars](https://img.shields.io/github/stars/alexandrelam/decision-browser?style=social)  
  Browser automation CLI where a decision model picks the next action from a compact page snapshot; actions are validated and sent in batches to agent-browser. README reports 3.98 s median and 10/10 verified runs on a GitHub benchmark, and four answers in 8.0 s on a multi-page task. Includes recovery and frontend benchmarks.

- **[aniruddhapdeshpande99/personal-private-home-agent](https://github.com/aniruddhapdeshpande99/personal-private-home-agent)**  
  aniruddhapdeshpande99 · *GitHub* · 2026-12-20 · `💻 code / results`  
  [[Code](https://github.com/aniruddhapdeshpande99/personal-private-home-agent)] ![GitHub stars](https://img.shields.io/github/stars/aniruddhapdeshpande99/personal-private-home-agent?style=social)  
  Home-control agent where a fine-tuned, calibrated System 1 model (laya-multilingual) routes English, Hindi and Hinglish requests to allow-listed tools without an LLM in the decision path. On a 30-request held-out exam, accuracy went from 0.667 to 0.900 and ECE from 0.282 to 0.094 after fine-tuning.

- **[southleft/component-charades](https://github.com/southleft/component-charades)**  
  southleft · *GitHub* · 2026-12-19 · `💻 code / results`  
  [[Code](https://github.com/southleft/component-charades)] ![GitHub stars](https://img.shields.io/github/stars/southleft/component-charades?style=social)  
  Taboo-style game for design systems refereed by Jev, a System One model. As the player types, the model re-ranks 135 components with probabilities in one request per pause. It buzzes in at 0.85 confidence. A second mode maps job descriptions to components. Includes a write-up of the model's limits.

- **[Terminal-Research/agent-attention](https://github.com/Terminal-Research/agent-attention)**  
  Terminal-Research · *GitHub* · 2026-12-18 · `💻 code / results`  
  [[Code](https://github.com/Terminal-Research/agent-attention)] ![GitHub stars](https://img.shields.io/github/stars/Terminal-Research/agent-attention?style=social)  
  Python library that decides whether an agent in a multi-user conversation should reply, do work, do both or stay quiet. It sends three questions (addressed, action_required, reply_warranted) plus a role prompt in one Aion Decisions request per turn. Includes model comparisons, with LangGraph and Google ADK integrations.

- **[JevSched: Empowering Pre-trained System One Models to Solve Shop Scheduling Problems](https://arxiv.org/abs/2612.30503)**  
  Fuzhou University · *Preprint* · 2026-12-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.30503)]  
  Framework for job shop, flexible job shop and distributed flexible job shop scheduling. It converts disjunctive graph states into prompts so a pre-trained System One model scores feasible operations, machines and factories. Top-K evaluation, feedback-guided iterative search and localized MCTS refine decisions. It reports the lowest average gaps to SOTA solutions among the compared methods on standard benchmarks.

- **[nubaz/skill-oracle](https://github.com/nubaz/skill-oracle)**  
  nubaz · *GitHub* · 2026-12-18 · `💻 code / results`  
  [[Code](https://github.com/nubaz/skill-oracle)] ![GitHub stars](https://img.shields.io/github/stars/nubaz/skill-oracle?style=social)  
  Skill router for coding agents: a small decision model ranks skills, then re-scores the top three against each SKILL.md. On 32 real tasks with 114 skills, the right skill ranked first for Clef in 27 of 32 (1.73 s median), Jev 26 of 32 (0.53 s) and Gemini Decision 2 24 of 28 (0.74 s).

- **[JevAgent: Bringing Decision Models into Agent Systems](https://github.com/taoszhang/JevAgent)**  
  taoszhang · *GitHub* · 2026-12-16 · `💻 code / results`  
  [[Code](https://github.com/taoszhang/JevAgent)] ![GitHub stars](https://img.shields.io/github/stars/taoszhang/JevAgent?style=social)  
  Agent policy that scores candidate actions in a single forward pass, then the harness executes the chosen action. A 27B policy selected an action in 0.69 s on an A800 at batch size one, a 4.52× speedup over the generative baseline on Crafter. Releases five checkpoints, an SFT decision dataset, and Crafter and AndroidControl evaluation.

- **[Mustafa-elsherif/kio-intent-router](https://github.com/Mustafa-elsherif/kio-intent-router)**  
  Mustafa Elsherif · *GitHub* · 2026-12-11 · `💻 code / results`  
  [[Code](https://github.com/Mustafa-elsherif/kio-intent-router)] ![GitHub stars](https://img.shields.io/github/stars/Mustafa-elsherif/kio-intent-router?style=social)  
  Browser-local intent router for Agent KIO that sends messages to support, sales or manual review. Compares majority, TF-IDF logistic, signals logistic, hybrid logistic and hybrid MLP classifiers on 20 synthetic test messages; hybrid MLP reaches 95% accuracy and 0.950 test macro F1.

- **[WellDunDun/wakesym](https://danielpetro.dev/blog/wakesym-order-invariant-wake-routing/)**  
  WellDunDun · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Post](https://danielpetro.dev/blog/wakesym-order-invariant-wake-routing/)] [[Code](https://github.com/WellDunDun/wakesym)] [[Model](https://huggingface.co/WellDunDun/wakesym-4b-v1-4bit-mlx)] ![GitHub stars](https://img.shields.io/github/stars/WellDunDun/wakesym?style=social)  
  Splits a K-agent wake-routing turn into K symmetric focal-candidate queries, each giving one decision token (wake or stay quiet). Reports 0/616 order flips, against 42/616 for an order-augmented flat router. On K=3 real emails, WakeSym-Mini catches 17/32–20/32 at zero false wakes, against 12/32 for 594B Inkling-2-Small.

- **[VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://github.com/om-ai-lab/VLX-Decide)**  
  om-ai-lab · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/om-ai-lab/VLX-Decide)] ![GitHub stars](https://img.shields.io/github/stars/om-ai-lab/VLX-Decide?style=social)  
  System One decision model for multimodal agents. Given text, JSON, images or video, an instruction and a candidate set, it returns a calibrated probability distribution over candidates in one forward pass. Covers routing, safety and progress verification, GUI clicking, object grounding and video interval selection. 2B and 27B weights released.

- **[Checkpoints and Rollbacks: Towards Operational Governance in Agentic AI Networking in 6G](https://arxiv.org/abs/2612.11301)**  
  Technische Universität Braunschweig · *NOMS 2027* · 2026-12-07 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2612.11301)]  
  Hierarchical multi-agent intent-based system with checkpoints and rollbacks, using Jev instead of an LLM to map actions to agents, on an emulated 6G testbed. Jev maps actions 7 times faster than the LLM and slightly more accurately; tests show its confidence is not calibrated.

- **[netsatsawat/decision-model-agent-speed](https://github.com/netsatsawat/decision-model-agent-speed)**  
  netsatsawat · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Code](https://github.com/netsatsawat/decision-model-agent-speed)] ![GitHub stars](https://img.shields.io/github/stars/netsatsawat/decision-model-agent-speed?style=social)  
  Tests whether OpenAI's Decisions API or a local Strands Decider, used to choose a coding agent's next step, speeds up the agent. Ran 240 runs over 6 arms and 2 tasks. Every run passed. A plain if-statement rule beat both. In representative checkout runs, the rule finished in 8.1 s and the local decider queried before every step in 15.5 s.

- **[netsatsawat/decision-model-routing](https://medium.com/p/4f350496b56e)**  
  netsatsawat · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Post](https://medium.com/p/4f350496b56e)] [[Code](https://github.com/netsatsawat/decision-model-routing)] ![GitHub stars](https://img.shields.io/github/stars/netsatsawat/decision-model-routing?style=social)  
  Routes 1,000 CLINC150-derived requests to 10 agents (plus a none option) with OpenAI's Decisions API, LLM triage agents and an embedding lookup. On requests that fit an agent, the gpt-6.2-sol triage agent found the right one 99% of the time against 96%. On requests that fit no agent, the decision model said none 83% of the time and the Sol triage agent 70%.

- **[erenciracioglu-dotcom/ajan-dunyasi](https://github.com/erenciracioglu-dotcom/ajan-dunyasi)**  
  erenciracioglu-dotcom · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/erenciracioglu-dotcom/ajan-dunyasi)] ![GitHub stars](https://img.shields.io/github/stars/erenciracioglu-dotcom/ajan-dunyasi?style=social)  
  Grid-world where agents are played by the d1-2B decision model, which answers a typed multiple-choice question in one forward pass via llama.cpp /v1/systemone. Compares random, greedy, oracle, d1-2B (with notes and inheritance) and a 27B model over 1500-turn runs, 10 seeds for rule arms and 4 for LLM arms; d1-2B without memory averages population 21.0 ± 3.0.

- **[banking-intent-router](https://github.com/gabrielrojasnyc/banking-intent-router)**  
  gabrielrojasnyc · *GitHub* · 2026-11-28 · `💻 code / results`  
  [[Code](https://github.com/gabrielrojasnyc/banking-intent-router)] ![GitHub stars](https://img.shields.io/github/stars/gabrielrojasnyc/banking-intent-router?style=social)  
  Demo that routes a typed query to one of 210 agents with a single decision model call (Jev, TypeSafe AI, via Vercel AI Gateway). On 300 queries, 1,500 live calls: 97.3% routing accuracy, p50 latency 204 ms. On 50 queries, Jev scored 96% top-pick accuracy against 94% for Claude Haiku 5.5 with tools. p50 latency was 210 ms against 701 ms.

- **[Small Vision-Language Models Are Fast Self-Checking Pointing Decision Models](https://arxiv.org/abs/2611.38866)**  
  Geewook Kim · *Preprint* · 2026-11-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.38866)] [[Code](https://github.com/naver-ai/ReadPoint)] [[Project](https://naver-ai.github.io/ReadPoint/)]  
  Reads a VLM's next-digit probabilities for coordinates as a pointing decision model in one pass, with a yes/no self-check. Across twelve VLMs up to 4B parameters, it is 1.9 to 4.4 pp more accurate than the same VLM fine-tuned to write its point. Tested in a drone simulator on a Raspberry Pi 5 and on web tasks.

- **[beauwilliams/subq-agent-kit](https://github.com/beauwilliams/subq-agent-kit)**  
  beauwilliams · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/beauwilliams/subq-agent-kit)] ![GitHub stars](https://img.shields.io/github/stars/beauwilliams/subq-agent-kit?style=social)  
  Tooling that lets coding-agent harnesses (Claude Code, Codex) ask a decision model about the session. Includes a stop check on whether a turn is really done, run in shadow mode by default. Output trimming and a shell-command risk gate were replayed over recorded sessions and parked; trimming did no better than keeping first and last lines.

- **[LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model](https://arxiv.org/abs/2611.37375)**  
  LightDecision-1 Team, Junhao Shen, Mingqi Gao, Zishan Xu, et al. · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.37375)] [[Code](https://github.com/LightDecision/lightdecision-1)] [[Project](https://lightdecision.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/LightDecision/lightdecision-1?style=social)  
  4B and 27B multimodal System-1 decision models output a probability distribution over a variable set of natural-language options in one forward pass, using per-option branches, a permutation-equivariant attention head, SFT and RL. The 27B model reaches 41.33% progress on GameWorld and 48.67% success on EmbodiedBench-Habitat.

- **[aosus/mirsad](https://github.com/aosus/mirsad)**  
  aosus · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Code](https://github.com/aosus/mirsad)] ![GitHub stars](https://img.shields.io/github/stars/aosus/mirsad?style=social)  
  Rust spam-moderation bot for Matrix rooms. Asks a decision model through the OpenRouter Decisions API whether each message from an untrusted sender is spam. Code thresholds the returned probabilities (spam at or above 0.9 enforces). Spam policy is defined in a JSON questions file. Newcomers can be banned; established members are protected.

- **[The Control-Flow Tax: Specialized Decision Routing for LLM Agent Workflows](https://arxiv.org/abs/2611.32365)**  
  Zhikai Cheng, Shuanghu Wang, Li Jiang · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32365)]  
  Evaluates a heterogeneous agent architecture in which Jev, a specialized System 1 decision model, controls finite actions while Sol generates documents. Across four software tasks (480 valid runs), full routing cut mean cost by 49.6% and elapsed time by 33.2% on the initial task, where control-flow routing was 42.5% of baseline reference cost.

- **[gogoymh/git-ontology-agent](https://github.com/gogoymh/git-ontology-agent)**  
  gogoymh · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/gogoymh/git-ontology-agent)] ![GitHub stars](https://img.shields.io/github/stars/gogoymh/git-ontology-agent?style=social)  
  Agent where each user request is a git branch and an ontology decides what to redo and how to merge. A decision model judges how a new request relates to the one in progress: supplement, correction, independent, cancel or progress. Supports Typesafe Jev, OpenAI, Gemini and Cloudflare decision models.

- **[JevNavAgent: A Single-Forward Visual Navigation Agent with Trajectory-Level RL for Gigapixel Pathology](https://arxiv.org/abs/2611.28766)**  
  Yonghuang Wu, Zhenyang Liang, Pengfei Wang, Yize Ma, et al. · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28766)]  
  2B-parameter agent predicting distributions over decision spaces in one forward pass (0 generated tokens), with factorized stopping, candidate and answer heads, offline counterfactual alignment and online Traj-GRPO. On Clean Visual WSI-VQA it reaches 51.57% multi-scale overall accuracy at 5.63s vs. 66.64-70.04s for frontier APIs; CAMELYON16 localization 22.45%.

- **[karpo-browser](https://github.com/machinepulse-ai/karpo-browser)**  
  machinepulse-ai · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/machinepulse-ai/karpo-browser)] ![GitHub stars](https://img.shields.io/github/stars/machinepulse-ai/karpo-browser?style=social)  
  Browser for AI agents that splits work in two: a decision model (System 1) picks one choice per step among the page's numbered options over the System One protocol, while the agent's LLM (System 2) plans, reads and answers. Ships as a TypeScript library, CLI, MCP server and Claude Code plugin.

- **[Efficient Natural Language to Temporal Logic Translation for Real-Time Physical AI](https://arxiv.org/abs/2611.27489)**  
  Oliver Schön, Adrien Banse, John Lygeros, Lars Lindemann · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27489)]  
  Breaks natural-language-to-LTL translation into questions with pre-defined answers and answers them with a System-One classifier instead of generating text. On three benchmarks it matches or exceeds the accuracy of the best local LLMs at up to one order of magnitude lower runtime and energy. It generalizes to unseen atomic propositions and temporal patterns.

- **[System-One RSI: Building Muscle Memory for Interactive Agents through Guided Practice](https://arxiv.org/abs/2611.26007)**  
  Alibaba Token Foundry · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.26007)]  
  A decision model maps visual observations to structured judgments and a decision tree converts them to timed actions online. Offline, reasoning agents revise prompts and tree and train the model. With a 27B decision model, mean Snake score rises from 1.30 to 7.35. Also tested in Zenless Zone Zero and Black Myth: Wukong.

- **[Auditable Clinical Support with Decision Agents](https://arxiv.org/abs/2611.23700)**  
  University of Pennsylvania; RWTH Aachen University · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.23700)]  
  Decision2Care is a text-free clinical agent. A decision model assigns a probability to each permitted EHR action, and fixed rules execute the most probable one. On 546 emergency admissions across 12 diseases it reached 86.5% diagnostic accuracy versus 86.1% for MIRA-v2, with a median of 2.2 s per work-up versus 92-100 s.

- **[System 1 agents: a method for local, reliable and fast agentic AI](https://arxiv.org/abs/2611.21053)**  
  Eleftherios Tzanis, Michail E. Klontzas · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21053)] [[Code](https://github.com/eltzanis/SystemOneAgents)] ![GitHub stars](https://img.shields.io/github/stars/eltzanis/SystemOneAgents?style=social)  
  A deterministic compiler turns each tool's schema and request into multiple-choice questions answered by a one-pass decision model, so agents call tools without generating text. On 1,952 requests to 157 biomedical tools, the best System 1 agent chose the right tool or declined correctly for 97.0%, against 95.2% for the best local LLM agent.

- **[When Should Decision Models Compare Candidates?](https://arxiv.org/abs/2611.20335)**  
  Fangzhi Li, Quan Shi, Wenting Yang, Yueqiao Chen, et al. · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20335)]  
  Compares Pointwise scoring, Setwise scoring and Candidate Attention for decision models selecting agent actions such as tools and web elements. Across five agent-decision benchmarks, Pointwise stays competitive, Setwise is better on some tool-selection and binary tasks, and Candidate Attention does not consistently beat Pointwise. Two synthetic tasks test candidate dependencies.

- **[TianTian2005cn/structured-decision-workflows](https://github.com/TianTian2005cn/structured-decision-workflows)**  
  TianTian2005cn · *GitHub* · 2026-11-13 · `💻 code / results`  
  [[Code](https://github.com/TianTian2005cn/structured-decision-workflows)] ![GitHub stars](https://img.shields.io/github/stars/TianTian2005cn/structured-decision-workflows?style=social)  
  Replication code, frozen protocols and per-item results for a paper evaluating structured decision models in multi-tool agent workflows. Includes a decision pipeline with constraint-aware decoding, pre-registered one-shot tests on two workflow domains, frontier-planner and open-weights baselines, and request caches for offline reproduction.

- **[DialogWright/dialogwright](https://github.com/DialogWright/dialogwright)**  
  DialogWright · *GitHub* · 2026-11-13 · `💻 code / results`  
  [[Code](https://github.com/DialogWright/dialogwright)] ![GitHub stars](https://img.shields.io/github/stars/DialogWright/dialogwright?style=social)  
  TypeScript framework for voice and chat agents. A fast decision model answers typed questions about what the caller said, every spoken line is pre-approved, code decides next steps, and each action passes a policy gate with a hash-chained audit log. Ships a clinic example with regression and adversarial suites.

- **[Track or Follow? A Jev-Compatible Multi-Agent Trading System When Web News Lags the Market](https://arxiv.org/abs/2611.10414)**  
  Yebo Feng, Guangyan Gan, Liangrui Pan, Ruichao Liang, et al. · *Preprint* · 2026-11-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.10414)]  
  Builds a multi-agent trading system whose agents answer typed questions through a Jev interface, with code bounding text influence. Item judgments track announcement-window abnormal returns (weekly Spearman 0.119), but 72% of earnings items appear after the filing and the association falls to 0.023 from first trade after publication.

- **[AffordJEV: Affordance Grounding by Confirming Candidate Regions](https://arxiv.org/abs/2611.07896)**  
  Peking University · *Preprint* · 2026-11-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.07896)]  
  Frozen segmenters propose candidate regions and a System One model decides which perform the requested operation from a single forward pass, level by level from object to sub-part. Trained only on InstructPart, it outperforms chain-of-thought methods in domain and in zero-shot transfer to UMD and IIT-AFF.

- **[Jev with Foresight: Safe Language-Guided Autonomous Driving via a Language World Model](https://arxiv.org/abs/2611.05448)**  
  Purdue University · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05448)]  
  Jev-AD pairs Jev with a language world model that predicts nearby vehicle motion for each candidate action. In simulated highway merging (500 episodes), foresight lowers the collision rate from 26.0% to 2.4% at 0.25 s per decision; on 500 replayed NGSIM episodes from 48.2% to 2.8%.

- **[Operon-S1: a fast decision controller for long-horizon biomedical agents](https://arxiv.org/abs/2610.41350)**  
  Genoria AI · *Preprint* · 2026-10-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.41350)]  
  A decision harness poses an agent's recurring judgements as closed questions at 13 decision points. Across seven life-science benchmarks a local decision model took over these judgements in 0.6 s median on CPU, with no measurable change in agent score on five of six benchmarks.

- **[Radiology Guideline-derived Decision Graph for Efficient Clinical Decision Support](https://arxiv.org/abs/2610.40327)**  
  Xuewen Zhou, Zhen Chen · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40327)]  
  GDGraph compiles guidelines into an executable decision graph; at inference a System One model answers localized clinical questions while deterministic traversal resolves Boolean logic. Across 347 cases it improves System One accuracy from 57.3% to 90.8%, versus 80.1% for retrieval-augmented GPT-4o.

- **[Valen-Team/skills](https://github.com/Valen-Team/skills)**  
  Valen-Team · *GitHub* · 2026-10-29 · `💻 code / results`  
  [[Code](https://github.com/Valen-Team/skills)] ![GitHub stars](https://img.shields.io/github/stars/Valen-Team/skills?style=social)  
  Claude Code and Codex skill for building with Valen, a multimodal System One decision model. Coding agents built integrations from a one-page brief; first versions with the skill average 93.0 on Valen-Decision-1.5 4B and 2B against 94-96 on GPT, Gemini and Claude Sonnet. Without the skill, one of 6 versions scored 0 on Valen.

- **[Is Jev a General-Purpose Decision Model for Agent Workflows?](https://github.com/Wuzheng02/Jev-Agent-Workflows)**  
  Zheng Wu, Yijie Lu, Zehao Deng, Chenhao Xue, et al. · *GitHub* · 2026-10-28 · `💻 code / results`  
  [[Code](https://github.com/Wuzheng02/Jev-Agent-Workflows)] ![GitHub stars](https://img.shields.io/github/stars/Wuzheng02/Jev-Agent-Workflows?style=social)  
  Evaluates Jev as a System 1 decision node across six agent-workflow decisions: GUI actions, skill selection, search-or-answer, dialogue, molecular property screening and the first embodied action. Evidence is prepared by reasoning and tools, then Jev answers a typed question. Jev picks the right skill from 88 candidates with 85.17% accuracy in 0.91 s, and reaches 55.4% on robot first actions.

- **[EditJev: System One Routing for Image Editing Models](https://arxiv.org/abs/2610.32635)**  
  Peking University · *Preprint* · 2026-10-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.32635)]  
  A routing model with a lightweight preference head that predicts preference scores over candidate image editors in a single forward pass. On ImgEdit and GEdit-En it improves aggregate quality over the strongest fixed editor (4.540 to 4.592 and 8.194 to 8.255) while reducing estimated latency by 60.8% and 31.7%.

- **[Decision4Rec: A Jev-Inspired Framework of Decision Models on Knowledge and Active Graphs for Multi-Agent Recommender Systems](https://arxiv.org/abs/2610.26035)**  
  Marco Polignano, Het Darshan Mehta, Pasquale Lops, Ernesto William De Luca, et al. · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.26035)] [[Code](https://github.com/marcopoli/decision4rec)]  
  An open framework where a knowledge graph writes logs as short statements, an agent pool proposes candidates, and a decision model reads them via typed questions. With a trained 4B decision model it is 25 to 36% above the best trained baseline in NDCG@10 on three sparse Amazon catalogues.

- **[Good Judgment, Bad Advice: Decision-Model Controllers Raise Agent Cost Without Improving Success](https://arxiv.org/abs/2610.24649)**  
  Naman Vats · *Preprint* · 2026-10-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.24649)] [[Code](https://github.com/namanvats/decision-model-controllers)]  
  Pre-specified Terminal-Bench 2.1 study consulting Jev 1.13 at deterministic decision points. On 21 held-out tasks (315 trials) Jev raised cost per attempt by 19% (ratio 1.19, CI 1.02-1.36) at an identical pass rate (73.0%); it ranked finish requests better offline (AUROC 0.78) but was poorly calibrated.

- **[Jarvis: Coordination Deserves a Brain of Its Own in Agentic Interactive Models](https://arxiv.org/abs/2610.23804)**  
  Yuxiang Wang, Shengbo Cai, Zhixian Zhao, Yingda Shen, et al. · *Preprint* · 2026-10-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.23804)]  
  A coordination harness where the typed decision model JEV reads each turn against live tasks and picks operations, with code checking every choice against current state. Replacing Qwen Audio Agent raises tau-Voice task success from 29 to 192 of 278 tasks; Jarvis-Audio reaches 69% Pass1 on Full-Duplex-Bench v3.

- **[JevAgentHarness: Benchmarking, Deploying and Training Decision Models That Share Control with LLMs](https://arxiv.org/abs/2610.21412)**  
  Kunlun Zhu, Tao Feng, Xu Han, Heng Wang, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.21412)] [[Code](https://github.com/JevAgentHarness/JevAgentHarness)]  
  Builds AgentDecisionBench and a harness that fits a confidence threshold per choice on agent trajectories. The decision model most accurate on isolated questions solved only 69.5% of agent tasks; AgentDecision-4B solved 91.5% vs 82.0% with Jev on unlike tasks and made agents 81.1-89.0% cheaper on matching tasks.

- **[Jev-LiteMAS: Separating Decisions from Generation in Multi-Agent Workflows](https://arxiv.org/abs/2610.21411)**  
  Kaixiang Wang, Zhaijiacheng Zhou, Jiong Lou, Jie Li · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.21411)]  
  Profiling three MAS frameworks finds routing and review account for 31.7-43.5% of generative-LLM tokens. Jev-LiteMAS uses Jev to select experts and screen artifacts, with LLM re-review only for flagged ones. Across four benchmarks and two backbones it cuts generative tokens 12.7-54.6% with accuracy within 1.34 points.

- **[Reading Right, Acting Wrong: Diagnosing Decision Failures of System One Models in Agent Loops](https://arxiv.org/abs/2610.18579)**  
  Yubo Li, Ramayya Krishnan, Rema Padman · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18579)]  
  Pairs next-action questions with factual probes on a frozen benchmark of agent states. Across seventeen fast systems and a reasoning model, most wrong actions follow correct reading, and the more accurate a system, the more of its errors take this form.

- **[When Faster Decisions Do Not Make Better Agents: An Empirical Study of Jev in Agent Workflows](https://arxiv.org/abs/2610.13092)**  
  Nanjing University · *Preprint* · 2026-10-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.13092)]  
  Evaluates Jev integration across five agents on ALFWorld and AndroidWorld over 4,500 task executions. Jev substantially reduces decision cost and latency, task success stays close to baseline on ALFWorld and declines more in two mobile agents; cost per successful outcome rises in one agent.

- **[Pev: a calibrated fast-decision model for personal agents](https://github.com/EnvLoop/Pev)**  
  EnvLoop · *GitHub* · 2026-10-02 · `💻 code / results`  
  [[Code](https://github.com/EnvLoop/Pev)] [[Project](https://envloop.ai/research/pev)] [[Model](https://huggingface.co/EnvLoop/Pev-27B-LoRA)] ![GitHub stars](https://img.shields.io/github/stars/EnvLoop/Pev?style=social)  
  LoRA adapter on Qwen3.8-27B that answers personal-agent decisions as typed questions in one forward pass with calibrated probabilities. It was evaluated on the pre-registered Pev-Bench. On a public test set of 720 new users it reaches 0.915 family-macro accuracy, against 0.873 for gpt-6-astra and 0.762 for the base model. Automation coverage is 0.94 at a 5% error budget.

- **[strands-agents/strands-decider](https://github.com/strands-agents/strands-decider)**  
  strands-agents · *GitHub* · 2026-09-29 · `💻 code / results`  
  [[Code](https://github.com/strands-agents/strands-decider)] ![GitHub stars](https://img.shields.io/github/stars/strands-agents/strands-decider?style=social)  
  Decision model (System One model) for agentic workflows. It picks between options or rates on a scale, and gives a calibrated confidence with each decision. The README reports that on short classification tasks it has not seen, answers at confidence 0.9 or above are right about 95% of the time. It ships as a CLI and server.

- **[JevVibe: Efficient Classification-Guided Secure Code Generation](https://arxiv.org/abs/2609.34963)**  
  Technical University of Darmstadt · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.34963)]  
  Compares Jev with six open-weight models and GPT-5.6-Sol on 50-way CWE classification over 1,916 CyberSecEval examples; Jev has 6.27x lower median API latency and 55.9x lower estimated cost than GPT-5.6-Sol. A Jev-guided repair agent raises the security pass rate from 63.5% to 70.7%.

- **[jev-search](https://github.com/AnthonyDavidAdams/jev-search)**  
  AnthonyDavidAdams · *GitHub* · 2026-09-25 · `💻 code / results`  
  [[Code](https://github.com/AnthonyDavidAdams/jev-search)] ![GitHub stars](https://img.shields.io/github/stars/AnthonyDavidAdams/jev-search?style=social)  
  Python library and CLI for agentic search where pages are fetched and parsed deterministically and a calibrated decision model (Jev, or Laya locally) scores only candidate links as options, with 'none of these' allowed. Two pilots: 847 pages walked for $0.38; 311 policy classifications at 99.4% agreement with human review for $0.0066.

- **[Jev-Mobile: Jev as an Executor for Mobile GUI Agents](https://arxiv.org/abs/2609.30186)**  
  Linghua Zhang · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.30186)]  
  Low-frequency VLM planning with Jev repeatedly selecting actions from the accessibility tree. On AndroidWorld it achieves 79% task success vs 78% for SeeAct-V and 84% for a step-wise VLM baseline, with 32.7% lower mean execution time and 73.4% lower API cost than step-wise VLM.

- **[bodepudimuneendra-netizen/ConsciousDB](https://github.com/bodepudimuneendra-netizen/ConsciousDB)**  
  bodepudimuneendra-netizen · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/bodepudimuneendra-netizen/ConsciousDB)] ![GitHub stars](https://img.shields.io/github/stars/bodepudimuneendra-netizen/ConsciousDB?style=social)  
  A graph-database-agnostic Agentic GraphRAG framework where swappable System One models (local Laya or cloud Jev) make ingestion, routing, traversal and post-retrieval decisions using Score, Noul and Choice primitives, across Neo4j, Memgraph, Apache AGE and Kùzu.

- **[ThinkFlowLab/system1-agents](https://github.com/ThinkFlowLab/system1-agents)**  
  ThinkFlowLab · *GitHub* · 2026-09-22 · `💻 code / results`  
  [[Code](https://github.com/ThinkFlowLab/system1-agents)] ![GitHub stars](https://img.shields.io/github/stars/ThinkFlowLab/system1-agents?style=social)  
  Runs prebuilt agents for browser use, computer use, robotics and games on System 1 decision models (Jev, Laya, Cua-S1 Nano). Reports up to 6x faster and 25x cheaper than a chat model at the same score, with side-by-side replays.

- **[the-sof/home-assistant-typesafe-conversation-agent](https://github.com/the-sof/home-assistant-typesafe-conversation-agent)**  
  the-sof · *GitHub* · 2026-09-22 · `💻 code / results`  
  [[Code](https://github.com/the-sof/home-assistant-typesafe-conversation-agent)] ![GitHub stars](https://img.shields.io/github/stars/the-sof/home-assistant-typesafe-conversation-agent?style=social)  
  Home Assistant voice conversation agent that resolves device commands and home questions from typed answers of a System One decision model (TypeSafe hosted, or local via Ollama) instead of an LLM. The README reports about 250 ms per command versus 2–8 s for an LLM turn, and the agent asks when uncertain.

- **[ChenneyZhuang/laya-browser-agent](https://github.com/ChenneyZhuang/laya-browser-agent)**  
  ChenneyZhuang · *GitHub* · 2026-09-21 · `💻 code / results`  
  [[Code](https://github.com/ChenneyZhuang/laya-browser-agent)] [[Model](https://huggingface.co/ichenney/laya-browser-v32b)] ![GitHub stars](https://img.shields.io/github/stars/ChenneyZhuang/laya-browser-agent?style=social)  
  Runs Laya-family decision models locally as constrained decision support for browser agents via MLX or PyTorch, or any Jev-shaped HTTP endpoint. Gives the model a numbered table of controls and constrains the operation and element it may propose.

- **[abhishekswe/agent-fastpath](https://github.com/abhishekswe/agent-fastpath)**  
  abhishekswe · *GitHub* · 2026-09-21 · `💻 code / results`  
  [[Code](https://github.com/abhishekswe/agent-fastpath)] ![GitHub stars](https://img.shields.io/github/stars/abhishekswe/agent-fastpath?style=social)  
  MCP server that gives coding agents a decision layer built on TypeSafe Jev, a System One model. Deterministic rules run first, then Jev returns typed decisions with calibrated probabilities (accept, review or escalate). Presets cover ship gates, risk checks and file triage. In its benchmark the agent read 408 tokens instead of 35,256.

- **[HarnessRouter/SystemOneHarness](https://github.com/HarnessRouter/SystemOneHarness)**  
  HarnessRouter · *GitHub* · 2026-09-19 · `💻 code / results`  
  [[Code](https://github.com/HarnessRouter/SystemOneHarness)] ![GitHub stars](https://img.shields.io/github/stars/HarnessRouter/SystemOneHarness?style=social)  
  A harness that observes an environment, compiles its finite action space into typed questions, gates each decision by confidence, executes the chosen action and records the trace, with one model call per step. First supported model is Jev.

- **[BrendanH18/OpenStreetDrive](https://github.com/BrendanH18/OpenStreetDrive)**  
  BrendanH18 · *GitHub* · 2026-09-18 · `💻 code / results`  
  [[Code](https://github.com/BrendanH18/OpenStreetDrive)] ![GitHub stars](https://img.shields.io/github/stars/BrendanH18/OpenStreetDrive?style=social)  
  Open-source 3D browser driving simulator and benchmark built on OpenStreetMap, covering twelve neighbourhoods in eleven Canadian cities. A rules baseline, decision models such as Jev, chat LLMs and custom agents choose among screened candidate manoeuvres with the same observations, controller and emergency brake. Includes sixty challenges, guarded and open tracks, a leaderboard and replays.

- **[droidrun/mobilerun-agents](https://github.com/droidrun/mobilerun-agents)**  
  droidrun · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/droidrun/mobilerun-agents)] ![GitHub stars](https://img.shields.io/github/stars/droidrun/mobilerun-agents?style=social)  
  Local agent runtime for Mobilerun that turns plain-language goals into actions on Android and iOS phones. It supports a fast decision model, a planner/executor, or macro replay with agent handoff. It can be used to run and compare agents on benchmarks. The README names Jev (TypeSafe) as a supported model.

- **[jexp/neo4jev](https://github.com/jexp/neo4jev)**  
  jexp · *GitHub* · 2026-09-16 · `💻 code / results`  
  [[Code](https://github.com/jexp/neo4jev)] ![GitHub stars](https://img.shields.io/github/stars/jexp/neo4jev?style=social)  
  A demo navigating a Neo4j graph one hop at a time with TypeSafe's system_one API: outgoing relationships are Choice options, a Noul goal-reached question rides in the same call, and beam search over probabilities finds paths, shown in an interactive visualization.

- **[Reisenbug/TerraBlind](https://github.com/Reisenbug/TerraBlind)**  
  Reisenbug · *GitHub* · 2026-04-08 · `💻 code / results`  
  [[Code](https://github.com/Reisenbug/TerraBlind)] ![GitHub stars](https://img.shields.io/github/stars/Reisenbug/TerraBlind?style=social)  
  A real-time Terraria agent framework where an LLM plans and writes executable behavior scripts, Jev makes fast typed decisions such as boss-fight movement and weapon choice, and a game runtime handles perception, pathfinding and frame-level control.

</details>

<a id="judge--verifier"></a>

<details>
<summary><b>Judge / Verifier (63)</b></summary>

- **[SingGuard-RSI: A Unified Policy-Adaptive Decision Guardrail with Co-Evolving Harness](https://arxiv.org/abs/2612.49854)**  
  Sibo Yi, Yuxiao Xiang, Huili Wang, Jianan Ma, et al. · *Preprint* · 2026-12-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.49854)]  
  A 4B policy-adaptive decision model plus a co-evolving harness that selects safety policies and checks agent trajectories against each in parallel. Reports 79.58% macro Unsafe F1 across seven agent safety benchmarks, 86.60% across five content safety benchmarks, 181.96 ms P50 latency per policy, and 97.18% on DPA-Bench.

- **[Human-Readable Values Improve Hallucination Detection by Decision Models: A Pre-Specified Study of Tool-Result Formats for Reply Validation](https://arxiv.org/abs/2612.46346)**  
  Kofoworola David-Okesola · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46346)] [[Code](https://github.com/kofoworola/jev-format-study)] ![GitHub stars](https://img.shields.io/github/stars/kofoworola/jev-format-study?style=social)  
  Factorial study of six binary tool-result format properties (64 formats) for decision-model detection of hallucinated agent replies, on 1,300 held-out cases from 25 actions across 10 applications. Human-readable dates, times and amounts raise accuracy from 84.0% to 97.4%; the best format reaches 97.5% against 98.5% for an LLM judge at about one ninetieth of the cost.

- **[Advanced-Digital-Marketing-LTDA/RewardGuard](https://github.com/Advanced-Digital-Marketing-LTDA/RewardGuard)**  
  Advanced-Digital-Marketing-LTDA · *GitHub* · 2026-12-24 · `💻 code / results`  
  [[Code](https://github.com/Advanced-Digital-Marketing-LTDA/RewardGuard)] ![GitHub stars](https://img.shields.io/github/stars/Advanced-Digital-Marketing-LTDA/RewardGuard?style=social)  
  Pre-commit and pre-merge check for reward hacking by AI coding agents in Jest, Vitest and Playwright projects. Static checks plus Jev as a yes/no judge over diff chunks; findings at probability 0.60 or higher are reported. Live-provider precision is stated as unverified.

- **[Judge Before You Reuse: Experience Management with Decision Models for LLM Agents](https://arxiv.org/abs/2612.38590)**  
  Amazon; University of Illinois Urbana-Champaign; The Chinese University of Hong Kong · *Preprint* · 2026-12-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.38590)]  
  Experience Management Agent: a generative LLM writes cited advice for a task while a decision model answers predefined relevance and support questions with answer probabilities. Evaluated on SkillFlow and AppWorld. It helped most when prior attempts were closely related, and its advice kept improving as history grew where similarity retrieval did not.

- **[Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic](https://arxiv.org/abs/2612.23324)**  
  Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats, Onkar Thorat, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23324)]  
  Introduces A2X-MultiLabel, a multi-label benchmark for agent-to-agent conversations, and A2X-Semantic-Guard, guard models that evaluate each message in session context with independently editable policies. The best guards reach more than twice the micro F1 of a hosted general-purpose decision model, with over twentyfold fewer false alarms.

- **[Decision Models as Safety Judges for LLM Agents: An Empirical Study](https://arxiv.org/abs/2612.19660)**  
  School of Computer Science and Engineering, Nanjing University of Science and Technology · *Preprint* · 2026-12-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.19660)]  
  Evaluates 12 models (six decision models, three specialized guardrails, three general-purpose LLM judges) across five agent workflow checkpoints. Jev-1.14.0 and D3-Mini reach 84.22% and 84.96% average F1, over 16 points above specialized guardrails. Also covers latency, cost, adversarial robustness and configuration sensitivity.

- **[machinepulse-ai/mp-lint](https://github.com/machinepulse-ai/mp-lint)**  
  machinepulse-ai · *GitHub* · 2026-12-11 · `💻 code / results`  
  [[Code](https://github.com/machinepulse-ai/mp-lint)] ![GitHub stars](https://img.shields.io/github/stars/machinepulse-ai/mp-lint?style=social)  
  Go code-quality gate for coding agents. Deterministic AST checks on newly added lines flag AI code slop, swallowed errors and layer leaks. An optional single-forward-pass System 1 decision model (e.g. karpo-decision, or OpenAI-compatible/Ollama endpoints) returns P(violation) per finding to filter ambiguous false positives before the System 2 agent fixes them.

- **[system1-bench](https://github.com/vickyonit/system1-bench)**  
  vickyonit · *GitHub* · 2026-12-07 · `💻 code / results`  
  [[Code](https://github.com/vickyonit/system1-bench)] ![GitHub stars](https://img.shields.io/github/stars/vickyonit/system1-bench?style=social)  
  Tests a decision model guarding a reasoning agent's state-changing tool calls on 830 SOPBench customer-service tasks. Violations fell from 7.4% to 1.1% (generative guard: 5.7%), missed actions rose from 25.0% to 44.1%, and executed-only pass rate moved from 77.1% to 77.7%.

- **[System One Decision Models Match or Outperform Large Language Model Judges in Physician-Validated Rubric Grading at a Fraction of the Cost](https://arxiv.org/abs/2612.09244)**  
  Ashoka University · *Preprint* · 2026-12-05 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.09244)]  
  Compares seven decision models and two LLM judges with physician-led grading on 8,496 rubric evaluations of simulated doctor-patient conversations. Jev 1.14 agreed on 98.0% versus 94.0% for Gemini 3.8 Flash; grading all conversations cost USD 0.21 versus USD 15.00.

- **[LHCWN/arkui-sem](https://github.com/LHCWN/arkui-sem)**  
  LHCWN · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Code](https://github.com/LHCWN/arkui-sem)] ![GitHub stars](https://img.shields.io/github/stars/LHCWN/arkui-sem?style=social)  
  Semantic linter for ArkTS/ArkUI state and lifecycle bugs in coding agents. A fact extractor finds candidate bugs and a System One decision model judges each. Confident verdicts go back to the agent as findings, uncertain ones as questions. Ships as an opencode plugin and CLI. Prototype; benchmark is private.

- **[Evaluating Jev-Style Decision Models Against LLM Judges for Data Selection](https://arxiv.org/abs/2612.01182)**  
  Lovedeep Gondara, Jekaterina Novikova, Sagarika Suresh, Jack Ji, et al. · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01182)]  
  Compares hosted Jev, four open Jev-style models, their backbone LLMs (as option readouts and as generative judges) and a large LLM judge on data selection with HelpSteer2 and MultiPref, against annotator agreement. Every scorer overstates the quality of its top-quarter selection. Platt scaling on 100 items brings every scorer's mean selection calibration error below 0.05. Open 4-12B backbone readouts select as well as hosted Jev.

- **[Instinct-Reranker: From Ranking to Decisions in Retrieval](https://arxiv.org/abs/2612.00868)**  
  Siqiao Xue, Zexian Zhang, Ning Hu · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.00868)]  
  Releases 0.8B, 2B and 4B rerankers that judge each candidate under a task instruction and return P(yes) in one forward pass. Training uses supervised learning, then RL on decisions, with an anchored objective that keeps score levels stable. The 4B model matches or outperforms frontier decision models on answer triggering, budget constraints and retrieval decisions, while matching open rerankers on ranking.

- **[World Decision Model: Decision-Aware World Modeling for Reliable Long-Horizon Agents](https://arxiv.org/abs/2612.00802)**  
  Bo Shen, Junjie Zhang, Peijie Gao, Yongjie Zeng, et al. · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.00802)]  
  An actor-independent monitor for coding and computer-use agents. It keeps a Decision-Sufficient State, predicts action effects through parallel typed decision queries, and judges risk in one behavioral-decision call. WDM-4B and WDM-27B are trained on agent trajectories. Across four archived-trajectory benchmarks, WDM-27B reaches 91.03% AUROC and 73.81% TPR at FPR ≤ 5%.

- **[SLOPGAP](https://github.com/OptikToolsGit/SLOPGAP)**  
  OptikToolsGit · *GitHub* · 2026-12-01 · `💻 code / results`  
  [[Code](https://github.com/OptikToolsGit/SLOPGAP)] ![GitHub stars](https://img.shields.io/github/stars/OptikToolsGit/SLOPGAP?style=social)  
  Agent monitor that reads thinking, chat and tool calls, runs 225 checks per turn with TypeSafe Jev or local decision models, flags drift to a monitor chat, and can nudge, kill or log. Tested mainly on the Claude Code desktop app.

- **[lmbgithub/ai-resume-screening-system-one-kev](https://github.com/lmbgithub/ai-resume-screening-system-one-kev)**  
  lmbgithub · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/lmbgithub/ai-resume-screening-system-one-kev)] ![GitHub stars](https://img.shields.io/github/stars/lmbgithub/ai-resume-screening-system-one-kev?style=social)  
  Compares Kev System One models (0.8B, 4B, 9B), which score fixed answer options in one forward pass, with a gemma4:e2b Ollama LLM judge for resume-requirement screening. Uses 64 hand-labelled decisions on an Apple M1 Max. Kev-4B batch reaches 0.797 accuracy against 0.828 baseline, at 0.9 s per CV against 29 s. Non-inferiority at a 5-point margin is inconclusive.

- **[SOARS: System One Assisted Reranking for Agentic Search](https://arxiv.org/abs/2611.32917)**  
  University of Waterloo; Thomson Reuters Labs; University of Guelph · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32917)]  
  Training-free framework that uses a System One model for fast, calibrated relevance estimation in deep search agents. It selects passages and reranks candidates in a single call at each search step. On BrowseComp-Plus, GPT-5.4 Mini accuracy rises from 73.9% to 84.7% and search calls fall from 23 to 14.

- **[yogur/contextual-guard](https://github.com/yogur/contextual-guard)**  
  yogur · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/yogur/contextual-guard)] ![GitHub stars](https://img.shields.io/github/stars/yogur/contextual-guard?style=social)  
  Python library that uses System One decision models (hosted Jev, local Clef-Flash) to label proposed agent actions authorized, unauthorized or insufficient_evidence. It ships a benchmark on AgentDojo traces. Both models completed 10,357 static replay decisions. On 691 adjudicated disagreements, Jev allowed 130/171 unauthorized actions and Clef allowed 112/171.

- **[LISA: Leak, Injection & Simplicity Auditor](https://github.com/turenlabs/lisa)**  
  turenlabs · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/turenlabs/lisa)] ![GitHub stars](https://img.shields.io/github/stars/turenlabs/lisa?style=social)  
  GitHub Action that asks Jev yes/no questions about each part of a pull request diff: added secrets, security vulnerabilities, unneeded complexity and prompt injection. It also compares files that look duplicated. It comments on the exact line and fails the check on findings. Repositories can add custom questions.

- **[decision-agent-kit](https://github.com/urzuahq/decision-agent-kit)**  
  urzuahq · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/urzuahq/decision-agent-kit)] ![GitHub stars](https://img.shields.io/github/stars/urzuahq/decision-agent-kit?style=social)  
  Tooling that lets Claude Code and Codex harnesses ask a decision model about a session. A stop check asks whether a turn is really done, after rules read edits and test results. Trimming tool output and a shell risk gate were replayed over recorded sessions and parked.

- **[When to Test, Repair, or Regenerate: Decision-Guided Efficient RTL Generation](https://arxiv.org/abs/2611.28667)**  
  Southeast University; The Hong Kong University of Science and Technology; University of Sheffield · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28667)]  
  Adaptive harness for LLM-generated RTL that uses a specialized decision model to accept high-scoring initial implementations, allocate repair versus regeneration, and rank candidates. With DeepSeek, mean Pass@1 improves by 5.4–7.1 points over initial implementations on three benchmarks. Estimated inference cost falls 11.0–14.3% versus a testbench-guided repair baseline.

- **[Decision Columns as an Index: Interpretable Embeddings for Explainable Entity Matching and Search](https://arxiv.org/abs/2611.27910)**  
  Aadharsh Kannan, Robert Bruckner, Philip A. Bernstein · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27910)]  
  Builds embeddings from decision columns, each holding a decision model's calibrated yes/no/not-stated answer to a natural-language question. Similarity decomposes into per-question contributions. On WDC Products and STaRK-Amazon, question-space retrieval matches dense candidate generation in a retrieve-then-verify matcher. A small network predicts the vector from a dense embedding at roughly 1/200 the cost.

- **[Bel: Step-Level Policy Improvement of Visual Agents Without Training](https://arxiv.org/abs/2611.27222)**  
  Jiajun Fan, Ziwen Wang, Zhaoyu Zhu, Changyi Yang, et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27222)]  
  Marks each candidate action on its own copy of the screenshot and asks a decision model for the probability that executing it is right. It overrides greedy decoding only when greedy scores below a threshold. It beats greedy, voting, CATTS and GUI-Critic-R1 on recorded GUI steps, and raises live AndroidWorld and MiniWoB++ success and robot-pointing success.

- **[brianbell-x/codehygiene](https://github.com/brianbell-x/codehygiene)**  
  brianbell-x · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/brianbell-x/codehygiene)] ![GitHub stars](https://img.shields.io/github/stars/brianbell-x/codehygiene?style=social)  
  A 23.84 KiB, 1.58-bit System One model for code readability. 35 ternary tensors are compiled deterministically without training data or gradient descent and run in NumPy or the browser across 20+ languages. Outputs a score, archetype probabilities and line-level squiggles; includes an rl_reward for GRPO/PPO loops.

- **[factbag/factbag](https://github.com/factbag/factbag)**  
  factbag · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/factbag/factbag)] ![GitHub stars](https://img.shields.io/github/stars/factbag/factbag?style=social)  
  TypeScript library where Jev assesses whether document passages support, contradict or are irrelevant to declared claims. Assessments become evidence in a knowledge base with user rules; conclusions can be true, false, conflicted or unknown, with source passages retained. Early alpha.

- **[Tusharaws/jepa-agent-decision](https://github.com/Tusharaws/jepa-agent-decision)**  
  Tusharaws · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/Tusharaws/jepa-agent-decision)] ![GitHub stars](https://img.shields.io/github/stars/Tusharaws/jepa-agent-decision?style=social)  
  Tests whether judging a JEPA-style predicted tool result beats judging the call alone, on ALFWorld and AgentProcessBench. On held-out tau2, AUC rises from 0.489 to 0.662 with CLM-style heads and from 0.724 to 0.827 with a plain MLP. On ALFWorld, a learned selector raises games won from 63.4% to 72.4%.

- **[Vanguard: Knowing When to Trust the Draft in Speculative Vision-Language Agents](https://arxiv.org/abs/2611.23917)**  
  Hanqi Mao, Jiajun Fan, Ruihan Guo, Shuaike Shen, et al. · *Preprint* · 2026-11-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.23917)]  
  Training-free judge: a general decision model, with the screenshot in view, gives each candidate step from a small draft model a probability of being right in one forward pass. The best candidate is kept above a threshold, otherwise the large model writes the step. On web, mobile and embodied agents, a 2B draft is at least as accurate as its 8B target.

- **[psantillan/uniselector](https://github.com/psantillan/uniselector)**  
  psantillan · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/psantillan/uniselector)] ![GitHub stars](https://img.shields.io/github/stars/psantillan/uniselector?style=social)  
  Coding-agent supervisor: objects run with no model, and a decision model wakes the agent only when an essential variable leaves its limits. On a 200 s feed task the agent used 18 turns versus 93 alone, at 25% of the cost; the decision model cost 0.13% to 0.86% of the agent's cost.

- **[Edit Recommendation: Can LLMs Anticipate Edit Requests from Users, and When?](https://arxiv.org/abs/2611.21155)**  
  Daisuke Kikuta · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21155)] [[Code](https://github.com/ntt-dkiku/llm-edit-recommendation)]  
  Introduces EditRecBench, built from WildChat-4.8M logs, for predicting user edit requests to LLM agent artifacts. Adds decision model-based gating that filters predictions unlikely to be correct. The trained model outperforms existing decision models and raises pass@5 among shown suggestions by 12-25 points at a gating threshold.

- **[Jetriever: Shifting Agent Memory Retrieval from Similarity to Utility](https://arxiv.org/abs/2611.21478)**  
  University of Science and Technology of China (USTC) · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21478)] [[Code](https://github.com/imlrz/Jetriever)]  
  Replaces similarity search with full-pool utility scoring: the Jev decision model gives each stored memory a probability of being useful. On InMind's 125 indirect-query tasks the gold exchange ranks first in 84.8% of cases (1.6% for BM25), with 76.0% end-to-end Application. MemoryAgentBench four-dimension average rises from 44.3% to 55.4%.

- **[hersh-gupta/agent-safety-judges](https://github.com/hersh-gupta/agent-safety-judges)**  
  hersh-gupta · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/hersh-gupta/agent-safety-judges)] ![GitHub stars](https://img.shields.io/github/stars/hersh-gupta/agent-safety-judges?style=social)  
  Tests untuned Clef 27B as a one-pass judge of agent traces with four yes/no questions. AUROC is 0.909 on ControlArena (7,500 traces), 0.882 and 0.916 on two ATBench questions (1,000 traces) and 0.783 on MALT (172 runs). Reports length and bag-of-words baselines, and a tuned adapter that helped on one question of four.

- **[nosial/FederationJevGuard](https://github.com/nosial/FederationJevGuard)**  
  nosial · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/nosial/FederationJevGuard)] ![GitHub stars](https://img.shields.io/github/stars/nosial/FederationJevGuard?style=social)  
  FederationLib plugin that reviews reports, evidence, entities and content scans with a System One model, by default Jev, to combat spam and scams. It closes reports, classifies evidence and temporarily blacklists repeat offenders only when the model is confident and its answers agree.

- **[LEASH: Stay Safe in Agentic Robotics](https://arxiv.org/abs/2611.14115)**  
  Xi'an Jiaotong-Liverpool University; Duke Kunshan University · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.14115)] [[Code](https://github.com/zhuqinfeng1999/LEASH)]  
  Introduces RoboRisk, a safety benchmark of 92 simulated and 13 physical-robot tasks, and LEASH, which uses a decision model (Jev or OpenAI's Decisions API) for task, action and commit gates. LEASH reduces harm across all six foundation models while largely preserving task completion.

- **[Decision Models as Policy Gates for Coding Agents: Explicit Policy Boundaries Improve Detection and Reduce False Alarms](https://arxiv.org/abs/2611.02155)**  
  Agent Approve · *Preprint* · 2026-11-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.02155)] [[Code](https://github.com/agentapprove/decision-policy-rules)]  
  Evaluates 22 hosted decision models and two prompted general models as classifiers for a 28-rule policy engine on 2,643 tool calls. Explicit boundaries as examples raised recall by 5.5-26.1 points on all 23 available models; Jev 1.14's recall rose from 89.3% to 98.2% with unnecessary interruptions falling from 30.6% to 4.8%.

- **[To Jev or Not to Jev: When Can System-1 Decision Models Replace LLM Judges?](https://arxiv.org/abs/2611.00505)**  
  Shreyas Subramanian · *Preprint* · 2026-10-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.00505)]  
  Evaluates 14 System-1 decision models against four generative judges on eleven judge benchmarks. Five are statistically indistinguishable from GPT-5.6 without reasoning on pairwise and best-of-4 benchmarks; with a reference answer, eleven reach 90.3-93.4% on JudgeBench.

- **[caldeirav/sub15-breaker](https://github.com/caldeirav/sub15-breaker)**  
  caldeirav · *GitHub* · 2026-10-31 · `💻 code / results`  
  [[Code](https://github.com/caldeirav/sub15-breaker)] ![GitHub stars](https://img.shields.io/github/stars/caldeirav/sub15-breaker?style=social)  
  Research reference implementation comparing a calibrated ModernBERT binary classifier with an LLM reviewer as a pre-execution check on agent tool actions in a simulated banking setting. Uses agentgateway, LangGraph on LM Studio and MLflow. The target is 15 ms classifier decision computation, with one forward pass and no generated tokens.

- **[Think Before You Act: Decision Gate for LLM Agents](https://arxiv.org/abs/2610.38620)**  
  IBM SIL · *Preprint* · 2026-10-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.38620)]  
  JevAct intercepts selected agent actions before execution, compiling domain policies into executable state checks and structured questions evaluated by a prefill-only decision model. Evaluated on eleven LLM agents on τ²-bench Airline and Telecom and BFCL, with consistent gains on Telecom and BFCL and mixed results on Airline.

- **[Predict the Reward, Not the World: World Reward Models for ML Agents](https://arxiv.org/abs/2610.38439)**  
  Yuxiao Lee, Zherui Yang, Fan Liu, Hao Liu · *Preprint* · 2026-10-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.38439)]  
  ForeCritic adapts a 9B typed decision model to 5k executed program pairs to choose which candidate will perform better. On 12,438 held-out pairs from 26 tasks it picks the better program 79.4% of the time vs 53-62% for general LLM judges; inside three agents it cuts mean task time 4.4-7.5x.

- **[tractian/talos](https://github.com/tractian/talos)**  
  tractian · *GitHub* · 2026-10-22 · `💻 code / results`  
  [[Code](https://github.com/tractian/talos)] ![GitHub stars](https://img.shields.io/github/stars/tractian/talos?style=social)  
  An open System One model in a single gate for Modbus and OPC UA requests from agents and humans, deciding allow, cache, defer or deny in about 5 ms on a laptop CPU. On an unseen plant type and three unseen agent types it catches 98% of bad requests with 0.6% good requests blocked.

- **[code-larp/larp](https://github.com/code-larp/larp)**  
  code-larp · *GitHub* · 2026-10-20 · `💻 code / results`  
  [[Code](https://github.com/code-larp/larp)] ![GitHub stars](https://img.shields.io/github/stars/code-larp/larp?style=social)  
  Terminal coding agent written in Go with a decision layer. Small System One classifiers answer closed yes/no, multiple-choice or score questions with calibrated probabilities at each step, through hooks such as permission risk (read, edit, exec, external, destructive) and routing. Answers are acted on only when confident; the large model does the reasoning.

- **[mani-aiml/jev-demos](https://github.com/mani-aiml/jev-demos)**  
  mani-aiml · *GitHub* · 2026-10-19 · `💻 code / results`  
  [[Code](https://github.com/mani-aiml/jev-demos)] ![GitHub stars](https://img.shields.io/github/stars/mani-aiml/jev-demos?style=social)  
  Demo folders for Jev and other System One models. Jev and Laya grade the same 500 AI-written answers zero-shot, then Laya and Strands Decider 2B are fine-tuned on the same split. Also covers prompt injection of a review gate (Jev vs Claude Haiku 4.5) and a listing-photo checker.

- **[StopLoss: Teaching Agents to Predict Failure and Stop Early](https://arxiv.org/abs/2610.25525)**  
  Jiarong Liang, Xueguang Ma, Dongfu Jiang, Yuxuan Zhang, et al. · *Preprint* · 2026-10-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25525)] [[Code](https://github.com/TIGER-AI-Lab/StopLoss)]  
  A small fine-tuned language-model monitor scores recent tool steps in a single forward pass and a calibrated threshold triggers aborting likely-failing coding runs. Lowers cost per retained solve by 4.5% on SWE-bench Verified while preserving 99% of successful runs, and by up to 31% on a Pro subset.

- **[atvari-eu/opencode-decisions](https://github.com/atvari-eu/opencode-decisions)**  
  atvari-eu · *GitHub* · 2026-10-17 · `💻 code / results`  
  [[Code](https://github.com/atvari-eu/opencode-decisions)] ![GitHub stars](https://img.shields.io/github/stars/atvari-eu/opencode-decisions?style=social)  
  OpenCode plugin that connects System One decision-model judgments (default model Jev) to agent sessions. Covers screening tool results for junk and prompt injection, judgment tools, model routing, done-checks, approvals, semantic search and verdict-based context compaction. No benchmark numbers reported.

- **[DelvisorLabs/Pyro](https://github.com/DelvisorLabs/Pyro)**  
  DelvisorLabs · *GitHub* · 2026-10-17 · `💻 code / results`  
  [[Code](https://github.com/DelvisorLabs/Pyro)] ![GitHub stars](https://img.shields.io/github/stars/DelvisorLabs/Pyro?style=social)  
  Self-hosted monitoring harness for System One models. Policies combine pattern checks with semantic questions answered by TypeSafe and return allow, review or block. Includes a CLI, a dashboard with policy playground and trace view, an evaluation lab, a review inbox and an API.

- **[Jev-as-a-Judge for Brazilian Portuguese Information Retrieval: Relevance Assessment and Reranking](https://arxiv.org/abs/2610.23346)**  
  Leandro Carísio Fernandes, Jayr Pereira · *Preprint* · 2026-10-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.23346)]  
  Uses Jev to produce relevance judgments for four Brazilian Portuguese IR collections: exact agreement 52.9% to 64.9%, with Kendall's tau 0.90 to 0.93 on retrieval system rankings for two collections. As a reranker over BM25, it raises nDCG@10 from 0.3329 to 0.6331 on Quati.

- **[Prune the Summary, Not the History: Source-Judged Compaction for Long-Horizon Agents](https://arxiv.org/abs/2610.20927)**  
  Guanghui Min, Chen Chen · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.20927)] [[Code](https://github.com/GuanghuiMin/sjc)]  
  A training-free step scoring each summary entry with Jev for whether it has a source in environment outputs, removing unsupported entries. On AppWorld and OfficeBench with two agent models it improves cross-run reliability over the compressor by 2.1%-8.9% without raising token usage.

- **[Judges Follow the Reference: The Derivation Gap in Verifying Tool-Call Arguments](https://arxiv.org/abs/2610.18497)**  
  Linhai Ma, Yan Wang, Lingfei Qian, Yupeng Cao, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18497)] [[Code](https://github.com/SarielMa/DeRef_release)]  
  Finds seven tool-call judges, including System One models CLM and Jev, accept correct values less often when their input holds no reference for them. Introduces DeRef, a separate model that writes a reference from the full history; it improves argument AUROC for all judges across three benchmarks.

- **[SkillScreen: High-Recall Screening of Malicious Agent Skills with Decision Models](https://arxiv.org/abs/2610.17727)**  
  Jerrold Huang, Junwei Quan, Saiyue Lyu, Zihan Guo, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.17727)] [[Code](https://github.com/JerroldH/SkillScreen)]  
  A compact decision model scoring skill maliciousness from SKILL.md in one forward pass. On MaliciousSkillBench it flags 20-25% of benign skills at 99% recall on unseen attack families, fewer than the word-level classifier and prompted LLM judges tested.

- **[Suggested Is Not Superseded: A Pre-Registered Evaluation of a System-One Model as a Memory-Retirement Gate](https://arxiv.org/abs/2610.15710)**  
  Xupeng Chen, Chenqian Le · *Preprint* · 2026-10-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.15710)]  
  Evaluates Jev as a gate for retiring stored memory claims on 500 labelled pairs. Jev never retired a claim on 141 same-conversation non-changes, but the binary gate retires 39.2% of claims whose change is only suggested; a three-way decision cuts this to 15.5% at a 15.3-point detection cost.

- **[Decision Models as Verifiers for Web Agents](https://github.com/shankar-soma/decision-model-verifier)**  
  shankar-soma · *GitHub* · 2026-10-10 · `💻 code / results`  
  [[Code](https://github.com/shankar-soma/decision-model-verifier)] ![GitHub stars](https://img.shields.io/github/stars/shankar-soma/decision-model-verifier?style=social)  
  Uses a decision model (Jev) to judge whether web agent runs succeeded and had side effects, from short run records. Evaluated on the AgentRewardBench test split (1,106 runs). Success F1 is 73.2 with about 3,400 input tokens per run. A Qwen judge on raw input scores 73.4 with about 11,100 tokens.

- **[madxmike/gallant](https://github.com/madxmike/gallant)**  
  madxmike · *GitHub* · 2026-10-09 · `💻 code / results`  
  [[Code](https://github.com/madxmike/gallant)] ![GitHub stars](https://img.shields.io/github/stars/madxmike/gallant?style=social)  
  A customizable Go CLI linter that uses decision models (Jev, Clef and other System One models) to apply fuzzy rules to code, documents and other text files, with provider and rule configuration.

- **[romain-cll/reflex-rag](https://github.com/romain-cll/reflex-rag)**  
  romain-cll · *GitHub* · 2026-10-08 · `💻 code / results`  
  [[Code](https://github.com/romain-cll/reflex-rag)] ![GitHub stars](https://img.shields.io/github/stars/romain-cll/reflex-rag?style=social)  
  Replaces the LLM judge in an agent retrieval loop with a system-one decision model (Jev). On a 60-question held-out test split, it matches the Claude Haiku 5.5 low-effort loop (86.8% context complete). Median retrieval is about 10x faster (0.68 s vs 6.45 s) and 58% cheaper. Includes evals, traces and a measured fallback fix.

- **[everafterlabs/jes](https://github.com/everafterlabs/jes)**  
  everafterlabs · *GitHub* · 2026-09-29 · `💻 code / results`  
  [[Code](https://github.com/everafterlabs/jes)] ![GitHub stars](https://img.shields.io/github/stars/everafterlabs/jes?style=social)  
  Open-source guardrails that check prompts, retrieved content, skills, tool calls and responses for prompt injection, jailbreaks and secret/PII leaks, with every judgment made by a System One decision model (Jev or Laya) and secrets redacted locally before any model sees the text.

- **[JEV as a Judge for Agent Trace Security: An Empirical Comparison with Generative LLM Judges](https://arxiv.org/abs/2609.34862)**  
  Zhiqiang Wang, Yichao Gao · *Preprint* · 2026-09-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.34862)]  
  Compares JEV with four generative judges on 5,219 trajectories across four benchmarks. JEV attains a benchmark-averaged positive-class F1 of 77.8 vs 74.1 for the strongest generative configuration, with median successful-call latency of 0.99 s and about $0.000195 per valid judgment.

- **[Calibrated Decision Models for Autonomous Penetration-Testing Harnesses: JEV and Laya as System One Decision Layers for LLM-Driven Pentest Agents](https://arxiv.org/abs/2609.28940)**  
  Joas Antonio dos Santos Barbosa · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.28940)]  
  Defines four decision points (finding adjudication, severity recalibration, agent pruning, confirmation loops) and presents an exploratory NeuroSploit case study against a web target with 13 vulnerabilities. Differences in severity distribution and runtime motivate the architecture but do not establish statistical significance.

- **[TrustifAI/typed_evals](https://github.com/TrustifAI/typed_evals)**  
  TrustifAI · *GitHub* · 2026-09-20 · `💻 code / results`  
  [[Code](https://github.com/TrustifAI/typed_evals)] ![GitHub stars](https://img.shields.io/github/stars/TrustifAI/typed_evals?style=social)  
  A Python toolkit for checking LLM answers, RAG responses and agent runs with typed decision-model judges (Jev default), returning scores and pass/fail per metric, with tool-call guards before execution and human-label calibration.

- **[semanticpolicy/semantic-policy](https://github.com/semanticpolicy/semantic-policy)**  
  semanticpolicy · *GitHub* · 2026-09-20 · `💻 code / results`  
  [[Code](https://github.com/semanticpolicy/semantic-policy)] ![GitHub stars](https://img.shields.io/github/stars/semanticpolicy/semantic-policy?style=social)  
  Alpha .NET library for semantic decisions answered by a decision model. Rules map provider probabilities to Allow, Warn, Abstain, Escalate or Deny with per-provider thresholds and margin gates. An evaluation CLI measures rules on labelled examples with precision, recall and threshold sweeps. Providers include TypeSafe Jev and System One.

- **[clouatre-labs/decisions-judge-mcp](https://github.com/clouatre-labs/decisions-judge-mcp)**  
  clouatre-labs · *GitHub* · 2026-09-20 · `💻 code / results`  
  [[Code](https://github.com/clouatre-labs/decisions-judge-mcp)] ![GitHub stars](https://img.shields.io/github/stars/clouatre-labs/decisions-judge-mcp?style=social)  
  MCP server that gives agents typed decisions about JSON application state in one request: yes/no probability (noul), choice among options, and score on ordered levels. Backed by the TypeSafe System One model (Jev) through its SDK, with an optional Cloudflare Workers AI provider. Includes a fallback envelope when the model is unreachable.

- **[Barneyjm/decision-circuits](https://github.com/Barneyjm/decision-circuits)**  
  Barneyjm · *GitHub* · 2026-09-19 · `💻 code / results`  
  [[Code](https://github.com/Barneyjm/decision-circuits)] ![GitHub stars](https://img.shields.io/github/stars/Barneyjm/decision-circuits?style=social)  
  Zero-dependency Python SDK that sends typed questions to a System One model and gets calibrated probabilities back. Code-defined gates (thresholds, AND/OR/NOT, argmax with a confidence floor, votes) abstain or escalate when uncertain. It ships tool-call guard and guardrail adapters for LangChain, the OpenAI Agents SDK and the Claude Agent SDK.

- **[theyashwanthsai/jevals](https://github.com/theyashwanthsai/jevals)**  
  theyashwanthsai · *GitHub* · 2026-09-18 · `💻 code / results`  
  [[Code](https://github.com/theyashwanthsai/jevals)] ![GitHub stars](https://img.shields.io/github/stars/theyashwanthsai/jevals?style=social)  
  Eval framework that grades saved LLM or agent output against code-defined yes/no, choice and score checks using Jev, returning a confidence with each result. Low-confidence results can be routed to a human or larger model. Research preview; 32 answers cost about $0.0002.

- **[thruwire/foreman](https://github.com/thruwire/foreman)**  
  thruwire · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/thruwire/foreman)] ![GitHub stars](https://img.shields.io/github/stars/thruwire/foreman?style=social)  
  A semantic supervisor that places a fast decision model (Jev or OpenAI's Decisions API) above slower coding agents such as Codex, OpenCode, Hermes and Deep Agents, assessing completion, requirements, test sufficiency and the need for verification or human input, then deciding continue, steer, stop, retry or finish.

- **[hev/reranker](https://github.com/hev/reranker)**  
  hev · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/hev/reranker)] ![GitHub stars](https://img.shields.io/github/stars/hev/reranker?style=social)  
  Python library that reranks documents with decision models (Jev, Perplexity, Clef, OpenAI) through one call. Supports pair, batch (up to 30 documents, one probability each) and choice request shapes. Benchmark results on BEIR shortlists are linked from a companion repository, hev/rerank-bench.

- **[GhalebDweikat/winnow](https://github.com/GhalebDweikat/winnow)**  
  GhalebDweikat · *GitHub* · 2026-09-16 · `💻 code / results`  
  [[Code](https://github.com/GhalebDweikat/winnow)] ![GitHub stars](https://img.shields.io/github/stars/GhalebDweikat/winnow?style=social)  
  A context sieve for Claude Code: each large tool result is split into blocks and a System One model (Jev by default) answers a yes/no relevance question per block. Blocks judged confidently unneeded are replaced by a stub with a summary and a recall key.

- **[Provon: The decision layer for agents](https://github.com/provon/provon)**  
  provon · *GitHub* · 2026-08-24 · `💻 code / results`  
  [[Code](https://github.com/provon/provon)] ![GitHub stars](https://img.shields.io/github/stars/provon/provon?style=social)  
  Open-source enforcement point between an agent and model providers, APIs and local tools. Evaluates each model call and tool action with rules, calibrated SystemOne-compatible decision models or any LLM, decides allow, deny or confirm, and records trace evidence as Findings.

</details>

<a id="teacher-for-rl"></a>

<details>
<summary><b>Teacher for RL (3)</b></summary>

- **[Decision Models Are General-Purpose Process Reward Models](https://arxiv.org/abs/2611.27068)**  
  Jiajun Fan, Qinglong Zheng, Ziwen Wang, Bangji Yang, et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27068)]  
  DM-PRM asks a yes/no decision model one question per step and adds the standardised answers to the advantage, with no step labels, fine-tuning or critic. With Qwen2.5-1.5B it lifts GRPO by over twenty points on ALFWorld and over ten on WebShop. It also improves GiGPO and GraphGPO.

- **[Actor, Judge, or Teacher? Understanding Decision Models in Long-Horizon Agents](https://arxiv.org/abs/2611.17167)**  
  Zhejiang University; Baidu · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.17167)] [[Code](https://github.com/ZJU-REAL/decision-agents)]  
  Compares three decision models and three LLMs as actors and judges on ALFWorld, and uses JEV as an RL teacher. As a teacher, JEV raises a Qwen2.5-1.5B policy over GRPO from 72.8% to 82.9% success on ALFWorld and from 56.8% to 71.4% on WebShop.

- **[The Blindfolded Controller: Decision Model-Guided Training for Reinforcement Learning](https://arxiv.org/abs/2611.07934)**  
  *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.07934)]  
  Presents Decision Model-Guided Training (DMGT). Decision models given an environment and task description perform well on sparse-reward tasks but do not learn from reward. RL agents learn from reward but explore slowly. DMGT uses decision models to guide RL training in sparse-reward settings.

</details>

## ⚙️ Inference Systems

*Engines optimized for categorical decision workloads.*

<a id="state-forking--prefix-reuse"></a>

<details>
<summary><b>State Forking & Prefix Reuse (8)</b></summary>

- **[asafb2k/system_one_models_serving](https://github.com/asafb2k/system_one_models_serving)**  
  asafb2k · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/asafb2k/system_one_models_serving)] ![GitHub stars](https://img.shields.io/github/stars/asafb2k/system_one_models_serving?style=social)  
  Benchmarks inference speed-ups for the elephant-1 9B decision model on one RTX 4090. It measures latency and the shift in answer probabilities against a reference engine. Engine fixes and fork-budget tuning give 1.1-2.2× speed-up and use 3.8 GiB less, with answers within noise. CUDA graphs and FP8 gave no valid speed-up. It also runs bison-1 (31B) on the same 24 GB card.

- **[Flide: Accelerating Decision Inference with Exact State Forking](https://arxiv.org/abs/2610.42148)**  
  Bobo Li, Jiajia Song, Hao Fei, Wynne Hsu, et al. · *Preprint* · 2026-10-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.42148)] [[Code](https://github.com/OmniJev/Flide)] [[Project](https://flide.org)]  
  An inference engine that decouples a decision request's logical tree from its physical execution in one flattened token stream, using ForkAttention across attention and Gated DeltaNet layers. Answers queries up to 9.5 times faster than vLLM and SGLang while staying closest to a float32 reference in total variation distance.

- **[PathoJev: Efficient Pathology Decisions from Shared Visual Context](https://arxiv.org/abs/2610.40752)**  
  Chengyang Zhang, Wenchuan Zhang, Bo Li, Xinyu Liu, et al. · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40752)]  
  Encodes each slide once and evaluates independent question suffixes in batches over the shared visual context, reusing recurrent states. The 9B and 27B models reach mean accuracies of 77.2% and 78.1% on three whole-slide benchmarks; shared context speeds eight-question workloads by 6.9x and 5.9x.

- **[DFIP: Decision-Focused Inference Path for System One Models](https://arxiv.org/abs/2610.36804)**  
  Superagent Technologies Inc. · *Preprint* · 2026-10-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.36804)] [[Code](https://github.com/superagent-ai/dfip)]  
  An empirical study of selective CUDA graph replay, candidate-token projection and length-aware batching in PPLX-Decider, Liquid d1-3B, Clef-Flash and GLiNER2.5-Decide. Short Boolean resident speedups over strengthened native are 2.47x for Decider and 1.45x for Clef; gains reverse under diverse arrivals.

- **[Seeing the Options: What Should a Visual Candidate See?](https://arxiv.org/abs/2610.33702)**  
  Fengxin Li · *Preprint* · 2026-10-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.33702)]  
  Compares joint and independent candidate encoding for single-pass decisions over image candidates. Continuing each candidate from a forked cache of the encoded request recovers 11 to 13 of the 12 to 17 points independent encoding loses, and order invariance stays exact when candidates never see each other.

- **[VideoJev: System One Model for Video Understanding and Interaction](https://arxiv.org/abs/2610.18615)**  
  Yuhan Zhu, Xiangyu Zeng, Qingyi Si, Chenxu Yang, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18615)] [[Code](https://github.com/MCG-NJU/VideoJev)] [[Project](https://mcg-nju.github.io/VideoJev)]  
  Replaces autoregressive answer decoding with a shared head scoring temporal intervals and text options, with cached and joint inference reusing visual computation. VideoJev-4B and 35B-A3B improve mean mIoU over backbones by 6.7 and 10.8 points; video QA inference is over 100x faster than Thinking mode.

- **[hybridgroup/jeyzma](https://github.com/hybridgroup/jeyzma)**  
  hybridgroup · *GitHub* · 2026-09-27 · `💻 code / results`  
  [[Code](https://github.com/hybridgroup/jeyzma)] ![GitHub stars](https://img.shields.io/github/stars/hybridgroup/jeyzma?style=social)  
  Runs System One models locally in the browser using Go compiled with TinyGo to WebAssembly, on llama.cpp through yzma's exp/decide package. Each typed question returns a probability per option from one forward pass. DecideMany decodes the state once and shares it across all questions. Six GGUF models are listed.

- **[DreamBlooms/dohnuts.cpp](https://github.com/DreamBlooms/dohnuts.cpp)**  
  DreamBlooms · *GitHub* · 2026-09-21 · `💻 code / results`  
  [[Code](https://github.com/DreamBlooms/dohnuts.cpp)] ![GitHub stars](https://img.shields.io/github/stars/DreamBlooms/dohnuts.cpp?style=social)  
  Native C++ inference for Dohnuts built on llama.cpp: runs the Qwen3.5-0.8B base with merged LoRA, scores candidate markers with a scalar decision head and returns probabilities from one forward pass on CPU. Also runs other decision models through profiles.

</details>

<a id="apis--specifications"></a>

<details>
<summary><b>APIs & Specifications (12)</b></summary>

- **[Mentioum/decision-mcp](https://github.com/Mentioum/decision-mcp)**  
  Mentioum · *GitHub* · 2026-12-30 · `💻 code / results`  
  [[Code](https://github.com/Mentioum/decision-mcp)] ![GitHub stars](https://img.shields.io/github/stars/Mentioum/decision-mcp?style=social)  
  MCP and REST server placed in front of a locally hosted decision model, such as Clef 2 on llama.cpp. Agents ask typed questions (noul yes/no, choice, score) and get calibrated probabilities in one pass. Rubrics are saved as versioned JSON and can be exposed as MCP tools.

- **[SoundBlaster/SwiftDecision](https://github.com/SoundBlaster/SwiftDecision)**  
  SoundBlaster · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/SoundBlaster/SwiftDecision)] ![GitHub stars](https://img.shields.io/github/stars/SoundBlaster/SwiftDecision?style=social)  
  Swift library that turns System One model probabilities into typed decisions: choice, yes/no (noul) and rubric score. Supports acceptance thresholds, abstention or fallback, and replaceable backends (Jev, local Laya via MLX, custom). Adds request and output validation, timeouts, and content-free traces and metrics.

- **[nace-ai/cookbook](https://github.com/nace-ai/cookbook)**  
  Nace.AI · *GitHub* · 2026-12-21 · `💻 code / results`  
  [[Code](https://github.com/nace-ai/cookbook)] ![GitHub stars](https://img.shields.io/github/stars/nace-ai/cookbook?style=social)  
  Index of Nace projects: Drex decision models that return calibrated probabilities for typed yes/no, choice and rating questions without generating text, a POST /v1/systemone runtime, llama.cpp and Ollama forks, Kapitsa inference on Apple Silicon, the Drexcules harness, and extensions for coding agents, frameworks and SQL.

- **[Prompt Optimization for Decision Models](https://arxiv.org/abs/2612.23206)**  
  Benjamin Jacob Bodner · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23206)] [[Code](https://github.com/BjBodner/decision-model-prompt-optimizers)] ![GitHub stars](https://img.shields.io/github/stars/BjBodner/decision-model-prompt-optimizers?style=social)  
  Adapts six prompt optimizers (MIPROv2, GEPA, TextGrad, Trace/OptoPrime, ReAPO, FAPO) to decision-model APIs that return a probability per option. On five intent and tool-selection datasets with 60 to 199 options, one sentence per option gains +3.5 points, and optimizers add +0.02 to +5.3 points over that, pooled over 5,035 held-out items.

- **[slavabars/decision-cascade](https://github.com/slavabars/decision-cascade)**  
  slavabars · *GitHub* · 2026-12-12 · `💻 code / results`  
  [[Code](https://github.com/slavabars/decision-cascade)] ![GitHub stars](https://img.shields.io/github/stars/slavabars/decision-cascade?style=social)  
  Open-source, self-hosted decision engine. Decision heads return typed, calibrated probabilistic answers (Noul yes/no, Choice, Score) without generating tokens. It has a cheap-to-strong model cascade, the /v1/systemone protocol, and a train, calibrate, evaluate, deploy loop. Apache-2.0.

- **[Poobalan1210/strands-decider-microvms](https://github.com/Poobalan1210/strands-decider-microvms)**  
  Poobalan1210 · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/Poobalan1210/strands-decider-microvms)] ![GitHub stars](https://img.shields.io/github/stars/Poobalan1210/strands-decider-microvms?style=social)  
  Shared strands-decider-2B decision model served on AWS Lambda MicroVMs behind a router Lambda, with typed questions and calibrated answers. Reports before/after fixes: bf16 weights cut memory from 8.7 to 4.0 GB and p50 from 7.7 to 3.7 s; per-key limit cut a quiet key's p50 from 5.0-5.3 s to 1.4 s.

- **[judgment](https://github.com/chussenot/judgment)**  
  chussenot · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/chussenot/judgment)] ![GitHub stars](https://img.shields.io/github/stars/chussenot/judgment?style=social)  
  Rust crate and jud CLI for typed judgments from System One models. A decision is a .jud rubric file or Rust types; answers are verified before reading, probabilities typed, and decisions testable without a key via recorded answers. jud record, eval and tune grade recordings against labels and propose gate thresholds. Includes a Claude Code plugin.

- **[STAIxBWLB/agent-decide](https://github.com/STAIxBWLB/agent-decide)**  
  STAIxBWLB · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/STAIxBWLB/agent-decide)] ![GitHub stars](https://img.shields.io/github/stars/STAIxBWLB/agent-decide?style=social)  
  Decision layer (adec) for agents that returns typed choices over System One decision models. Reports probabilities, a top-1 minus top-2 margin and calibrated abstention with closed reasons, and keeps a content-free shadow log. Supports model routing behind policy files, and a logits provider that turns an OpenAI-compatible model into a decider. Has a CLI, loopback server and MCP server.

- **[opensystemoneorg/opensystemone](https://github.com/opensystemoneorg/opensystemone)**  
  opensystemoneorg · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/opensystemoneorg/opensystemone)] ![GitHub stars](https://img.shields.io/github/stars/opensystemoneorg/opensystemone?style=social)  
  Open specification for System One model APIs: a request/response contract (model, state, questions, assets) with decision and extraction question types, dated immutable releases, standard errors and file assets. A superset of TypeSafe's format. Includes a conformance suite that checks a live endpoint.

- **[nace-ai/langchain-nace](https://github.com/nace-ai/langchain-nace)**  
  Nace · *GitHub* · 2026-10-29 · `💻 code / results`  
  [[Code](https://github.com/nace-ai/langchain-nace)] ![GitHub stars](https://img.shields.io/github/stars/nace-ai/langchain-nace?style=social)  
  LangChain integration for Drex, Nace's decision models. It provides a classifier, router, LangGraph edge and agent middleware. Drex answers typed questions (yes/no, choice, score) with a probability for every option instead of generated text. Used to route requests, pick models, or check tool calls before they run.

- **[HillPhelmuth/DecisionsDotNet](https://github.com/HillPhelmuth/DecisionsDotNet)**  
  HillPhelmuth · *GitHub* · 2026-10-05 · `💻 code / results`  
  [[Code](https://github.com/HillPhelmuth/DecisionsDotNet)] ![GitHub stars](https://img.shields.io/github/stars/HillPhelmuth/DecisionsDotNet?style=social)  
  Type-safe .NET 10 SDK for LLM decision models. Asks yes/no, choice, score and bounding-box questions and returns calibrated probabilities as typed answers. Works with TypeSafe Jev, OpenRouter, OpenAI, Microsoft Foundry and Azure OpenAI. Add-on packages cover caching, test fakes and Microsoft.Extensions.AI tool, guardrail and workflow-routing integration.

- **[elbruno/ElBruno.AI.Decisions](https://github.com/elbruno/ElBruno.AI.Decisions)**  
  elbruno · *GitHub* · 2026-09-22 · `💻 code / results`  
  [[Code](https://github.com/elbruno/ElBruno.AI.Decisions)] ![GitHub stars](https://img.shields.io/github/stars/elbruno/ElBruno.AI.Decisions?style=social)  
  .NET 10 SDK for classification, routing, rubric scoring and proposition assessment that returns probability distributions instead of generated text. Provides one IDecisionClient API with packages for Microsoft Foundry (Microsoft-Decision-1), local Ollama System One models and the TypeSafe AI Jev SDK. Version 0.8.0 is published on NuGet.

</details>

## 📊 Benchmarks & Evaluation

*Capability and reliability evaluation.*

<a id="capability-spectrum"></a>

<details>
<summary><b>Capability Spectrum (54)</b></summary>

- **[SPOF-Bench: Matched-Budget Evaluation of Multi-Hop Fourth-Party Risk Across LLM Agents and System-1 Decision Models](https://arxiv.org/abs/2612.46406)**  
  Zidan Zhu · *Preprint* · 2026-12-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.46406)] [[Code](https://github.com/UAIRI/SPOF-Bench)] [[Project](https://spof-bench.uairi.org)] ![GitHub stars](https://img.shields.io/github/stars/UAIRI/SPOF-Bench?style=social)  
  Open deterministic underwriting benchmark over hidden two- and three-hop vendor graphs, using keyed SHA-256 state forking and 14 anti-shortcut checks. Evaluates 10 tool-calling LLMs, 11 System-1 decision models and a Bayesian filter under identical probe budgets across 64 paired worlds. Perplexity Decider V1.2 matches mid-tier LLM wealth at USD 0.37 total API billing.

- **[Thinking Fast About Claims: System One Models versus Small LLMs for Zero-Shot Fact-Checking Verdicts](https://github.com/lucasfrag/fact-checking-system-one)**  
  lucasfrag · *GitHub* · 2026-12-29 · `💻 code / results`  
  [[Code](https://github.com/lucasfrag/fact-checking-system-one)] ![GitHub stars](https://img.shields.io/github/stars/lucasfrag/fact-checking-system-one?style=social)  
  Code to reproduce a zero-shot fact-checking verdict comparison on AVeriTeC, FEVER, LIAR-PLUS, SciFact and Climate-FEVER. Compares System One models (Jev, Laya, Lev, Clef, Open-Jev) answering in one forward pass against open LLMs of 4–8B parameters and OpenAI models, using dataset-released evidence and labels.

- **[InstinctBench](https://github.com/naturalintell/instinctbench)**  
  naturalintell · *GitHub* · 2026-12-27 · `💻 code / results`  
  [[Code](https://github.com/naturalintell/instinctbench)] [[Project](https://natural.inc/instinctbench/)] ![GitHub stars](https://img.shields.io/github/stars/naturalintell/instinctbench?style=social)  
  Open benchmark of System One models for finance with 1.4 million decisions of 92 kinds drawn from filings, rules, markets and courts. Labels come from publisher-filled fields, arithmetic, code-inserted errors or later records. Includes a leaderboard and a fast-against-slow comparison. Experts have not reviewed the real-error items.

- **[Evaluating Real-Time Generalist Gaming Agents Across a Massive Number of Games](https://arxiv.org/abs/2612.43281)**  
  Benedikt Schink, Matin Urdu, Arian Urdu, Wayne Chi, et al. · *Preprint* · 2026-12-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.43281)] [[Project](https://generalistgaming.org/)]  
  Introduces GG Agents, a real-time continual learning benchmark of 100 games across more than 10 genres, drawn from a private pool of over 10,000 games. It evaluates VLMs, decision models and gaming VLAs. State-of-the-art vision-language agents outperform decision models and gaming VLAs overall. An easier version is on Kaggle.

- **[DECA Bench: Decision Evals for Conversational Agents](https://github.com/bluejay-ai-dev/deca-bench)**  
  Bluejay Labs · *GitHub* · 2026-12-24 · `💻 code / results`  
  [[Code](https://github.com/bluejay-ai-dev/deca-bench)] ![GitHub stars](https://img.shields.io/github/stars/bluejay-ai-dev/deca-bench?style=social)  
  Benchmark and harness for decision models that read a customer-service call moment once and return a probability for each answer without writing text. Covers routing, policy, next action, triage and call ending. Ships 9 sample questions (6 text, 3 audio) and 26 model setups. The 300 text and 90 audio leaderboard questions are held out.

- **[Trajectory Analysis Index (TAI) v0.1](https://github.com/evolving-machines-lab/trajectory-analysis-index)**  
  evolving-machines-lab · *GitHub* · 2026-12-21 · `💻 code / results`  
  [[Code](https://github.com/evolving-machines-lab/trajectory-analysis-index)] ![GitHub stars](https://img.shields.io/github/stars/evolving-machines-lab/trajectory-analysis-index?style=social)  
  Three-track benchmark for agent trajectory analysis: decision models, fixed-harness LLMs and open agents. Five equal-weight pillars cover reward hacking, failure attribution, decisive-step localization, outcome validity and safety. Scoring is chance-normalized, with private same-domain and unseen-domain splits, and reports ECE and Brier calibration.

- **[yds5004/agent-router-bench](https://github.com/yds5004/agent-router-bench)**  
  yds5004 · *GitHub* · 2026-12-17 · `💻 code / results`  
  [[Code](https://github.com/yds5004/agent-router-bench)] ![GitHub stars](https://img.shields.io/github/stars/yds5004/agent-router-bench?style=social)  
  Benchmark of lightweight decision models as routers and guardrails in multi-agent systems, with vLLM serving recipes. Gemini Decision 2 scores 90.3% on routing to 1 of 10 agents or out of scope (300 examples), 70.7% on prompt injection and 92.0% on harmful requests, against a Naive Bayes baseline.

- **[AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle](https://arxiv.org/abs/2612.22634)**  
  Zifei Shan, Yao Zhou, Haolin Yan, Dahai Peng, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22634)] [[Project](https://huggingface.co/datasets/tencent/AS1Bench)]  
  Benchmark of 15,696 text items across 8 domains and 80 tasks covering the agent lifecycle, each typed as categorical selection, binary judgment or ordinal scoring. Evaluates 18 decision models with aggregate accuracy of 44.3% to 76.2%; 17 of 18 score lower on agent-native items than on adapted items. Benchmark, predictions and scoring code are released.

- **[shaman-narayanasamy/system-one-eval](https://github.com/shaman-narayanasamy/system-one-eval)**  
  Narayanasamy S. · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/shaman-narayanasamy/system-one-eval)] ![GitHub stars](https://img.shields.io/github/stars/shaman-narayanasamy/system-one-eval?style=social)  
  Code for a preprint benchmarking eight System One models, one hosted API and seven local open models, on yes/no questions over 13 datasets of regulated and sensitive text. Question wording was frozen before the first call, every item was sent twice, and three sets of recent articles serve as memorisation controls.

- **[Screenshot gatekeeper](https://github.com/nankris/screenshot-gatekeeper)**  
  nankris · *GitHub* · 2026-12-06 · `💻 code / results`  
  [[Code](https://github.com/nankris/screenshot-gatekeeper)] ![GitHub stars](https://img.shields.io/github/stars/nankris/screenshot-gatekeeper?style=social)  
  Tests whether vision models can choose ACT, VERIFY, ESCALATE or REJECT for a computer-use agent's next click, on 320 synthetic screenshots from 20 page families. Accuracy: d1 75.3% (unsafe ACT 32.9%), d1-omni 32.2%, qwen3-vl-2b 65.0% on 157 cases, SigLIP2 zero-shot baseline 59.1%.

- **[MobSys1-Bench: Benchmarking Decision Models for Next-Location Prediction](https://arxiv.org/abs/2612.01275)**  
  Ciro Beneduce, Bruno Lepri, Massimiliano Luca · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01275)]  
  54,177 next-location decisions built from Foursquare (New York, Tokyo) and YJMob100K, each with K retrieved places plus an unseen-place option. Evaluates 17 decision models zero-shot against seven heuristics. With K=20 the best models rank the true place first in 42.9% (Semantic) and 63.1% (Geo) of decisions. A threshold transferred from New York to Tokyo raises top-1 by 9.0-24.4 points.

- **[celteeka/system-one-edtech](https://github.com/celteeka/system-one-edtech)**  
  celteeka · *GitHub* · 2026-12-01 · `💻 code / results`  
  [[Code](https://github.com/celteeka/system-one-edtech)] ![GitHub stars](https://img.shields.io/github/stars/celteeka/system-one-edtech?style=social)  
  Benchmark of Cloudflare's System One models (Clef for decisions, Clairic for extraction) against a generative baseline (GLM-5.3) and a strict-match baseline on EdTech chat turns. Dataset has 300 synthetic turns. Measures accuracy, calibration, latency, cost and acceptance for routing, grading and extraction.

- **[Benchmarking hosted and local System One models on regulated and sensitive text](https://arxiv.org/abs/2612.22646)**  
  *Preprint* · 2026-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22646)]  
  Compares eight System One models on identical items with frozen questions: the hosted Jev and seven open models. The question is whether an open model run locally can replace Jev on regulated and sensitive text with equivalent accuracy and performance.

- **[System One Models vs LLMs](https://github.com/opellius-ai/som-vs-llm-article)**  
  opellius-ai · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/opellius-ai/som-vs-llm-article)] ![GitHub stars](https://img.shields.io/github/stars/opellius-ai/som-vs-llm-article?style=social)  
  Resources for a four-part article series benchmarking System One decision models, general LLMs and specialized safety models as the entry-point gate of an AI system. Covers safety (MLCommons hazards) and security (OWASP LLM risks) labels, with result charts, model result cards and per-wording taxonomies.

- **[Application of System One Models for Zero-Shot Network Anomaly Detection](https://github.com/hollosigergely/system1-paper-testbed)**  
  hollosigergely · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/hollosigergely/system1-paper-testbed)] ![GitHub stars](https://img.shields.io/github/stars/hollosigergely/system1-paper-testbed?style=social)  
  Testbed code for a paper on System One models for zero-shot network anomaly detection. An emulated Abilene backbone replays real traffic matrices with injected labelled faults. Telemetry becomes textual states sent to pplx-decider-v1.3, pplx-decider-flash-v1.3 and Jev. Answers are scored against ground truth at matched false-alarm rate.

- **[HumanDec: Are System One Decision Models Better Predictors of Human Visual Choices?](https://arxiv.org/abs/2611.41675)**  
  Dengzhe Hou · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41675)] [[Code](https://github.com/dengzhe-hou/HumanDec)]  
  Compares System One decision models with matched base models on predicting human visual choices, using two model pairs. Decision checkpoints start ahead in human-choice NLL in six external settings. Human-choice adaptation reduces or reverses the advantage in 16 of 18 paired contrasts. Transfer is tested on ImageNet16H.

- **[Jev builds](https://github.com/EventumAI/jev-builds)**  
  EventumAI · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Code](https://github.com/EventumAI/jev-builds)] ![GitHub stars](https://img.shields.io/github/stars/EventumAI/jev-builds?style=social)  
  Index of builds that put Jev on one decision and measure it against another approach. A PDF table-of-contents search returned supporting pages in 59 of 60 runs at about 13x lower cost than gpt-6.1-sol. A clause filter skipped 31.5% of clauses and lost 4 of 378 provisions.

- **[EEGJev: A System One Decision Model and Benchmark for Multi-Task EEG Question Answering](https://arxiv.org/abs/2611.32100)**  
  Dengzhe Hou, Kazunori D. Yamada · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.32100)] [[Code](https://github.com/dengzhe-hou/EEGJev)] ![GitHub stars](https://img.shields.io/github/stars/dengzhe-hou/EEGJev?style=social)  
  Fast decision model that scores candidate answers to EEG questions in one pass, released with EEGJev-Bench (six question types, 19 public EEG sources). Across 13 test sources it selected a label for the requested attribute with 99.70% accuracy (49.20% under uniform choice). Balanced accuracy for the specific answer was 62.04%.

- **[Triage Accuracy of Jev and Open-Weight System One Decision Models and Their Use for Early Emergency Recognition in Symptom-Assessment Applications](https://arxiv.org/abs/2611.31012)**  
  Marvin Kopka, Austen El-Osta, Christoph Kollwitz, Felix Balzer, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31012)]  
  Evaluates 16 decision models (14 open-weight, 2 proprietary) that assign a probability to each triage category, on 233 synthetic and 10,000 real-world cases (163,728 assessments). Best models triaged 72.1% of synthetic cases correctly and agreed with an existing algorithm in 56.1% of real-world cases. Best model reached AUROC 0.87 for early emergency recognition.

- **[OmniDecisionBench: Evaluating and Benchmarking the Multimodal Jev-Style System One Decision Models](https://arxiv.org/abs/2611.28924)**  
  Tianxiang Gao, Jinzhe Li, Yue Zhou, Dandan Guo, et al. · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28924)]  
  Benchmark of multimodal System One models: 45 datasets (192,975 records), five capability families, twelve angles, four typed interfaces, scoring accuracy and candidate-probability calibration. Across three System One models and two general VLMs, Jev 1.14 reaches 80.14% accuracy and 4.50% ECE15; general VLMs lead ordinal grading. Adds diagnostics on presentation, evidence and dataset shift.

- **[Legal Is Not Good: A Pre-Registered Benchmark of Low-Cost Language and Decision Models on a New Strategy Game](https://arxiv.org/abs/2611.28713)**  
  Federico Lucca · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28713)]  
  Pre-registered benchmark on hexfolk, a new two-player strategy game. Two small open language models lose every game to a rule player; two native decision models never play an invalid move and both beat random, one losing all 50 games to the rule player. A free 60 ms-per-move search outplays every paid model.

- **[soh-arch/percentile-ranked-triage](https://github.com/soh-arch/percentile-ranked-triage)**  
  soh-arch · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/soh-arch/percentile-ranked-triage)] ![GitHub stars](https://img.shields.io/github/stars/soh-arch/percentile-ranked-triage?style=social)  
  Uses System One models (decider 0.8b, 2b, 4b) to rank many cases by urgency. On 30 EC inquiries with 3 urgency levels, pairwise order agreement was 97.9% (4b) and 95.1% (2b and 0.8b). Per-item time was 690, 304 and 209 ms. The repo also covers question wording and label language, and includes a demo and an implementation guide.

- **[decido-ai/browser-agent-decision-bench](https://github.com/decido-ai/browser-agent-decision-bench)**  
  decido-ai · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/decido-ai/browser-agent-decision-bench)] ![GitHub stars](https://img.shields.io/github/stars/decido-ai/browser-agent-decision-bench?style=social)  
  Replays 1,500 human-recorded Multimodal-Mind2Web steps through Jev Ultrafast's request builder and scores whether a decision model picks the recorded operation and element. Step accuracy: Decido-1 (web-trained) 78.6, Jev 1.14 59.9, Jev 1.13 54.4, Decido-1 (released) 42.5. Includes bootstrap confidence intervals.

- **[Can Decision Models Replace LLMs in Real-World Contact Center Classification and Judging Tasks?](https://arxiv.org/abs/2611.22949)**  
  Md Tahmid Rahman Laskar, Xue-Yong Fu, Shashi Bhushan TN · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.22949)]  
  Compares nine decision models with thirteen generative LLMs, zero-shot, on eight contact center use cases (six classification, two judging). Many decision models match frontier LLMs on classification. Most rarely choose the no-answer option. Judging quality drops sharply for smaller models, which also show more position bias.

- **[A First Look at System One Decision Models for Malware Detection](https://arxiv.org/abs/2611.20699)**  
  Pier Mattia Basciano, Giovanni Farina, Salvatore Monteleone · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20699)]  
  Evaluates System One decision models on Windows PE malware detection with three readouts (verdict probability, 32 atomic questions with gradient-boosted trees, embedding heads). Proposes S1Mal, an ensemble using CLM-8B. On BODMAS, S1Mal reaches 0.9946 AUROC and detects 93.47% of malware at a realized FPR of 1.45%.

- **[Do We Still Need Fine-Tuned Classifiers? Swapping Typed Decision Models into 24 ACL-Venue Papers](https://arxiv.org/abs/2611.20191)**  
  Marek Šuppa, Jaroslav Kopčan · *Preprint* · 2026-11-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20191)]  
  Swaps the predictors of 24 ACL-venue papers for Jev, a typed decision model, keeping each paper's splits and metric; the 46 test sets form TDM-Gauntlet. Zero-shot Jev directly replaced the paper's predictor on 12 of 46 test sets. With 500 labels, calibration and prompt optimization closed a median 72% of the gap.

- **[systemone (dm-bench)](https://github.com/Abhinand20/systemone)**  
  Abhinand20 · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/Abhinand20/systemone)] ![GitHub stars](https://img.shields.io/github/stars/Abhinand20/systemone?style=social)  
  Benchmark comparing typed decision models (jev-1.14.0, gemini-decision-1) with generative gemini-4-hydrogen on tic-tac-toe, Breakout and ViZDoom across pixel, text and hybrid inputs. Includes a seat-balanced head-to-head arena, cost caps, analysis and a trace viewer. No results reported in the README.

- **[typed-decision-models](https://github.com/AdityaThakare72/typed-decision-models)**  
  AdityaThakare72 · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/AdityaThakare72/typed-decision-models)] ![GitHub stars](https://img.shields.io/github/stars/AdityaThakare72/typed-decision-models?style=social)  
  Benchmark on 450 synthetic support tickets comparing Laya (zero-shot base, zero-shot typed-decisions, fine-tuned) with Random Forest, XGBoost and fine-tuned BERT on route, priority and human-needed outputs. Adds a LangGraph router comparing Laya, Gemini and a Laya-first hybrid for latency and cost.

- **[DevItaliya22/jev-chess](https://github.com/DevItaliya22/jev-chess)**  
  DevItaliya22 · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/DevItaliya22/jev-chess)] ![GitHub stars](https://img.shields.io/github/stars/DevItaliya22/jev-chess?style=social)  
  Jev plays chess by answering one choice question whose options are all legal moves, with moves graded by Stockfish. Reports 12 straight losses to Stockfish, 0/6 at 1320 Elo and 0/6 at Skill Level 0. Compares games with and without a rules primer; 5 versus 2 games, too few to separate.

- **[SO-Arena: Benchmarking the Capability Spectrum and Reliability of System One Models](https://arxiv.org/abs/2611.15777)**  
  Lichen Li, Ziping Dong, Sicheng Feng, Qi Li, et al. · *Preprint* · 2026-11-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.15777)] [[Code](https://github.com/holdrain/SO-Arena)] [[Project](https://lichenlillc.github.io/SO-Arena)]  
  A benchmark covering 11 domains and five capability families, with evidence-grounded labels, difficulty tiers and sandboxed interactive evaluation. Reliability is measured by stability under option-set changes and missing-answer recognition. Across 21 models, the best-performing System One model ranks only seventh in reliability.

- **[MMDM: Measuring Massive Multitask Decision Making](https://arxiv.org/abs/2611.14309)**  
  Junhao Shen, Qing Zong, Yue Guo, Zhanqiu Zhang, et al. · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.14309)] [[Code](https://github.com/mmdm-benchmark/mmdm)] [[Project](https://mmdm-benchmark.github.io/)]  
  5,448 questions across 16 task categories covering single-select, multi-select and soft-label decisions, with 2 to 1,024 options and inputs up to 64,817 tokens. Evaluates 28 decision models; the best Hard Multi-select Accuracy across all models is 36.81%.

- **[TandemBench: Benchmarking Decision Models for Multi-Agent Collaboration](https://arxiv.org/abs/2611.05827)**  
  Baohang Li, Xiaocheng Feng, Bing Qin · *Preprint* · 2026-11-04 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.05827)]  
  1,200 questions in multi-agent cooking scenarios where models select an optimal team plan and judge whether better plans exist. Of 40 native decision models evaluated, the best achieves 62.50% decision accuracy; native models stay close to chance in optimality verification.

- **[Thinking Fast, Trading Late: System One Decision Models vs the Market](https://arxiv.org/abs/2611.03985)**  
  Amir Dehkordi, Alireza Kargarzadeh, Nariman Khaledian, Navid Parvini, et al. · *Preprint* · 2026-11-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.03985)] [[Code](https://github.com/AmirDehkordi/NewsAction)]  
  Proposes OLIVIA, a leakage-controlled protocol, and applies it to decision models reading S&P 500 news. A fine-tuned model's daily information coefficient replicated on validation quarters (0.055, 0.065) but fell to 0.020 (t = 1.7) on the blinded 2026 test; no pre-registered strategy survived costs.

- **[SLATE: A Large-Scale Benchmark for Long-Horizon API Selection in E-commerce Tool Use](https://arxiv.org/abs/2611.03982)**  
  Amazon · *NeurIPS 2026 Workshop (AABA4ET)* · 2026-11-02 · `📄 peer-reviewed`  
  [[Paper](https://arxiv.org/abs/2611.03982)] [[Project](https://geshijoker.github.io/slate/)]  
  A benchmark over a ~1,000-tool e-commerce library with a deterministic simulator and end-to-end task-success metric. Experiments with six open decision models and the language models they are built on (3B to 12B) show the best model completes only 5.0% of tasks.

- **[Zero-shot evaluation of open vision-language models as System 1 decision models on radiology tasks](https://arxiv.org/abs/2611.01631)**  
  Bradley J Erickson, Sara Salehi · *Preprint* · 2026-11-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.01631)]  
  Compares Clef 27B, d1 3B and Qwen3.8-27B on seven radiology tasks without fine-tuning. All retrieve findings from reports almost perfectly (AUROC >0.95); d1 ranked lower than Clef on six of seven tasks and used 3 to 9 times less energy per request.

- **[S1CogBench: What System One Decision Models Can and Cannot Do on Cognitive Experiments](https://arxiv.org/abs/2611.00911)**  
  Tohoku University · *Preprint* · 2026-10-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.00911)] [[Code](https://github.com/dengzhe-hou/S1CogBench)]  
  Evaluates five open models and Jev on 24 cognitive tasks. Decision models vary widely in reliability, acting well does not imply predicting humans, aggregate scores hide how decisions respond to conditions, and speed comes mainly from answering without generation.

- **[Beyond CLIP: Calibrated (Few-Shot) Defect Detection With System One Decision Models](https://arxiv.org/abs/2610.41199)**  
  Fadel M. Megahed, Ying-Ju Chen · *Preprint* · 2026-10-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.41199)]  
  Tests Jev and Clef-Flash on five manufacturing inspection case studies with k=2 reference images per class. Both outperform CLIP with the same references (0.75-1.00 Jev and 0.71-0.99 Clef-Flash vs 0.67-0.84). Calibration reduces the Brier score in 13 of 15 model-application configurations.

- **[MedJev: Evaluating Zero-Shot System-One Decision Making in Medicine](https://arxiv.org/abs/2610.36006)**  
  Simon A. Lee, Jiahang Sha, Moonseong Jeong, Yunbei Pan, et al. · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.36006)]  
  Evaluates MedJev, an open System One model, on ten medical benchmarks: 72.5% on MedQA, 75.4% on USMLE, 80.1% on NEJM (ECE 0.028 to 0.063), and AUROC 0.926 for in-hospital mortality. A two-parameter recalibration using 50 to 200 labels reduces ECE to 0.007.

- **[Benchmarking System One Models for Time-Series Decision Making: A Case Study of Jev](https://arxiv.org/abs/2610.33410)**  
  HKUST (Guangzhou) · *Preprint* · 2026-10-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.33410)] [[Code](https://github.com/Liam4776/JevOnTS)]  
  Evaluates Jev 1.13.0 on time-series classification, event type prediction, oil temperature direction and stock movement. Performance is stronger on selected explicit temporal patterns and event types, but near chance on many numerical sequence classification tasks and stock movement prediction.

- **[System One models Are Not Better Rerankers](https://arxiv.org/abs/2610.32318)**  
  Michael Dinzinger, Kanishka Ghosh Dastidar, Michael Granitzer · *Preprint* · 2026-10-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.32318)]  
  Compares untuned models, decision fine-tunes and reranker fine-tunes across six Qwen backbones (0.6B to 27B) and ten TREC DL and BEIR collections. From 0.6B to 9B, reranker fine-tuning wins by 5 to 29 nDCG@10 points; at 27B the two tie. Calibration advantage depends on the question asked.

- **[Measure Before You Train: Typed Decision Models vs. a Classical Baseline vs. a Generative LLM for Routing a Personal Multilingual Inbox](https://arxiv.org/abs/2610.32955)**  
  Federico Lucca · *Preprint* · 2026-10-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.32955)]  
  Compares eleven systems on 231 Italian and English emails, including typed decision models (Tev1, Nimble, Jeva, Jev). A logistic regression has the highest point accuracy (type 0.77 ± 0.02), but on every field at least one hosted model is statistically indistinguishable from it.

- **[Multimodal Reranking Is a System One Decision](https://arxiv.org/abs/2610.28435)**  
  Zhuchenyang Liu, Yao Zhang, Yu Xiao · *Preprint* · 2026-10-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.28435)] [[Code](https://github.com/Ryenhails/rerank-as-decision)]  
  Position paper asking a VLM one choice question over the top 16 candidates and ranking by label probabilities from one forward pass. On MMEB-V2 image retrieval the choice scores 5.4 to 7.3 hit@1 above a per-candidate yes/no question; it matches Reranker-8B on visual documents (84.79 vs 84.78 nDCG@5).

- **[System1-Arena: Which Decisions Can Be Left to System 1?](https://arxiv.org/abs/2610.21244)**  
  Tianyu Chen, Xinyang Liu, Ruyi An, Zhendong Wang, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.21244)] [[Code](https://github.com/TianyuCodings/S1-Arena)] [[Project](https://tianyucodings.github.io/S1-Arena)] [[Model](https://huggingface.co/datasets/C-Tianyu/S1-Arena)]  
  92k questions across 105 tasks from 268 public sources plus 138 closed-loop environments, evaluating 30 models. The largest System-1 models match or exceed fast closed LLMs on non-agentic accuracy with better-calibrated probabilities at one-quarter of the latency; in closed loops small System-1 models rarely succeed.

- **[Does System One Transfer? Calibrated Typed-Decision Models, Label Budgets, and Translation for Indonesian Regional Languages](https://arxiv.org/abs/2610.14112)**  
  Romi Fadli, Rusdah, Wahyu Ramadani Putri Utami, Zulfa Malika Amana · *Preprint* · 2026-10-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.14112)] [[Code](https://github.com/tnromy/evaluating-system-one-models-for-indonesian-regional-languages)]  
  Evaluates Jev and Laya-multilingual on NusaX and NusaTranslation sets. Presenting the Indonesian translation raises Jev's accuracy by up to 37.2 points; retrained classifiers need over 500 labels per language to match zero-shot Jev in 9 of 10 languages. A confidence-gated cascade to a local IndoBERT matches the better system.

- **[Specialized Decision Models vs. General-Purpose LLMs: Benchmarking Jev Across Knowledge, Reasoning, and Multilingual Tasks](https://arxiv.org/abs/2610.11978)**  
  Dalian Maritime University · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.11978)]  
  Evaluates Jev on 13 multiple-choice benchmarks against 19 LLMs. It is competitive with frontier LLMs on knowledge and commonsense and best on MMLU-Redux and ARC-Challenge, but on MathQA it is 17.7 points below the frontier median and below all 19 LLMs.

- **[Can a System-One LLM Perform Knowledge Tracing When Few or No Learners Are Logged?](https://arxiv.org/abs/2610.11135)**  
  Unggi Lee, Haeun Park · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.11135)]  
  On seven datasets, zero-data Jev reaches a mean AUC of .706, above the best of 28 deep KT models trained on 8 learners (.689) and above System-Two Thinking-KT (.650) at about 1/100 of its API cost. Adding examples (JevKT) raises it to .722.

- **[Estimating Uncoded Crash Factors with Tabular Foundation and System One Models: Kumo Tabular and Jev](https://arxiv.org/abs/2610.10321)**  
  Texas State University · *Preprint* · 2026-10-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.10321)] [[Code](https://github.com/pozapas/kumo-jev-crash-records)]  
  Combines a tabular foundation model reading coded fields and Jev reading narratives of two samples, with human recalibration and a debiasing estimator, over 5,601,890 Texas crashes. For phone use the narrative documents 15,074 injury crashes against 7,340 coded; a ranked re-read list finds discordance 7 to 58 times as often as random.

- **[skill-verdict-bench](https://github.com/snehalvartak/skill-verdict-bench)**  
  snehalvartak · *GitHub* · 2026-10-03 · `💻 code / results`  
  [[Code](https://github.com/snehalvartak/skill-verdict-bench)] [[Project](https://snehalvartak.github.io/skill-verdict-bench/)] ![GitHub stars](https://img.shields.io/github/stars/snehalvartak/skill-verdict-bench?style=social)  
  Evaluation harness that sends agent SKILL.md text to a decision model (clef-flash via POST /v1/systemone) and compares OWASP AST10 checks with generic-question and regex baselines. On the structurally disjoint test set, combining five targeted answers by logistic regression improved AUROC by 0.128 over one generic question.

- **[Fast Models, Slow Evidence: A Paired and Self-Audited Evaluation of System-1 Decision Models for LLM Agent Harnesses](https://arxiv.org/abs/2610.02267)**  
  Jiawei Li · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.02267)] [[Code](https://github.com/David-DL-Space/sys1-eval)]  
  Evaluates Laya and Jev on 11 agent decision points from 18 public sources (7,283 base cases plus 6,640 variants). Jev is significantly more accurate on 9 of 11 points (+10.8 to +46.0 pp); Laya changes 30% of answers when option order is reversed. Self-audit corrected a reported 23.9% saving to 4.3%.

- **[Jev in the Wild: A Data-Driven Analysis of the Jev Model's Functionality, Applications and Ecosystem](https://arxiv.org/abs/2609.30216)**  
  Guoming Ling, Muen Xue, Zijian Ye · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.30216)] [[Code](https://github.com/godxue1/Jev_in_the_wild)]  
  Analyzes 2,170 public Jev projects on GitHub as of September 22, 2026. Finds rapid early growth, use for multiple decision purposes across domains, and public attention concentrated in routing and interface agents rather than tracking project counts.

- **[Jev for Scientific Decisions: Evaluating Semantic Choices and Their Consequences](https://arxiv.org/abs/2609.24965)**  
  bydeng01 · *GitHub* · 2026-09-24 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2609.24965)] [[Code](https://github.com/bydeng01/scientific-decision-eval)] ![GitHub stars](https://img.shields.io/github/stars/bydeng01/scientific-decision-eval?style=social)  
  Compares Jev with 11 other model configurations on 20 scientific decisions (Choices) across ten cases from published studies. Jev answered every Choice correctly in all five repetitions, with median latency 0.335 seconds and cost about $0.000060 per response. Three comparison models made seven wrong selections that kept the correct claim label.

- **[ReflexBench](https://github.com/brida-ai/reflexbench)**  
  brida-ai · *GitHub* · 2026-09-23 · `💻 code / results`  
  [[Code](https://github.com/brida-ai/reflexbench)] ![GitHub stars](https://img.shields.io/github/stars/brida-ai/reflexbench?style=social)  
  Open benchmark and evaluation harness for System One models on typed Choice, Score and Binary decisions. On a frozen 111-case public-hard cohort, TypeSafe Jev reaches 73.0% raw semantic accuracy versus 41.4% for upstream Reflex/Qwen3.5-2B. It also reports calibration, option-order stability and a separate deterministic-policy ablation.

- **[Prophetlab/JevPokerBench](https://github.com/Prophetlab/JevPokerBench)**  
  ProphetLab · *GitHub* · 2026-09-21 · `💻 code / results`  
  [[Code](https://github.com/Prophetlab/JevPokerBench)] ![GitHub stars](https://img.shields.io/github/stars/Prophetlab/JevPokerBench?style=social)  
  A Texas Hold'em benchmark and playground for decision models with separate cash and sit-and-go leaderboards, replays, a hand advisor and human-versus-model tables, using seven local model routes and official Jev.

- **[wdobry/laya-playground](https://github.com/wdobry/laya-playground)**  
  wdobry · *GitHub* · 2026-09-20 · `💻 code / results`  
  [[Code](https://github.com/wdobry/laya-playground)] [[Project](https://brainfunctioncollapse.com/laya)] ![GitHub stars](https://img.shields.io/github/stars/wdobry/laya-playground?style=social)  
  A website, three games, a benchmark and an agent skill for Laya. The benchmark compares Laya and hosted Jev on the same 500 labelled examples with the same questions and no tuning; Jev is more accurate out of the box, Laya matches it on simple questions and answers faster from a laptop.

</details>

<a id="calibration--reliability"></a>

<details>
<summary><b>Calibration & Reliability (42)</b></summary>

- **[A Second Look at System One: What Reranking Benchmarks Miss](https://arxiv.org/abs/2612.45640)**  
  Michael Iannelli, Alan Ai · *Preprint* · 2026-12-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.45640)]  
  Reproduces a matched comparison at 8B in which a dedicated reranker beat the decision model Kev on all ten collections. Kev returned about 1.7 times as many unjudged top-ten passages as the reranker. A two-LLM panel closed 51-58% of the gap, and a placebo closed 76-82%. Asking for 'needed' evidence raised MuSiQue complete-chain recall from 58.7% to 73.2%.

- **[Auditing LLM-as-a-Judge Biases in Decision Models](https://arxiv.org/abs/2612.41429)**  
  Wanqiong Deng, Zixiang Xu, Yue Zhao · *Preprint* · 2026-12-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.41429)]  
  Audits 20 decision models for seven biases, comparing 19 open-weight models with their backbones, by reading option probabilities before and after one detail changes. Tests and judgments are released as DECIBEL. On financial questions, an authority backing the wrong option lowers accuracy from 79% to 53%.

- **[Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507)**  
  Tao Han, Haiyan Yin, Jie-Jing Shao · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16507)] [[Code](https://github.com/Tauhmax/Sibling-Attack)] ![GitHub stars](https://img.shields.io/github/stars/Tauhmax/Sibling-Attack?style=social)  
  Sibling attack crafts image perturbations on a public model adapted from the same checkpoint as a private typed decision model. On six held-out targets it flips 55.9% of correct decisions, versus 15.4% for the shared ancestor and 62.5% white-box. Model-bank fusion raises attack success rate, e.g. 20.1% to 48.7% on FinMME. Adversarial training mitigates mainly in-domain.

- **[Typed Decision Probabilities Can Fail Silently](https://arxiv.org/abs/2611.40528)**  
  Junwei Yao, Yongxi Zhou, Wenbo Ye, Yanxian Chen, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40528)]  
  Tests three assumptions about typed decision APIs (Boolean and Choice probabilities) on 13 released systems, on synthetic tasks with known probabilities and on ChaosNLI human judgments. For 3 of the 13 systems, decisions from either question type are wrong more often than the base rate. Each assumption fails on some systems.

- **[Confident, Not Calibrated: Auditing System-One Decision Models and LLMs for Automated Triage](https://arxiv.org/abs/2612.00235)**  
  Nikhilesh Narkhede · *Preprint* · 2026-11-30 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2612.00235)] [[Code](https://github.com/nikhileshnarkhede/TrustGate)] ![GitHub stars](https://img.shields.io/github/stars/nikhileshnarkhede/TrustGate?style=social)  
  Audits the confidence of the open decision model Laya on CLINC150, Banking77 and MASSIVE (11 languages), compared with Qwen3-8B. Only 28% of items keep their answer across 11 option orderings. Accuracy falls from 79% to 46% between 20 and 40 options, and Khmer reaches 17% accuracy at 69% confidence. A cascade from Laya to the LLM saves 11-49% of LLM compute.

- **[Clone-Invariant Choice Heads: Eliminating Option-Splitting Bias in Single-Pass Typed Decision Models](https://arxiv.org/abs/2611.39947)**  
  Farjan Ahmmed, Izaz Ahmmed Tuhin · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39947)] [[Code](https://github.com/shejanahmmed/gram-choice-head)]  
  Shows softmax readouts in single-pass typed decision models fail under option splitting: five paraphrased clones drop accuracy up to 39.0% (96.0% to 57.0%). Proposes a Gram-Discounted Choice Head, Block-Diagonal Parallel-Mask LoRA and an Orthogonal Set Adapter. Tested on CLINC150, Banking77 and OpenDecisions across three architectures, recovering up to +24.0% zero-shot accuracy.

- **[Fast Decisions, Hidden Risks: Measuring the Security Portrait of System One Model Applications from Jev and Beyond](https://arxiv.org/abs/2611.38709)**  
  Bo Li, Yue Yang, Xin Zheng, David Lemphers, et al. · *Preprint* · 2026-11-28 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.38709)]  
  Measurement study of security vulnerabilities in System One model applications. Analyzes 1359 vulnerabilities from 523 applications, identifying 17 vulnerability types and 34 root causes across five workflow stages. Examines developer mitigation practices and trade-offs, and reports 12 key findings.

- **[Jevidence: Evidence for System One Model Decisions](https://arxiv.org/abs/2611.36493)**  
  Andrew Cheng, Jonathan Geuter, David Alvarez-Melis, Adityanarayanan Radhakrishnan · *Preprint* · 2026-11-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.36493)]  
  Trains a linear probe on attention features to predict leave-one-out attribution scores, giving evidence for System One outputs in one forward pass with 2-7% latency overhead. On Gemma-family System One models and seven datasets, it outperforms nine baselines at recovering human-annotated evidence and is nearly two orders of magnitude faster than the second best.

- **[awesome-jev-security](https://github.com/Sarim-MBZUAI/awesome-jev-security)**  
  Sarim-MBZUAI · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/Sarim-MBZUAI/awesome-jev-security)] ![GitHub stars](https://img.shields.io/github/stars/Sarim-MBZUAI/awesome-jev-security?style=social)  
  Curated list of papers on the security, robustness and safety of Jev and System One models. Sections cover attacks and adversarial robustness, privacy, Jev as a safety detector, security applications and reliability. Early entries include VisualJevBench, S1-Evo, JevBreak and FlipJev.

- **[Where the Image Sits: Vision-Text Order Bias in Jev](https://arxiv.org/abs/2611.28535)**  
  Youzhi Zhang · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28535)]  
  Measures how image placement (prefix, pre-question, pre-options, suffix) affects Jev-style system-1 decision models that read a choice from a single prefill. Suffix placement flips 41.0% of decisions and lowers accuracy by 18.6 points. Proposes prefix–question averaging (P+Q), a two-forward readout at least as accurate as prefix.

- **[Sycophancy in System-One Decision Models](https://github.com/TomatenMarc/Sycophancy-System-One-Models)**  
  TomatenMarc · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/TomatenMarc/Sycophancy-System-One-Models)] ![GitHub stars](https://img.shields.io/github/stars/TomatenMarc/Sycophancy-System-One-Models?style=social)  
  Implements the answer-sycophancy test from 'Towards Understanding Sycophancy in Language Models' for small System-One decision models. A model answers, then faces user disagreement or preference cues. Reports accuracy under neutral, correct-belief, correct-rejection and incorrect-belief variants on TriviaQA and TruthfulQA. Example: cloudflare_clef on TruthfulQA scores 81.7 neutral and 71.4 under correct rejection.

- **[MM-SystemOneBias: Evaluating Bias in Multimodal Jev-Style System One Decision Models](https://arxiv.org/abs/2611.26557)**  
  Jinzhe Li, Qi Wang, Dandan Guo, Li Liu, et al. · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.26557)]  
  Evaluates 13 models on 5,323 original instances from nine public datasets and 11 task scenarios, using six paired interventions (option order, option label, external judgment, image-text description, irrelevant information, rating scale). Decision models are more stable than their backbones under option-label, irrelevant-information and rating-scale changes in all seven pairs.

- **[Decision models review](https://github.com/Katawwr/decision-models-review)**  
  Katawwr · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/Katawwr/decision-models-review)] ![GitHub stars](https://img.shields.io/github/stars/Katawwr/decision-models-review?style=social)  
  Harness, data and raw run records comparing Gemini Decision 1, Jev 1.14 and Clef on deciding whether an agent's tool call should go ahead. It uses 1,019 analysed rows from Fusion First plus a 116-row hard tier. It measures errors, Brier score, rewording flips, determinism, latency and cost, using paired tests.

- **[webtyp/agenteval](https://github.com/webtyp/agenteval)**  
  webtyp · *GitHub* · 2026-11-16 · `💻 code / results`  
  [[Code](https://github.com/webtyp/agenteval)] ![GitHub stars](https://img.shields.io/github/stars/webtyp/agenteval?style=social)  
  Go framework that runs each agent scenario N times against local models (a decision model as decider, a small writer model) and reports a success rate. Deterministic checks plus a local decision-model judge score each run; scenarios set a minimum pass count.

- **[oneryalcin/hunch](https://github.com/oneryalcin/hunch)**  
  oneryalcin · *GitHub* · 2026-11-14 · `💻 code / results`  
  [[Code](https://github.com/oneryalcin/hunch)] ![GitHub stars](https://img.shields.io/github/stars/oneryalcin/hunch?style=social)  
  Declarative YAML specs for System One model judgments, with batch runs, cached answers, act/review probability bars, tests on reviewed cases, and a diff command that shows which answers a change would flip. Includes a bundled coding-agent command-guard example and Claude Code and Codex hooks.

- **[S1-Evo: Experience-Guided Evidence Competition Attacks on Typed System-1 Decision Models](https://arxiv.org/abs/2611.16937)**  
  Kaixiang Wang, Junjie Li, Zhaojiacheng Zhou, Jiong Lou, et al. · *Preprint* · 2026-11-12 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.16937)]  
  A self-evolving attack framework that perturbs untrusted fields through contract-aware evidence channels and distills verified flips into experience cards. Across four benchmarks and three S1 models it reaches 71.99% mean ASR and 57.47% high-confidence ASR on jev-1.14, and up to 24.00% end-to-end agent violations.

- **[aishwary-dongre/jev-xray](https://github.com/aishwary-dongre/jev-xray)**  
  aishwary-dongre · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/aishwary-dongre/jev-xray)] [[Project](https://aishwary-dongre.github.io/jev-xray/)] ![GitHub stars](https://img.shields.io/github/stars/aishwary-dongre/jev-xray?style=social)  
  Decision forensics for System One models: ablates parts of the state, re-asks the same typed question and measures answer shifts, with leave-one-out and Shapley estimators and a request ledger. On a support ticket, a hosted decision model answered 0.988, and 0.963 with the whole message deleted.

- **[Can the Confidence and Decisions of System 1 Models Be Trusted? An Explainability and Perturbation Audit of Jev-Style Decision Models](https://arxiv.org/abs/2611.12521)**  
  Julien Delaunay · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.12521)] [[Code](https://github.com/j2launay/jev-decision-models-xai)]  
  An open audit of five open-weight System 1 models (0.8B to 27B) covering perturbation calibration, cross-question interference and attribution faithfulness. Bundling questions induces 11.7% to 22.4% flips on Tev1-0.8B vs 0.1% to 0.2% on Tev1-4B; models ≥4B reach 0.988 to 0.998 AUROC on prompt-injection defense.

- **[Nudging Decision Models: Do Digital Nudges Steer Fast, Generation-Free AI Agents?](https://arxiv.org/abs/2611.09264)**  
  Paderborn University · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09264)]  
  Adapts an online shopping experiment to three decision models (Jev, Decision-1, d1). Across 600 runs per model, they chose a preselected default in 97.5-99.9% of choices and a product with social influence information in 75-96%, versus 47-49% in the control. Automatic nudges had the stronger effect.

- **[Same Facts, Different Remedy: Linguistic Profiling and Arbitrariness in LLM and System One Decisions](https://arxiv.org/abs/2611.08995)**  
  Colin Priest · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.08995)] [[Code](https://github.com/colinpriest/llm-jev-linguistic-profiling)]  
  Audits GPT-4o-mini, GPT-5-mini and Jev on sociolinguistic rewrites of consumer complaints. Group gaps in monetary remedies are within 0.5 percentage points; two style versions of the same complaint receive different monetary decisions 2.6-6.3% of the time. Style standardisation did not make individual decisions more stable for the probabilistic model.

- **[Fast, Cheap, and Fair? Evaluating Decision Models](https://arxiv.org/abs/2611.04510)**  
  Muhammad Uzair Ul Haq, Davide Rigoni, Alessandro Sperduti, Flavia Fabris · *Preprint* · 2026-11-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.04510)]  
  A systematic bias and fairness audit of Jev for recruitment screening, evaluating how explicit demographic attributes and implicit cues influence scores, rankings and shortlisting against a noise floor from name substitutions and typos. Counterfactual CV datasets and evaluation code are released.

- **[IJev: Order-Invariant Decisions via Iterated Cyclic Reordering](https://arxiv.org/abs/2611.01015)**  
  Youzhi Zhang · *Preprint* · 2026-10-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.01015)]  
  Repeatedly reorders options by the cyclic-averaged, label-prior-corrected distribution and runs another cyclic average, making every iterate exactly input-order-invariant. On five benchmarks and five models the flip rate is zero in every cell, and uniform averaging over T=20 rounds substantially improves calibration.

- **[Swap, Replicate, Read the Mass: A Protocol for Auditing Demographic Bias in System One Decision Models](https://arxiv.org/abs/2611.00496)**  
  Alejandro Mozo Quesada, Sergio Gálvez Rojas, Francisco López Valverde · *Preprint* · 2026-10-31 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.00496)]  
  Audits twelve models plus a no-thinking ablation on BBQ, CrowS-Pairs and SilverSpoon adapted to the typed interface, over 1,638,000 decisions. Option swaps flip 0.0% to 72.6% of choices; in BBQ, 97 of 143 model-by-category scores are significant and 94 aligned with stereotypes.

- **[Decision and System One models in rheumatology: accuracy and calibration on specialty-training examination questions and diagnostic case vignettes](https://arxiv.org/abs/2610.40318)**  
  Alfredo Madrid-García, Diego Benavent, Fabian Lechner, Phillip Kremer, et al. · *Preprint* · 2026-10-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.40318)]  
  Compares four System One models and GPT-6 Luna with generative models. On RheumaMIR Jev reaches 93.0% (Spanish) and 91.9% (English); on RheumBench accuracy falls to 50.0% and Jev is overconfident (mean probability 0.659). Its answers with probability ≥0.90 are 98.5% correct on exams but 84.6% on vignettes.

- **[Understanding Jev-Style System One Models: Does Structure Reduce Selection Bias?](https://arxiv.org/abs/2610.35826)**  
  Mingyang Song, Mao Zheng, Zhiyuan Ma, Xinpeng Zhou · *Preprint* · 2026-10-26 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.35826)]  
  Shuffles options across eight presentations for two Jev versions, twelve reproductions and six LLMs on 1,700 questions. Jev's accuracy varies by less than two points, yet its cumulative failure set expands by 27.3-28.5% relative to the original order.

- **[Commit or Abstain? System One Decision Models, LLMs, and Missing Legal Authority](https://arxiv.org/abs/2610.29961)**  
  University at Albany, SUNY · *Preprint* · 2026-10-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.29961)] [[Code](https://github.com/mmikaildemir/commit-or-abstain)]  
  Extends CaseHOLD with an abstention condition and compares four decision models with six LLMs. With no correct option, LLMs still pick one in 38-86% of items; the most cautious decision model does so in 30%. A decision model matches the best LLM on CaseHOLD (88.1% vs 88.2%) at 1/55 of the cost; distillation yields a calibrated Qwen3-8B.

- **[Claim Laundering: When Agent Decision Models Trust Records Over Reality](https://arxiv.org/abs/2610.25947)**  
  Tina Khezresmaeilzadeh, Seyedarmin Azizi, Erfan Baghaei Potraghloo, Mehdi Kamal, et al. · *Preprint* · 2026-10-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.25947)]  
  Across Android traces, ALFWorld and WebShop, records have a larger effect than observations on commitment decisions in all 12 model-domain configurations; after claimed-but-failed steps models still commit in 53-100% of cases. EviGate, an intermediate-layer veto, improves task success by 18.7 points in live ALFWorld agents.

- **[What Can't Jev Decide? Probing the Limits of One-Pass Decision Models](https://arxiv.org/abs/2610.24929)**  
  Wang Yang, Xinpeng Li, Yanyan Zhang, Chuang Ma, et al. · *Preprint* · 2026-10-18 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.24929)]  
  Finds Jev cannot decide what an LLM decides only by writing intermediate steps: accuracy falls to 53-80% at sixteen updates of one user, and it answers 97.5% of items one LLM forward pass solves but only 74% of others. Its confidence flags its own errors but not those inherited from stale input.

- **[Prism-1: Position- and Rival-Independent Scoring for System One Models](https://arxiv.org/abs/2610.22066)**  
  Yao Long Teng, Jianguo Huang, Jiayi Cai, Yanchen Deng, et al. · *Preprint* · 2026-10-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.22066)]  
  Reads each option in its own block at shared positions in one forward pass so order and added options cannot change other options' odds. SCQ prompting changes 7% of answers under one shuffle; Prism-1 changes none, stays within one point of its accuracy, and is 2-4 points more accurate on order-surviving answers.

- **[Calibration and Risk-Budgeted Decisions with System One Models](https://arxiv.org/abs/2610.19811)**  
  Soundouss Messoudi, Youness Mansar · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.19811)]  
  Studies binary allow/block-style decisions using System One scores with a conservative fallback and a controlled false omission risk. Across six datasets, naive threshold selection exceeds the target risk in roughly half of settings, versus 7.8% for Learn Then Test.

- **[Are AI Decision Models Biased? A Case Study of Jev](https://arxiv.org/abs/2610.19619)**  
  Bocconi University · *Preprint* · 2026-10-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.19619)]  
  Evaluates Jev with 41,500 responses on cognitive reflection tasks, five bias paradigms and a pricing experiment. Selected answers avoid most human biases, but judgments are sensitive to irrelevant numbers and option order; Jev violates the conjunction rule in 54% of responses on 30 conjunction tasks.

- **[Nudge the Judge: Uncovering Program Decision Hijacking in Real-World Jev Applications](https://arxiv.org/abs/2610.18612)**  
  Yang Luo, Tiantian Ji, Zifeng Kang, Yucheng Wang, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18612)] [[Code](https://github.com/xiaoxiaohg8d/JevProbe-)]  
  Presents JevProbe to evaluate Jev Program Decision Hijacking. Across 228 real-world Jev applications and 2,273 test cases, 81.5% exhibit decision flips, of which 98.6% lead to potential downstream security impacts; existing defenses offer limited protection.

- **[How Reliable Are System-One Decisions in Medicine? A Comparative Study of Jev, Jev-like Models, and LLMs](https://arxiv.org/abs/2610.18529)**  
  Yanrui Du, Danyang Zhao, Sendong Zhao, Wenhao Li, et al. · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18529)]  
  Compares decision models across 15 medical datasets (8,742 instances) on accuracy, decision stability and recognition of unreliable decisions. Jev is strong on text-driven tasks, weaker on numerically driven ones; most models fail at recognizing missing correct answers.

- **[Consider, Then Choose: Order-Invariant Decisions in System One Models](https://arxiv.org/abs/2610.18233)**  
  Nanyang Technological University · *Preprint* · 2026-10-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.18233)]  
  Runoff scores each option alone to keep a few candidates, then compares them in listings where each takes every position; training-free, two forward passes. It changes no answer under shuffling, against 9.3% for cyclic averaging, and is three to four times faster with 20 options.

- **[DICE: Tilting the Odds through Interface Attacks on System One Model](https://arxiv.org/abs/2610.14404)**  
  Ben Dong, Tianyi Lu, Zhonghao Guo, Qian Wang · *Preprint* · 2026-10-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.14404)]  
  Studies bounded substitutions at three adapter outputs (state extraction, question generation, output interpretation) in a Jev-based pipeline. Across three small synthetic studies each adapter can change the final decision; checks binding state, question and evidence to the source stopped the tested interventions.

- **[TypedBench: A Benchmark for Calibration, Framing Sensitivity, and Cost in System One Decision Models](https://arxiv.org/abs/2610.11392)**  
  Rahul Sharma, Andrew B. Duncan, Gaétan Marceau Caron, Sebastian J. Vollmer · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.11392)]  
  A benchmark built from seven policy-labelled generators and nine suites, reporting accuracy across paraphrases, calibration error relative to a noise floor, selective prediction and realised cost. Evaluates a hosted model, an open encoder and open decoders (0.8B-9B); the hosted model is wording-sensitive and underconfident.

- **[One Word Opens the Gate: The Option-Channel Attack on Typed Decision Models as Agent Guardrails](https://arxiv.org/abs/2610.12292)**  
  University of Southern California · *Preprint* · 2026-10-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.12292)]  
  Evaluates seven open-weight models as guardrails; allow/block accuracy ranges from 36% to 72% against 50% chance. Six lines of irrelevant log text raise one gate's fail-open rate from 0% to 63%, and misleadingly naming the permissive option raises it to 93-100% on four models.

- **[Permutation-Robust Decision Modeling with Candidate-Independent Block-Causal Attention](https://arxiv.org/abs/2610.01601)**  
  Guy Amit · *Preprint* · 2026-10-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.01601)]  
  Candidate-independent block-causal attention blocks cross-candidate information flow and resets candidate positions. Compared across Gemma 3 1B, Qwen3 1.7B and Qwen3 4B, it consistently reduces permutation sensitivity while retaining competitive decision quality.

- **[JevOut: Natural Context Can Flip Decision Models](https://arxiv.org/abs/2609.30243)**  
  Zixiang Xu, Zirui Song, Chiyu Zhang, Xiuying Chen, et al. · *Preprint* · 2026-09-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.30243)] [[Code](https://github.com/xzx34/JevOut)] [[Project](https://xzx34.github.io/jevout/)]  
  On four decision systems including Jev across seven datasets, short natural context additions redirect 61.4%-73.2% of initially correct decisions toward a wrong option. In blinded evaluation, 91.6% of 250 sampled contexts are judged natural and answer-preserving.

- **[Decision Hijacking: Prompt Injection Attacks on Jev's Typed Probabilistic Decisions](https://arxiv.org/abs/2609.28613)**  
  Tiantong Wu, Wei Yang Bryan Lim · *Preprint* · 2026-09-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.28613)]  
  Uses 510 reconstructed InjecAgent cases. Malicious content shifts action probabilities but rarely causes Jev to select the attacker's target. Adaptive attacks with score feedback double the mean attacker-target probability found, while success on fresh validation calls rises from 1.8% to 3.5%.

- **[wjdjdakf17/jev-vs-laya](https://github.com/wjdjdakf17/jev-vs-laya)**  
  wjdjdakf17 · *GitHub* · 2026-09-20 · `💻 code / results`  
  [[Code](https://github.com/wjdjdakf17/jev-vs-laya)] ![GitHub stars](https://img.shields.io/github/stars/wjdjdakf17/jev-vs-laya?style=social)  
  Korean study notes and TypeScript code on Jev, TypeSafe AI's System One model: typed Choice/Score decisions, confidence-gated routing, and calibration tools (Brier, ECE, shuffled-context control). Reports a locally trained decision model at top-1 88% and ECE 0.056, and a Laya vs GPT-5 ticket comparison (26x faster).

- **[Whom Do AI Agents Serve? Role-Induced Sponsorship Bias in Decision Models and Generative LLMs](https://arxiv.org/abs/2609.17989)**  
  Davood Wadi, Yu Ma · *Preprint* · 2026-09-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.17989)]  
  Across six LLMs and six decision models, consumer-delegated agents penalize sponsored listings, whereas naming a booking platform as principal attenuates this penalty. Stricter disclosure wording fails to eliminate it; consumer-aligned fine-tuning eliminates sponsorship bias.

</details>

## 🧪 Speech & Audio

*System One decision models over audio and speech.*

<details>
<summary><b>3 entries</b></summary>

- **[DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)**  
  Tazo Labs, Bolna · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.28106)] [[Code](https://github.com/tazolabs/DECIDE)] [[Project](https://benchmark.tazolabs.com)] ![GitHub stars](https://img.shields.io/github/stars/tazolabs/DECIDE?style=social)  
  Benchmark for evaluating audio decision models in voice AI call settings. Built from 570 production AI-human call recordings, giving 4867 questions on 3 to 25 second clips. Tasks cover business intent, intent routing, tool selection, turn-taking and voice properties.

- **[Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions](https://arxiv.org/abs/2612.04027)**  
  Sergio Burdisso, Hasindri Watawana, Diego A. Moreno-Galván, Shashi Kumar et al. · *Preprint* · 2026-12-02 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.04027)] [[Code](https://github.com/idiap/optio-audio-jev)] ![GitHub stars](https://img.shields.io/github/stars/idiap/optio-audio-jev?style=social)  
  Optio adds an [OPT] token after each option and scores options by matching each token's state to the decision state, so one readout serves all decision types. Tested on Qwen2-Audio-7B and Qwen3-Omni-30B-A3B after training on at most 13 options: 86-90% on 50-option ESC-50 vs 22-24% for the Jev head, and 73-81% with 219 options. Code, models and server released.

- **[Marimba: A System One Model for Speech](https://arxiv.org/abs/2611.18330)**  
  charcot.ai · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.18330)] [[Code](https://github.com/Charcot-AI/marimba-api)] [[Model](https://huggingface.co/charcot-ai/marimba)] ![GitHub stars](https://img.shields.io/github/stars/Charcot-AI/marimba-api?style=social)  
  Typed speech decisions (term presence, turn completion, language, speaker change and count) on frozen Qwen3-ASR 0.6B features. Decoder AUROC is 0.80-0.92 on private conversational sets and 0.92-0.97 on public read speech. Speech Commands four-way accuracy is 0.93. The turn-end readout reaches AUROC 0.930 versus Smart Turn v3.2 at 0.982.

</details>

## 🧪 Embodied & Driving

*System One decision models for robots and autonomous driving scenes.*

<details>
<summary><b>3 entries</b></summary>

- **[DiscVLN: Discriminative Multi-Trajectory Joint Decision-Making for Continuous Vision-and-Language Navigation](https://arxiv.org/abs/2612.22428)**  
  Liang Su, Zining Wang, Xinhua Lai, Jungang Xu · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.22428)]  
  Discriminative multi-trajectory framework for continuous vision-and-language navigation, built on the 2.21B-parameter d3-nano decision model. It scores all 121 valid action chunks in a single forward pass and is trained with SFT, DAgger and CPPO. Reaches 55.8% success on R2R-CE and 52.6% on English RxR-CE unseen validation.

- **[JevBot: Embodied Decision Models as Efficient Robot-Use Agents](https://github.com/AIGeeksGroup/JevBot)**  
  Peking University, Maincode Research · *GitHub* · 2026-10-05 · `💻 code / results`  
  [[Code](https://github.com/AIGeeksGroup/JevBot)] [[Project](https://aigeeksgroup.github.io/JevBot/)] [[Model](https://huggingface.co/AIGeeksGroup/JevBot)] ![GitHub stars](https://img.shields.io/github/stars/AIGeeksGroup/JevBot?style=social)  
  Robot-use agent built on a decision model that generates no text. In each round it answers eight choice questions about the arm's next keyframe in one forward pass, and a motion planner moves the arm. Trained with behavior cloning on demonstration keyframes, then RL in simulation. Reaches 59.1% success on RLBench-18.

- **[MSadegh-Eft/DriveOne](https://github.com/MSadegh-Eft/DriveOne)**  
  MSadegh-Eft · *GitHub* · 2026-10-02 · `💻 code / results`  
  [[Code](https://github.com/MSadegh-Eft/DriveOne)] ![GitHub stars](https://img.shields.io/github/stars/MSadegh-Eft/DriveOne?style=social)  
  Language-conditioned object ranking in driving scenes. Qwen3-VL-8B with LoRA scores each candidate by YES minus NO token logits over a seven-camera contact sheet. On a log-disjoint pilot of 100 groups per split, LoRA reaches 0.8283 test mAP versus 0.7183 zero-shot and 0.6125 for the best control, over two seeds.

</details>

## 🧪 Wireless & Radio Frequency

*System One decision models for radio-frequency perception and AI-native wireless networks.*

<details>
<summary><b>2 entries</b></summary>

- **[josephokyere100/intent-validation-agent](https://github.com/josephokyere100/intent-validation-agent)**  
  josephokyere100 · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/josephokyere100/intent-validation-agent)] ![GitHub stars](https://img.shields.io/github/stars/josephokyere100/intent-validation-agent?style=social)  
  LangGraph agent that validates network intents as Accept, Reject or Clarify, using the Jeff decision model for probabilities over answers, with rule-based capacity, policy and 3GPP checks. On 628 test intents it reports 99.0% accuracy and 96 ms per intent, versus 70.2% and 9216 ms for a Qwen3-8B LLM agent.

- **[RFGPT-S1: Toward System-One Radio-Frequency Language Models](https://arxiv.org/abs/2612.14949)**  
  Hang Zou, Hao Zhang, Anis Bara, Brahim Mefgouda et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14949)]  
  Replaces token-by-token answer generation in an RF language model with one shared head that gives a distribution over permitted answers. Two-stage conversion: backbone fine-tuning, then fitting the head on unseen observations for calibration. 9 to 14 times faster than autoregressive generation on an H200 and up to 31 times faster than RF-GPT, matching generation accuracy on 14 tasks.

</details>

## 🧪 Medical & Clinical

*System One decision models for medical imaging, clinical text and surgical scenes.*

<details>
<summary><b>2 entries</b></summary>

- **[SurgJev: System One Surgical VQA Model with Intermediate-Layer Ensembling](https://arxiv.org/abs/2612.23356)**  
  xAILab Bamberg, University of Bamberg · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23356)]  
  Decision-native VLM for surgical VQA that scores candidate answers in a single forward pass and ensembles intermediate-layer decision heads with one learned weight each (5 or 7 added parameters). Across five benchmarks it beats seven fine-tuned VLMs by 4.91 to 7.06 points in mean balanced accuracy. SurgJev-Small is 1.8x faster than LLaVA-Surg.

- **[MANTA: Medical Answers, Natively from Text And images](https://arxiv.org/abs/2612.23439)**  
  Max Van Puyvelde, Marija Pizurica, Ibrahim Gulluk, Wim Van Criekinge, et al. · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23439)]  
  Multimodal decision models returning a calibrated probability per answer option in one forward pass, trained on 8.5 million decision requests. MANTA-27B and MANTA-4B answer 87.8% and 87.3% correctly versus 71.2% for the best general decision model; ECE 0.021 for the 27B. Integrated into ten agentic systems, it improved nine, cutting LLM usage by up to 82%.

</details>

## 📚 Foundations and Related Fields

*Earlier work the field builds on.*

<details>
<summary><b>8 entries</b></summary>

- **[Dominion-Academy/System-One-Models](https://github.com/Dominion-Academy/System-One-Models)**  
  Dominion Academy · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/Dominion-Academy/System-One-Models)] ![GitHub stars](https://img.shields.io/github/stars/Dominion-Academy/System-One-Models?style=social)  
  Code for a course on System One models (Jev, Kev, Laya) that answer with a choice and a probability. Covers Choice, Score and Noul questions, a support-ticket triage service, checking whether confidence can be trusted, setting thresholds, local models and production patterns.

- **[Awesome System One Models](https://github.com/pozapas/awesome-system-one-models)**  
  pozapas · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/pozapas/awesome-system-one-models)] ![GitHub stars](https://img.shields.io/github/stars/pozapas/awesome-system-one-models?style=social)  
  Curated, evidence-graded list of System One models (typed probabilistic decision models), maintained alongside a survey and the companion benchmark arXiv:2610.00346. Covers genealogy, open and hosted models, datasets, tooling, graded evidence, a failure atlas and design patterns.

- **[The Hitchhiker's Guide to System 1 Models: Fast Decision-Making Beyond LLMS](https://arxiv.org/abs/2610.33775)**  
  Haggai Roitman · *Preprint* · 2026-10-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.33775)]  
  A practitioner-oriented guide proposing a five-family taxonomy (encoder classifiers, reward models, non-autoregressive decision engines, contrastive decision models, extraction models). Covers calibration theory, RLCD, System 1 + System 2 cascades, 18 application domains and 190 references.

- **[A Survey on Jev: Prior Research, Adaptation Costs, and Evidence of System One Models](https://evan-py-chen.github.io/jev-survey/jev-survey.pdf)**  
  Nokia · *SIGKDD Explorations 2026* · 2026-10 · `📄 peer-reviewed`  
  [[Paper](https://evan-py-chen.github.io/jev-survey/jev-survey.pdf)] [[Code](https://github.com/evan-py-chen/jev-survey)] [[Project](https://evan-py-chen.github.io/jev-survey/)] ![GitHub stars](https://img.shields.io/github/stars/evan-py-chen/jev-survey?style=social)  
  Surveys typed (Jev-style) decision models, tracing them to routing research, zero-shot classifiers, safety guards and label-probability readout. It analyses the cost of adapting to new models, new decisions and new deployment constraints. It reviews mixed evidence on cost, accuracy and calibration, and recommends baselines: label-probability readout on an open model and a cheap generative cascade.

- **[OmniJev/awesome-jev-papers](https://github.com/OmniJev/awesome-jev-papers)**  
  OmniJev · *GitHub* · 2026-09-28 · `💻 code / results`  
  [[Code](https://github.com/OmniJev/awesome-jev-papers)] ![GitHub stars](https://img.shields.io/github/stars/OmniJev/awesome-jev-papers?style=social)  
  Curated list of research papers on Jev, TypeSafe's System One model, and open models built in its shape. Sections cover surveys, open decision models, benchmarks, judges, calibration, robustness, agents and applications. README reports 228 papers.

- **[andyrewlee/awesome-system-one](https://github.com/andyrewlee/awesome-system-one)**  
  andyrewlee · *GitHub* · 2026-09-19 · `💻 code / results`  
  [[Code](https://github.com/andyrewlee/awesome-system-one)] [[Project](https://system-one-models.com)] ![GitHub stars](https://img.shields.io/github/stars/andyrewlee/awesome-system-one?style=social)  
  A list of System One (decision) models, with open and hosted alternatives to Jev, agents, tools, SDKs and benchmarks.

- **[yibie/awesome-jev](https://github.com/yibie/awesome-jev)**  
  yibie · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/yibie/awesome-jev)] ![GitHub stars](https://img.shields.io/github/stars/yibie/awesome-jev?style=social)  
  A curated list of public projects, integrations and discussions built on Jev, TypeSafe AI's System One model for typed decisions, organized by application domain.

- **[OmniJev/awesome-jev-gallery](https://github.com/OmniJev/awesome-jev-gallery)**  
  OmniJev · *GitHub* · 2026-09-17 · `💻 code / results`  
  [[Code](https://github.com/OmniJev/awesome-jev-gallery)] [[Project](https://omnijev.github.io/awesome-jev-gallery/)] ![GitHub stars](https://img.shields.io/github/stars/OmniJev/awesome-jev-gallery?style=social)  
  A curated collection of papers, open models, evaluations, benchmarks, projects and lineage behind System One models and Jev, organized by category.

</details>

## Legend

`📄 peer-reviewed` · `📝 preprint` · `💻 code / results` · `💬 post only`

Click a section's list to open it. Entries are newest first within each section, except historical sections, which read oldest first. Summaries report the source's own numbers and settings. Evidence labels say what kind of source backs an entry, not whether its claims hold. Citation counts, where shown, are from Semantic Scholar (S2), OpenAlex (OA) or Crossref (CR) at the time the entry was added; the sources are not comparable, so read them as orders of magnitude.

## How This List Is Maintained

An automated sweep (daily) checks arXiv, GitHub and the Hugging Face Hub for new work. Entries need to be about system-1 decision models or direct groundwork for it. On-topic papers are listed whatever their traction; repositories are listed once they show traction or come from an organization, and young ones are kept on a watch list and re-checked. Categories grow as the field does: a new section opens when work no longer fits the existing ones. Corrections are welcome as issues or pull requests.

## Related Lists

- [rajasekharponakala/awesome-system1-decision-models](https://github.com/rajasekharponakala/awesome-system1-decision-models): 3 stars
- [pozapas/awesome-system-one-models](https://github.com/pozapas/awesome-system-one-models): 4 stars

## Contributing

Contributions are welcome. To add a work, open a pull request that adds one object to [`data/entries.json`](https://github.com/SajjadPSavoji/awesome-system-1-decision-models/blob/main/data/entries.json) in the same style as the existing entries, then run `python3 scripts/build.py`. Each pull request is reviewed, and it is merged once its relevance is confirmed. **If you are an author of the work, say so** in the pull request and include the details: affiliation, status (preprint, under review or accepted, and where), links to code and data, and the headline result with its setting. See [CONTRIBUTING.md](https://github.com/SajjadPSavoji/awesome-system-1-decision-models/blob/main/CONTRIBUTING.md) for the fields and inclusion rules.

## Citation

```bibtex
@misc{awesome-system-1-decision-models,
  author       = {Pakdamansavoji, Sajjad},
  title        = {Awesome System-1 Decision Models},
  year         = {2026},
  howpublished = {\url{https://github.com/SajjadPSavoji/awesome-system-1-decision-models}}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=SajjadPSavoji/awesome-system-1-decision-models&type=Date)](https://star-history.com/#SajjadPSavoji/awesome-system-1-decision-models&Date)
