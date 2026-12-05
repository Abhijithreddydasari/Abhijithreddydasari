# Hi, I'm Abhijith 👋

I build AI systems that **perceive, reason, and act**, and the evaluations that show whether they really do.

I've done my undergrad in *Engineering Physics at IIT Roorkee* and now work as an *AI Engineer at Turing*, working on multimodal document-processing pipelines, RL environments and evaluations for LLM agents. My work spans **computer vision, vision-language models, agents and RL, and scientific computing**.

Open to research collaborations and ML roles.

<!--
[Website](YOUR_URL) · [Résumé](YOUR_URL) · [LinkedIn](YOUR_URL) ·
[Google Scholar](YOUR_URL) · [Email](mailto:YOUR_EMAIL)
-->

## Research

- **Who Bears the Error? Auditing Language-Model Agents in a Simulated Ad-Fraud Review Environment**<br>
  *Multi-agent RL · AI accountability* · ACM FAccT 2027 (under review) · [Environment](https://github.com/Abhijithreddydasari/CounterFeint)<br>
  
- **What Changes During SVG Fine-Tuning? Separating Visual Discrimination from Executable Generation**<br>
  Sole author · 2026 · [Paper & code](https://github.com/Abhijithreddydasari/svg-finetuning-dynamics)<br>
  Post-training a VLM on image–SVG pairs and tracking executable generation and visual discrimination change across checkpoints.

- **Quantum Adiabatic Evolution with Maximally Commuting Hamiltonians**<br>
  *Quantum computing · Computational physics* · B.Tech thesis, IIT Roorkee <br>
  Estimated ground-state energies of H₂, LiH, and BeH₂ molecules with Quantum many-body representations.

- **Monte Carlo Study of True Coincidence Summing**<br>
  *Computational nuclear physics · Monte Carlo simulation* <br>
  Simulated a scintillation detector in GEANT4 to study and estimate detection efficiencies for Co-60 gamma source


## Selected projects

<table>
<tr>
<td colspan="2" valign="top">

### [ZeroDelay](https://github.com/Abhijithreddydasari/ZeroDelay)

A hands-free, on-device voice AI that guides technicians through high-risk repairs where reliable internet is unavailable. ([Demo](https://www.youtube.com/watch?v=6ydUqKCO4Sw))

- **Built:** An offline pipeline combining Gemma (speech, reasoning, and vision), Mutlimodal RAG for procedure retrieval, deterministic safety tools and Piper for TTS
- **Result:**  Runs locally on an 8 GB GPU using 4-bit quantization, with a FastAPI backend and Next.js/Electron desktop app
- **Stack:** Python, Gemma, Transformers, FastAPI, sqlite-vec, Piper, Next.js


🏆**Won 3rd place** in [Raise Summit Hackathon 2026](https://www.raisesummit.com/), Google Deepmind Track. Also one of only 4 teams shortlisted to pitch to investors at RAISE Summit 2027 in Paris!!

</td>
</tr>

<tr>
<td width="50%" valign="top">

### [Y](https://github.com/Abhijithreddydasari/Y)

A multimodal AI tutor that reads your handwriting, hears your questions, and teaches on a shared whiteboard. [**Ask Y**](https://ask-y-event.vercel.app/)

- **Built:** Pen, voice and text input with a Beta-Bernoulli learner model that remembers misconceptions across sessions and uses **GEPA for self-learning** to evolve the tutor's teaching policy
- **Result:** Lessons stream onto the board in 1.89 s (p50), validating every tool call with teaching-style improvements acorss session
- **Stack:** FastAPI, Next.js, TypeScript, Excalidraw, Meta Muse Spark (vision, STT, image), Modal, Vercel

</td>
<td width="50%" valign="top">
  
### [CounterFeint](https://github.com/Abhijithreddydasari/CounterFeint)

An OpenEnv-compatible, three-agent RL environment that trains a compact LLM to investigate coordinated ad fraud under limited evidence budgets.

- **Built:** Fraudster–Investigator–Auditor arena, fraud-ring simulations, proxy rewards, and a GRPO/QLoRA training pipeline
- **Result:** Deployed on HF Spaces; a 24-step T4 run improved held-out mean reware score by 38%.
- **Stack:** PyTorch, Hugging Face TRL, OpenEnv, FastAPI, Docker

🏅 Top 100 of 70,000+ participants, Meta OpenEnv AI Hackathon 2026

[Demo Space](https://huggingface.co/spaces/QuantumTransformer/CounterFeint) · [Report](https://huggingface.co/spaces/QuantumTransformer/CounterFeint/blob/main/blog.md)

</td>
</tr>
</table>

<!--
## Current interests

I’m currently exploring:

- SVG Vision systems
- Self-improving memory representations
- Reliable & efficient ML training and inference
- Agents and multi-agent systems
- Something interesting in QC/Nuclear Phy :)

-->

## Technical toolkit

- **Languages:** Python, C++, TypeScript, JavaScript, SQL
- **ML:** PyTorch, TRL, OpenEnv, scikit-learn, Hugging Face, LangChain
- **Engineering:** FastAPI, Docker, Linux, Git/GitHub, GCP, Palantir Foundry
- **Scientific computing:** NumPy, SciPy, MATLAB, Qiskit, GEANT4

<!--
## Research and experiments

- [Paper, preprint, reproduction, or technical report](URL) — short explanation
- [Interesting experiment](URL) — short explanation
- [Course or reading notes](URL) — only if they are unusually good

## Writing

- [Post title](URL) — one-line description
- [Post title](URL) — one-line description
- [Post title](URL) — one-line description
-->

## Let’s talk

I enjoy conversations about ML systems, vision, agents, scientific discovery,
and technically ambitious products.

Reach me at [abhijithreddydasari@gmail.com](mailto:abhijithreddydasari@gmail.com).
