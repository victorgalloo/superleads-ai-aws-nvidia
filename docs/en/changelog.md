# Changelog

[Español](../es/changelog.md) · [Back to README](../../README.md)

Weekly log of new work done on AWS and NVIDIA. Newest first. Numbers come from our own logs; estimates are marked.
Updated by a weekly routine of the operations agent (see `ROUTINE.md`).

## Week of 5–11 Dec 2026

**Operations agent**
- **Constanza inside NVIDIA OpenShell, on Nemotron** (8 Dec): one profile of the operations agent now runs in an
  OpenShell v0.1.9 sandbox with Nemotron 3 Super 120B on Amazon Bedrock as its model, with no internet access and no
  keys inside. A daily shadow run repeats our GitHub-trending watcher there and compares it with production: day one,
  same verdict on 28 of 29 repositories, but it missed the only alert; 1.2 s and $0.002 at list. The reading (14 days,
  written before counting) and the day-one checks are in [NVIDIA](nvidia.md).
  By 11 Dec: 4 runs, 3 valid (on 9 Dec the model named a repository that was not on the list, so that day does not
  count). Across the 3 valid days, same verdict on 70 of 73 repositories (95.9%); production raised 2 alerts and
  Nemotron 1, none in common. $0.006 at list in total. Table by day in [NVIDIA](nvidia.md).

**Admissions AI (NVIDIA + AWS)**
- **Sixth training run (v11) on SageMaker, reported as is:** same recipe as v7 on a new data set. It does not replace
  v7: it made an unsupported claim in 24 of 674 exam turns against a cap of 21 fixed before training (score +0.04 and
  preference +0.15 paired, without dropping). Because it missed that bar, the stress test was not launched. Cycle cost
  $93.85 at list.
- **Model routing v1, measured offline at zero cost:** our trained Nemotron answers first and Claude steps in for
  concrete facts, long messages or an answer that fails the harness checks. It beats the small model alone by +0.2 to
  +0.3 points, but stays more than 1 point below Claude alone, so it ships turned off.
- **Judge prompt caching on Bedrock:** for the daily shadow test, a pre-registered equivalence check (200 turns, 3
  passes) held, and cost per judged turn went from $0.0339 to $0.0184. Caching is on only for that test, with a
  fallback to the plain request if Bedrock rejects it.

**Built in public**
- **Hermes Multiplayer** (10 Dec, Supabase x Claude Community Build Day, Mexico City): one agent serving many teams,
  with Supabase Auth, row-level security and Realtime; Claude orchestrates and an open model does the heavy lifting,
  both on **Amazon Bedrock**, with real token counts stored per tenant. A second worker in **Rust on the Strands Agents
  SDK** gives Claude only two tools. Tested against the live project: a user from one tenant reads 0 rows of another.
  Public repo: https://github.com/victorgalloo/hermes-multiplayer

**Numbers**
- SageMaker total: 114 jobs, 115.9 billable hours, $1,333.13 (estimate at list price; daily shadow tests of v7 and the v11 run).

## Week of 28 Nov – 4 Dec 2026

**Admissions AI (NVIDIA + AWS)**
- **Nemotron 3 Super 120B on Amazon Bedrock as a backup reviewer**: it read 402 stored answers (134 that our judge
  flags as making an unsupported claim, 268 clean ones) and said whether each one claims something without backing.
  It flagged 61 of 134 (45.5%; the bar written before running was 67) and 20 of 268 clean ones (7.5%; bar 27 or fewer).
  It missed the pre-registered reading, so no harness repair comes from it and we report it as is. Cost: $0.31 of Bedrock.
- Harness v1.9 (a code floor for non-prospects) was tried in daily **shadow mode** on unseen days: 43 of 95 turns
  passed (45.3%, goal 50). The default went back to v1.8. Decisions are written before counting.
- SageMaker GPU quotas: AWS approved 6 of 7 requests (H100 and L40S for training); H100 spot still pending.
- Credit guard in code: a model enters only for the task it was approved for, and only while credit applies.

**Open source on AWS**
- Two more public pull requests to `awslabs/agentcore-samples`: #2424 (browser domain-filtering and proxy deploy
  commands that run as written) and #2451 (VPC browser template deployed from S3, over the 51,200-byte limit).

## Cut of 3 Dec 2026

- **Spend by service, now from Cost Explorer:** $18,352 USD of usage from 13 Oct to 3 Dec, covered by credits. 88% is
  Claude on Amazon Bedrock (Opus 5.5 and Fable 5.2), 7% SageMaker GPU. Table in [AWS usage](aws-usage.md).
- **Next: operations first.** It is the workload that already runs every day and the one that grows with each institution.

## Week of 21–27 Nov 2026

**Admissions AI (NVIDIA + AWS)**
- New teacher: **NVIDIA Nemotron 3 Super 120B on Amazon Bedrock**, reasoning, writes the target answers. On our blind
  exam (674 turns from 21 schools) it scores 6.99 and invents data in 2.4% of answers.
- **Nemotron v7** (fine-tuned on 4× L40S spot in SageMaker, 2,206 examples, $111.73 of GPU): answers judged as
  inventing data fell by half, from 6.5% (v6) to **3.3%**; 95% of answers invite to a campus visit; preferred over
  today's CRM AI in 84% of turns. 3 of 4 goals written before training were met; overall score did not move (6.9),
  and we report it as is. GPT-6 Sol on Bedrock, with our same harness and exam only, stays ahead (7.7).
- Harness v1.2–v1.4: guards moved into code (no prices or scholarships by message; an advisor confirms them), plus a
  daily **shadow mode** that answers real conversations offline and compares with what was actually sent.
- v8 and v9 under way: distillation spread over 3 Bedrock regions, SFT that resumes from its last checkpoint instead
  of restarting, DPO pairs filtered in code. Goals pre-registered before training.
- 3D rendering for our videos on SageMaker L40S (Blender Cycles + OptiX), racing g5 and g6e pools for capacity.
- SageMaker total: 75 jobs, 71.4 billable hours, $787.26 (estimate at list price).

**Operations agent**
- A **credit guard in code**: when no AWS credit is available, nothing calls Bedrock or launches SageMaker.
- GPU quota increases for SageMaker requested directly in the console by the agent itself.
- Constanza on Bedrock this week: ~14,300 model calls (estimate ~$830 at list price); since October ~47,800 calls.
- Routines: 184 defined, 140 enabled.

**Open source on AWS**
- Public pull requests to AWS sample and SDK repos: `awslabs/agentcore-samples` (#2413 fix to the registry end-to-end sample,
  #2414 fix to the harness travel-agent sample) and `strands-agents/harness-sdk` (#6468), plus two more to Hermes Agent
  (#158458, #159082, the second for Bedrock models).

## Week of 16–20 Nov 2026

**Admissions AI (NVIDIA + AWS)**
- Synthetic-data lab: a map of 76 values on 9 axes (level, who writes, moment, what they ask…) plus 34 special
  situations, checked against 86,680 real conversations from 96 schools (counts only).
- Round s1 on 1× NVIDIA L40S (SageMaker spot, $2.31): 600 simulated conversations, 37.3% judged good; the main
  failures are insisting, overly long answers and offering a visit to someone who is not a prospect. Training set
  lab-s1: 1,644 examples, 27% synthetic. Round s2 was running at publication time.
- New counts-only analyses of real conversations: which openings and follow-ups get a reply, pricing patterns and
  where conversations are lost, refreshed by a daily extraction on the server.
- First live voice rehearsal with Constanza from the team dashboard.
- SageMaker total: 31 jobs, 25.6 billable hours, $301.82 (estimate at list price).

**Operations agent**
- Our commercial engine now calls Claude through Amazon Bedrock (AWS credits), with a direct-API fallback and a log
  of which route each call took.
- Prospecting agent: A/B test of a code-execution mode on 20 institutions, +19% verified people and -47% cost per
  verified person.
- Constanza on Bedrock this week: ~16,700 model calls (estimate ~$930 at list price); since October ~33,500 calls.
- Routines: 125 defined, 97 enabled.
- Three public pull requests to the open-source Hermes Agent (gateway and text-to-speech fixes).

**Visibility**
- **18 Nov:** published the case on LinkedIn (on X since 17 Nov).

## Week of 9–13 Nov 2026

**Credits and programs**
- Documented the US$10k AWS Activate Portfolio credits obtained through NVIDIA Inception (Oct 2026) and the next tier we are asking for (AWS Credits for AI Startups, via our AWS Account Manager).
- Requested the NVIDIA Brev credits pilot for Inception members.
- Meeting with AWS Startups booked for 20 Nov 2026.

**Admissions AI on NVIDIA Nemotron (SageMaker + Bedrock)**
- Built the anonymized research corpus in S3: 1.3M chat messages, 86k prospects, 80 schools (~193 GB incl. checkpoints).
- Built per-school fact sheets (prices and scholarships stripped in code); training sheets written by Nemotron on GPU.
- Built the harness (rules + fact sheet + code guard + one retry) and a 300-turn blind exam on 6 held-out schools.
- Ran five iterations: LoRA v3 and v4 (worse than untrained, kept as lessons), harness v0 and v1, and **LoRA v5
  distillation: 7.2 answering instantly vs 6.5 untrained (judge 1), 7.4 with reasoning, 0% price quotes**.
- Added a second, stricter judge (Opus 5.5) and Fable 5.2 as reference: Fable 8.2, Sonnet 7.8, Nemotron v5 6.7,
  today's CRM AI 4.2.
- Analyzed every closed conversation (counts only): 48% of prospects write after hours; inviting to visit goes with
  2.4× more bookings within the same school.
- Appointment ground truth: 354,602 leads in 101 schools, 2.8% book a visit.
- Live progress page for the team with an idea box answered by the agent.
- SageMaker: 29 jobs, 24.8 billable hours, $299.51 (estimate at list price). Bedrock research: 11,957 calls.

**Narrative (13 Nov)**
- **13 Nov:** the showcase now leads with SuperLeads' mission and growth story (~100 institutions, 100% bootstrapped,
  people and admissions know-how), a "Growing together with AWS" section, Constanza (our AI and future admissions
  harness) and calls as the next growth line (transcription, call analytics, voice agents; plan with estimates).

**Operations agent**
- Training watcher (every 15 min) with WhatsApp notices; Bedrock model-availability probe (every 3 h).
- Agent dashboard renamed and moved behind single sign-on; instructions by text or voice note.
- Weekly showcase routine created (this repository).
- Four new routines (now 71 defined, 54 enabled): replies to comments on our social profiles three times a day,
  follow-up with our AWS account team before the 20 Nov meeting, a scheduled post announcing this showcase (17 Nov)
  and this weekly update.
- Week on Bedrock: 444 sessions, 8,941 model calls, ~US$468 at list price (agent's own estimate).

**Products**
- Single sign-on now covers five internal apps: agent dashboard, training-progress page, the enrollment X-ray
  diagnostic, a work log and a shared-context app.
- Website: edge caching removed first-load waits of up to 3.8 s on CRM-hosted pages; 16 weak pages merged into their
  main page; new admissions guides and a 20-question FAQ section written for AI answers.
- Proposals: sender-domain health check and retries on email rate limits; each proposal has an assigned advisor who is
  notified on send, open and signature.
- The prospect-research product, the CRM census anonymizer and the training harness moved into version control (code
  only; data stays out).

## Week of 2–6 Nov 2026

- **3 Nov:** the operations agent moved from a laptop to an EC2 m7i.2xlarge in mx-central-1, running 24/7 with
  Claude Opus 5.5 on Bedrock.
- Scheduled routines for content, SEO, sales signals and supervision migrated to the server.

## October 2026

- **1 Oct:** applied to NVIDIA Inception. **8 Oct:** accepted.
- Bedrock became the model provider of the operations agent.
