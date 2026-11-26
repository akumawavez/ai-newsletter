# Weekly LLMOps Newsletter — 2026-11-26

A curated, audience-aware roundup of LLMOps case studies, production patterns, tools, and use cases. The same items appear below in two voices: one for engineers and one for business readers.

## Technical Audience

Engineering-flavoured roundup: tools, techniques, architectures, and production patterns from this week's items.

### Research Highlights

#### Improving AI-Generated App Interfaces with Design Constraints and Iteration

**Company:** together_ai  
**Industry:** Tech

Together AI’s developer experience lead describes a workflow for making AI-built applications and landing pages feel more polished: codify common “AI slop” patterns as rules in a reusable design skill called Hallmark, provide models with visual references and detailed prompts, and iteratively refine the result—often with a faster, less expensive open model. Hallmark had been tried by more than 10,000 people, and the presenter showed examples where its outputs looked cleaner than one-shot generations without the skill. These are qualitative demonstrations and self-reported usage figures; the material does not provide controlled evaluation or evidence about production reliability.

[Read source](https://www.youtube.com/watch?v=7GMKdpLsxwU)

---

#### Production Evaluation for Enterprise Search and AI Assistant

**Company:** glean  
**Industry:** Tech

Glean built an evaluation and release workflow for enterprise search and its LLM-powered assistant, where generic retrieval benchmarks do not capture customer-specific corpora, permissions, connectors, and document signals. The system combines usage-derived and synthetic evaluation sets, offline search and chat metrics, LLM and agentic judges, controlled experiments, and production monitoring. The approach supports more informed ranking and assistant changes, but the case study reports no quantified improvement and notes ongoing challenges with synthetic-set saturation, noisy judgments, sparse user feedback, and reproducibility.

[Read source](https://www.youtube.com/watch?v=hzWv-apa4k4)

---

#### Scaling Autonomous Penetration Testing with GPT-5

**Company:** xbow  
**Industry:** Tech

XBOW integrated GPT-5 as the exploit-crafting engine in its autonomous penetration-testing platform after observing that the model’s isolated cybersecurity benchmark results understated its effectiveness within a specialized agent system. According to XBOW’s internal and limited real-world testing, the GPT-5-powered agent identified more vulnerabilities, required fewer iterations, produced fewer false positives for several vulnerability classes, and nearly doubled the number of unique targets hacked over the same limited period compared with a prior Sonnet/Gemini configuration. The reported gains appear to come from the combination of model capability, LLM-friendly security tools, specialized collaborating agents, scalable repeated testing, centralized coordination, and exploit validators rather than from the foundation model alone. The results are vendor-reported and should be interpreted cautiously because the evaluation design, target population, statistical significance, costs, and independent reproducibility are not provided.

[Read source](https://xbow.com/blog/gpt-5)

---

### Industry News

#### Enterprise Agent Platform for Safe Internal Software Delivery

**Company:** telus  
**Industry:** Telecommunications

TELUS built Gizmos, a Cloudflare-based internal platform that lets approximately 100,000 employees deploy AI-generated applications, agents, MCP servers, automations, and web apps without independently assembling identity, infrastructure, security, and deployment workflows. The platform provides SSO, role-based access controls, isolated application domains, on-demand storage, secret scanning, observability, status monitoring, and interfaces that support both technical and non-technical builders. After early problems with incompatible authentication, unmetered AI and OCR usage, poor scalability, database growth, limited visibility, framework churn, and AI-generated code bloat, TELUS iterated on the platform and reported adoption by approximately 15,000 users, nearly half a million monthly views, and about 10,000 monthly users at a later measurement point. These results are company-reported and demonstrate strong internal engagement, but the platform remains an evolving sandbox: sensitive-data handling, governance, agent identity, cost controls, and production-grade assurance were still being developed.

[Read source](https://www.youtube.com/watch?v=9DGeQ6AeL5o)

---

#### Agent-assisted Chromium patching and deployment

**Company:** browserbase  
**Industry:** Tech

Browserbase uses coding agents to help port its security, performance, and stealth patches across Chromium releases and to investigate upstream changes, regenerate patches, and run tests. The workflow combines documented patch intent, regression and application tests, pre-release upstream monitoring, reproducible builds, and canary deployment with runtime verification. Browserbase reports that upgrades that once took about a week can now be built and tested ahead of upstream releases; the account also describes build-system improvements, while noting that one linker optimization was reverted because it reduced browser startup performance.

[Read source](https://www.browserbase.com/blog/how-we-deploy-custom-chromium)

---

#### A Slack-Based AI Assistant for Engineering and Operations

**Company:** razorpay  
**Industry:** Finance

Razorpay built Slash, an AI assistant available through Slack, to help employees investigate production incidents, query internal technical information, review code and specifications, run tests, and raise pull requests. The company reports that in a recent week Slash completed 14,854 tasks and raised 2,150 PRs, of which 1,152 were merged; 45% of merged PRs reportedly shipped without human rework. It is also used by non-engineering teams for support triage, payment investigations, research, and analytics. The post describes rapid adoption and productivity improvements, but does not disclose the model, system architecture, evaluation methodology, or operational safeguards, so the results should be treated as company-reported rather than independently verified.

[Read source](https://x.com/shashank_kr/status/2056246734465253859)

---

#### Operationalizing Reinforcement Learning for LLM Post-Training

**Company:** datadog_/_adaptive_ml  
**Industry:** Tech

Datadog’s acquisition of Adaptive ML is presented as an effort to apply observability thinking to reinforcement-learning-based post-training for language models. The discussion frames post-training as a way to shape the capabilities of a pretrained model using reinforcement-learning environments, evaluation signals, human or machine-generated data, and iterative optimization, while cautioning that most organizations should not train a foundation model themselves. It emphasizes that synthetic data cannot substitute for missing knowledge or high-quality task definitions, and that successful post-training depends more on disciplined execution, measurement, and feedback loops than on a single algorithmic breakthrough. The source does not provide deployment metrics or independently verified evidence of business impact, so the case should be understood as an overview of an emerging LLMOps strategy rather than a quantified production result.

[Read source](https://x.com/meganreyno/status/2118401384160591988)

---

#### Scaling Git for Agentic Software Development

**Company:** openai  
**Industry:** Tech

OpenAI developed Pando, a Git-compatible backend for its rapidly growing monorepo, after Codex increased the volume of concurrent branches, pushes, merges, fetches, and CI activity beyond the capacity and reliability of its previous source-control system. Pando uses per-reference causal consistency, immutable packfiles in blob storage, horizontally scalable metadata, regional caching, and background compaction to scale writes and reads independently without changing Git workflows. OpenAI reports nearly fivefold lower median push latency, improved merge reliability, almost a petabyte of Git data delivered per day, and fetch and clone performance capable of saturating 10 Gbps links. Codex agents also contributed substantially to implementation, formal verification, testing, migration, and red-teaming, although the published performance comparisons include synthetic simulations and company-reported production results rather than independently verified benchmarks.

[Read source](https://openai.com/index/scaling-git-at-openai/)

---

#### Feedback-Driven Prompt Optimization for an Enterprise AI Assistant

**Company:** crypto_dot_com  
**Industry:** Finance

Crypto.com improved the reliability of its generative-AI assistant by combining a modular assistant architecture with an inference-time feedback loop for prompt optimization. Amazon Nova was used for instructional tasks and classification, while Claude 3.7 or DeepSeek-R1 analyzed errors and generated structured recommendations for improving prompts. Across 10 documented iterations, the reported classification accuracy increased from 60% to 94% on challenging cases, although the source does not provide independent validation, production traffic volumes, latency, cost, or safety metrics beyond the classification benchmark.

[Read source](https://aws.amazon.com/blogs/machine-learning/optimizing-enterprise-ai-assistants-how-crypto-com-uses-llm-reasoning-and-feedback-for-enhanced-efficiency/)

---

### Cool Use Cases

#### Trustworthy AI Agents for High-Stakes Decisions

**Company:** airbnb  
**Industry:** Other

Airbnb uses AI agents to support customer service and make trust-and-safety decisions that can affect hosts and guests, where plausible but inconsistent answers are not sufficient. Its production approach combines structured decisions with explicit reasons and abstention, small specialized agents, deterministic rules, resumable workflows, and tightly controlled MCP-based access to evidence. Code checks, recurring LLM-judge reviews, human escalation, and a separate-model consistency checker help identify unsafe or inconsistent decisions. The approach improves traceability and reviewability, while adding model-call cost and latency; the presentation also reports that the support assistant launched in the US in 2025, is live in more than 50 languages, and resolves 45% of interacting contacts without human involvement.

[Read source](https://www.youtube.com/watch?v=NUgaWmws0XQ)

---

### Tools & Infrastructure

#### Budgeted Permissions and Guardrails for Production Agents

**Company:** anthropic  
**Industry:** Tech

Anthropic’s internal CI and infrastructure teams addressed the risk of agents using broad credentials to make high-impact production changes. After an agent deleted roughly 200 workloads because a failed filter left its selector matching everything, the team’s approach was to bound agent authority with action-specific permissions, per-identity rate limits, aggregate monitoring trip wires, and human approval for changes that are difficult to undo. A proxy stamps each request with an identity the agent cannot choose, enabling enforcement and auditing across systems. The approach is intended to preserve useful autonomy while limiting blast radius; the account provides illustrative incidents and operational patterns, but no comparative or controlled evaluation.

[Read source](https://www.youtube.com/watch?v=rbjWzZK2LU0)

---

#### Local LLM Extraction for Kidney Cancer Research Databases

**Company:** cleveland_clinic  
**Industry:** Healthcare

Cleveland Clinic researchers evaluated a locally deployed, open-source LLM framework to reduce the manual effort of building structured kidney cancer research databases from clinical documentation. In a retrospective cohort of 8,366 patients, the system processed 130,509 notes and generated 136,425 data elements across 14 operative, pathology, and radiology variables. Agreement with a manually curated reference database was 97.5% overall, with pathology variables above 98% and Cohen’s κ greater than 0.90; manual review of disagreements favored the LLM for 10 of 14 variables. The results support the feasibility of this approach in a large academic health system, while the reported evaluation does not establish performance outside this setting or quantify labor savings.

[Read source](https://doi.org/10.1038/s41746-026-03179-z)

---

## Non-Technical Audience

Plain-language roundup: what was built, who built it, and what business outcome it produced.

### Research Highlights

#### Improving AI-Generated App Interfaces with Design Constraints and Iteration

**Company:** together_ai  
**Industry:** Tech

Together AI’s developer experience lead describes a workflow for making AI-built applications and landing pages feel more polished: codify common “AI slop” patterns as rules in a reusable design skill called Hallmark, provide models with visual references and detailed prompts, and iteratively refine the result—often with a faster, less expensive open model. Hallmark had been tried by more than 10,000 people, and the presenter showed examples where its outputs looked cleaner than one-shot generations without the skill. These are qualitative demonstrations and self-reported usage figures; the material does not provide controlled evaluation or evidence about production reliability.

[Read source](https://www.youtube.com/watch?v=7GMKdpLsxwU)

---

#### Production Evaluation for Enterprise Search and AI Assistant

**Company:** glean  
**Industry:** Tech

Glean built an evaluation and release workflow for enterprise search and its LLM-powered assistant, where generic retrieval benchmarks do not capture customer-specific corpora, permissions, connectors, and document signals. The system combines usage-derived and synthetic evaluation sets, offline search and chat metrics, LLM and agentic judges, controlled experiments, and production monitoring. The approach supports more informed ranking and assistant changes, but the case study reports no quantified improvement and notes ongoing challenges with synthetic-set saturation, noisy judgments, sparse user feedback, and reproducibility.

[Read source](https://www.youtube.com/watch?v=hzWv-apa4k4)

---

#### Scaling Autonomous Penetration Testing with GPT-5

**Company:** xbow  
**Industry:** Tech

XBOW integrated GPT-5 as the exploit-crafting engine in its autonomous penetration-testing platform after observing that the model’s isolated cybersecurity benchmark results understated its effectiveness within a specialized agent system. According to XBOW’s internal and limited real-world testing, the GPT-5-powered agent identified more vulnerabilities, required fewer iterations, produced fewer false positives for several vulnerability classes, and nearly doubled the number of unique targets hacked over the same limited period compared with a prior Sonnet/Gemini configuration. The reported gains appear to come from the combination of model capability, LLM-friendly security tools, specialized collaborating agents, scalable repeated testing, centralized coordination, and exploit validators rather than from the foundation model alone. The results are vendor-reported and should be interpreted cautiously because the evaluation design, target population, statistical significance, costs, and independent reproducibility are not provided.

[Read source](https://xbow.com/blog/gpt-5)

---

### Industry News

#### Enterprise Agent Platform for Safe Internal Software Delivery

**Company:** telus  
**Industry:** Telecommunications

TELUS built Gizmos, a Cloudflare-based internal platform that lets approximately 100,000 employees deploy AI-generated applications, agents, MCP servers, automations, and web apps without independently assembling identity, infrastructure, security, and deployment workflows. The platform provides SSO, role-based access controls, isolated application domains, on-demand storage, secret scanning, observability, status monitoring, and interfaces that support both technical and non-technical builders. After early problems with incompatible authentication, unmetered AI and OCR usage, poor scalability, database growth, limited visibility, framework churn, and AI-generated code bloat, TELUS iterated on the platform and reported adoption by approximately 15,000 users, nearly half a million monthly views, and about 10,000 monthly users at a later measurement point. These results are company-reported and demonstrate strong internal engagement, but the platform remains an evolving sandbox: sensitive-data handling, governance, agent identity, cost controls, and production-grade assurance were still being developed.

[Read source](https://www.youtube.com/watch?v=9DGeQ6AeL5o)

---

#### Agent-assisted Chromium patching and deployment

**Company:** browserbase  
**Industry:** Tech

Browserbase uses coding agents to help port its security, performance, and stealth patches across Chromium releases and to investigate upstream changes, regenerate patches, and run tests. The workflow combines documented patch intent, regression and application tests, pre-release upstream monitoring, reproducible builds, and canary deployment with runtime verification. Browserbase reports that upgrades that once took about a week can now be built and tested ahead of upstream releases; the account also describes build-system improvements, while noting that one linker optimization was reverted because it reduced browser startup performance.

[Read source](https://www.browserbase.com/blog/how-we-deploy-custom-chromium)

---

#### A Slack-Based AI Assistant for Engineering and Operations

**Company:** razorpay  
**Industry:** Finance

Razorpay built Slash, an AI assistant available through Slack, to help employees investigate production incidents, query internal technical information, review code and specifications, run tests, and raise pull requests. The company reports that in a recent week Slash completed 14,854 tasks and raised 2,150 PRs, of which 1,152 were merged; 45% of merged PRs reportedly shipped without human rework. It is also used by non-engineering teams for support triage, payment investigations, research, and analytics. The post describes rapid adoption and productivity improvements, but does not disclose the model, system architecture, evaluation methodology, or operational safeguards, so the results should be treated as company-reported rather than independently verified.

[Read source](https://x.com/shashank_kr/status/2056246734465253859)

---

#### Operationalizing Reinforcement Learning for LLM Post-Training

**Company:** datadog_/_adaptive_ml  
**Industry:** Tech

Datadog’s acquisition of Adaptive ML is presented as an effort to apply observability thinking to reinforcement-learning-based post-training for language models. The discussion frames post-training as a way to shape the capabilities of a pretrained model using reinforcement-learning environments, evaluation signals, human or machine-generated data, and iterative optimization, while cautioning that most organizations should not train a foundation model themselves. It emphasizes that synthetic data cannot substitute for missing knowledge or high-quality task definitions, and that successful post-training depends more on disciplined execution, measurement, and feedback loops than on a single algorithmic breakthrough. The source does not provide deployment metrics or independently verified evidence of business impact, so the case should be understood as an overview of an emerging LLMOps strategy rather than a quantified production result.

[Read source](https://x.com/meganreyno/status/2118401384160591988)

---

#### Scaling Git for Agentic Software Development

**Company:** openai  
**Industry:** Tech

OpenAI developed Pando, a Git-compatible backend for its rapidly growing monorepo, after Codex increased the volume of concurrent branches, pushes, merges, fetches, and CI activity beyond the capacity and reliability of its previous source-control system. Pando uses per-reference causal consistency, immutable packfiles in blob storage, horizontally scalable metadata, regional caching, and background compaction to scale writes and reads independently without changing Git workflows. OpenAI reports nearly fivefold lower median push latency, improved merge reliability, almost a petabyte of Git data delivered per day, and fetch and clone performance capable of saturating 10 Gbps links. Codex agents also contributed substantially to implementation, formal verification, testing, migration, and red-teaming, although the published performance comparisons include synthetic simulations and company-reported production results rather than independently verified benchmarks.

[Read source](https://openai.com/index/scaling-git-at-openai/)

---

#### Feedback-Driven Prompt Optimization for an Enterprise AI Assistant

**Company:** crypto_dot_com  
**Industry:** Finance

Crypto.com improved the reliability of its generative-AI assistant by combining a modular assistant architecture with an inference-time feedback loop for prompt optimization. Amazon Nova was used for instructional tasks and classification, while Claude 3.7 or DeepSeek-R1 analyzed errors and generated structured recommendations for improving prompts. Across 10 documented iterations, the reported classification accuracy increased from 60% to 94% on challenging cases, although the source does not provide independent validation, production traffic volumes, latency, cost, or safety metrics beyond the classification benchmark.

[Read source](https://aws.amazon.com/blogs/machine-learning/optimizing-enterprise-ai-assistants-how-crypto-com-uses-llm-reasoning-and-feedback-for-enhanced-efficiency/)

---

### Cool Use Cases

#### Trustworthy AI Agents for High-Stakes Decisions

**Company:** airbnb  
**Industry:** Other

Airbnb uses AI agents to support customer service and make trust-and-safety decisions that can affect hosts and guests, where plausible but inconsistent answers are not sufficient. Its production approach combines structured decisions with explicit reasons and abstention, small specialized agents, deterministic rules, resumable workflows, and tightly controlled MCP-based access to evidence. Code checks, recurring LLM-judge reviews, human escalation, and a separate-model consistency checker help identify unsafe or inconsistent decisions. The approach improves traceability and reviewability, while adding model-call cost and latency; the presentation also reports that the support assistant launched in the US in 2025, is live in more than 50 languages, and resolves 45% of interacting contacts without human involvement.

[Read source](https://www.youtube.com/watch?v=NUgaWmws0XQ)

---

### Tools & Infrastructure

#### Budgeted Permissions and Guardrails for Production Agents

**Company:** anthropic  
**Industry:** Tech

Anthropic’s internal CI and infrastructure teams addressed the risk of agents using broad credentials to make high-impact production changes. After an agent deleted roughly 200 workloads because a failed filter left its selector matching everything, the team’s approach was to bound agent authority with action-specific permissions, per-identity rate limits, aggregate monitoring trip wires, and human approval for changes that are difficult to undo. A proxy stamps each request with an identity the agent cannot choose, enabling enforcement and auditing across systems. The approach is intended to preserve useful autonomy while limiting blast radius; the account provides illustrative incidents and operational patterns, but no comparative or controlled evaluation.

[Read source](https://www.youtube.com/watch?v=rbjWzZK2LU0)

---

#### Local LLM Extraction for Kidney Cancer Research Databases

**Company:** cleveland_clinic  
**Industry:** Healthcare

Cleveland Clinic researchers evaluated a locally deployed, open-source LLM framework to reduce the manual effort of building structured kidney cancer research databases from clinical documentation. In a retrospective cohort of 8,366 patients, the system processed 130,509 notes and generated 136,425 data elements across 14 operative, pathology, and radiology variables. Agreement with a manually curated reference database was 97.5% overall, with pathology variables above 98% and Cohen’s κ greater than 0.90; manual review of disagreements favored the LLM for 10 of 14 variables. The results support the feasibility of this approach in a large academic health system, while the reported evaluation does not establish performance outside this setting or quantify labor savings.

[Read source](https://doi.org/10.1038/s41746-026-03179-z)

---

## Closing

Have a use case worth featuring next week? Reply to share it.
