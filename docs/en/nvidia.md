# NVIDIA

[Español](../es/nvidia.md) · [Back to README](../../README.md)

SuperLeads applied to **NVIDIA Inception** on 1 Oct 2026 and was accepted on 8 Oct 2026. Our goal is to say, truthfully,
"we trained our own admissions AI on NVIDIA", and to serve it on AWS.

## What we use from NVIDIA today

| NVIDIA technology | How we use it |
|---|---|
| **Nemotron 3.5 Lightning 30B-A3B** (BF16) | Base model for every fine-tuning run (LoRA v3, v4, v5). A hybrid mixture-of-experts model with ~3B active parameters per token: large-model quality at small-model serving cost |
| **Nemotron 3.5 Lightning 30B-A3B NVFP4** | Quantized checkpoint for batch inference of the untrained model on a single L40S (ml.g6e.2xlarge, ~US$2.80/h list) |
| **NeMo AutoModel 26.08** (NGC container) | Training framework for LoRA: FSDP2, activation checkpointing, Transformer Engine attention, agent-chat dataset loader with reasoning-content handling. Mirrored from NGC into Amazon ECR for SageMaker |
| **Transformer Engine, Mamba kernels** | Verified inside the container before the first paid job |
| **NVIDIA L40S** (ml.g6e.2xlarge / 12xlarge) | All billed training and inference: 24.1 GPU-instance hours |
| **NVIDIA H100** (ml.p5.4xlarge) | Requested as the second lane of every capacity race; never received capacity in 4 attempts |
| **Nemotron reasoning mode** | Teacher in the v5 distillation: reasoning cut invented facts from ~20% to ~7% |

```mermaid
flowchart LR
  NGC[NGC: NeMo AutoModel 26.08] --> ECR[Amazon ECR]
  HF[Nemotron 3.5 Lightning<br/>BF16 and NVFP4 weights] --> SM
  ECR --> SM[SageMaker jobs<br/>L40S]
  SM --> T[Teacher: Nemotron reasoning<br/>+ harness, 2,496 turns]
  T --> SFT[1,200 filtered examples]
  SFT --> LORA[LoRA r16, 300 steps<br/>4x L40S, FSDP2]
  LORA --> MERGE[Merged model in S3]
  MERGE --> VLLM[vLLM batch inference<br/>300-turn exam]
```

## NVIDIA-only training chain

Teacher, student and the fact sheets used as training context are **all Nemotron**. This keeps the trained weights
free of third-party model outputs (Anthropic's terms do not allow using Claude or Fable outputs to train another model
without written permission), and it makes the result an NVIDIA story end to end.

## Results on Nemotron, in one line each

- Untrained Nemotron + our harness already beats the admissions AI schools use today: **5.8–6.5 vs 4.2–4.8**.
- With reasoning: **7.3** (judge 1). Fine-tuned v5 answering instantly: **7.2**, at **~1/20 of the tokens**.
- Fine-tuned v5 with reasoning: **7.4** (judge 1) / **6.7** (judge 2), **0% price quotes**, offers the visit in 90–92%.
- Gap to the best closed model (Fable 5.2: 8.2 on judge 2) is now ~1.5 points; the levers to close it are better fact
  sheets, a stronger teacher, and a bigger NVIDIA model (see roadmap).

## Operations agent inside NVIDIA OpenShell, on Nemotron (since 8 Dec 2026)

One profile of Constanza, our operations agent (built on the open-source Hermes Agent), now runs inside an **NVIDIA
OpenShell** sandbox, with **Nemotron 3 Super 120B** as its model.

| Piece | What runs |
|---|---|
| Sandbox | NVIDIA OpenShell v0.1.9 (Docker driver) on our Amazon EC2 server, through the OpenShell plugin for Hermes Agent v0.23.6 |
| Model | Nemotron 3 Super 120B on Amazon Bedrock (us-east-1), paid with the AWS Activate credits that came through Inception |
| Bridge | A local OpenAI-compatible endpoint in front of Bedrock. The sandbox cannot use the AWS SDK, so the key that enters it is a placeholder that is valid only at that one local address |
| Policy | No internet access from the sandbox; the profile's key files are on the policy's denied list |

**Checked on day one (8 Dec 2026):**

- A terminal command ran inside the container: the answer carried a product of two numbers chosen for that run and
  the container's own hostname, and the agent's event stream showed the terminal call.
- A request from inside the sandbox to an outside website was blocked and listed for the operator to approve or
  reject. We rejected it.
- In the first test the model answered a "run this command" request **without calling the tool** and wrote a
  plausible output. Since then every check reads the tool events, never the text alone.

**Daily workload: a shadow of our GitHub-trending watcher.** The production routine (Claude on Bedrock) reads the
day's trending repositories and alerts only when one improves a concrete piece of our stack. The list is text written
by strangers, which is the reason to read it inside a sandbox with no keys and no network. Every morning Nemotron
judges the same list inside OpenShell and a script compares both verdicts. It changes nothing in production.

| Day | Repositories | Same verdict | Production alerts | Nemotron alerts | In common | Time | Cost at list |
|---|---|---|---|---|---|---|---|
| 8 Dec 2026 | 29 | 28 (96.6%) | 1 | 0 | 0 | 1.2 s | $0.002 |
| 9 Dec 2026 | 21 | not valid: the model named a repository that was not on the list | 0 | 2 | 0 | 19.1 s | $0.002 |
| 10 Dec 2026 | 20 | 19 (95.0%) | 0 | 1 | 0 | 7.7 s | $0.002 |
| 11 Dec 2026 | 24 | 23 (95.8%) | 1 | 0 | 0 | 3.8 s | $0.002 |

Reading written before counting: after 14 valid days, Nemotron can take the first-pass filter of this routine if it
flags at least 2 of every 3 repositories that production alerted and adds at most one alert of its own per week.
So far, 3 valid days of 14: Nemotron caught 0 of the 2 production alerts and added 1 of its own. It is short of the bar today; with 11 days left it decides nothing yet.

## How we use Inception, and the plan

**Used so far:** membership and positioning ("trained by SuperLeads on NVIDIA"); NVIDIA's open models and NGC
containers; the **US$10k AWS Activate Portfolio credits** offered through the Inception benefits catalog (requested and
approved Oct 2026; they fund the AWS work in this repository); 20 NVIDIA DLI training codes. **Requested:** the
US$1,000 Brev credits pilot for Inception members (Nov 2026). We have **not yet drawn** DGX Cloud credits or NIM, and
we have not yet used NVIDIA technical support. This is honest accounting, not a complaint: we had to show results first.

**What we would ask NVIDIA for next:**

1. **Technical guidance** on Nemotron for Mexican Spanish customer conversations: LoRA vs full fine-tune for MoE,
   reasoning budget control, and whether NVFP4 serving of a merged LoRA model keeps quality.
2. **GPU access** (DGX Cloud or credits via AWS) for: a larger Nemotron as teacher and student, a 3-month always-on
   pilot endpoint, and ASR on 621 hours of phone calls.
3. **NIM** to serve the fine-tuned model behind an OpenAI-compatible endpoint on AWS, replacing our batch-only vLLM jobs.
4. **Speech**: NVIDIA ASR (Parakeet / Canary family) on Spanish telephony audio, then a voice agent that books visits.
5. **Guardrails**: compare our code guard with NeMo Guardrails for price/scholarship policies.
6. **Co-marketing**: a case study on an LATAM education AI built on Nemotron and AWS, once the pilot has results.

Experiment-by-experiment costs are in [Roadmap and credits ask](roadmap-and-credits-ask.md).
