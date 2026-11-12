# Weekly LLMOps Newsletter — 2026-11-12

A curated, audience-aware roundup of LLMOps case studies, production patterns, tools, and use cases. The same items appear below in two voices: one for engineers and one for business readers.

## Technical Audience

Engineering-flavoured roundup: tools, techniques, architectures, and production patterns from this week's items.

### Research Highlights

#### Recursive Agent Orchestration for Large-Scale M&A Diligence

**Company:** harvey  
**Industry:** Legal

Harvey and Baseten developed a recursive language model (RLM) harness to perform M&A diligence over data rooms containing up to 5,000 documents and 80 million tokens, a workload too large for a single conventional model context. A root model uses a Python REPL to query the data room, delegates bounded review tasks to parallel sub-agents, and assembles their findings into a cited diligence memo. On Harvey's synthetic LAB Diligence benchmark, the harness increased mean rubric-criteria pass rate across seven models from 23.3% to 62.4%, while reinforcement-learning post-training of a Qwen3.5-122B-A10B root improved held-out performance from 29.9% to 63.0%. The results are promising but remain research-stage: they rely on synthetic data, LLM-based judging, substantial generation cost and latency, and have not demonstrated near-perfect accuracy or broad production outcomes.

[Read source](https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence)

---

### Industry News

#### Scaling Governed Self-Service Analytics with an Agent Harness

**Company:** klaviyo  
**Industry:** Tech

Klaviyo scaled internal analytics from a specialist workflow to a self-service system used by hundreds of employees by placing agents behind a governed harness called KBI. The system combines a curated knowledge layer, structured caveats, deterministic SQL and access checks, dbt Semantic Layer metrics, a hosted MCP gateway, and a progressively less trusted data-access model. Klaviyo reports that about half of warehouse users now query through KBI and that most warehouse queries come from agents, although the account is self-reported and does not provide independent accuracy, latency, cost, or user-satisfaction measurements.

[Read source](https://klaviyo.tech/how-klaviyo-scaled-analytics-by-getting-out-of-the-way-01836b9164f3)

---

#### MicroVM Sandbox Infrastructure for Autonomous Coding Agents

**Company:** replit  
**Industry:** Tech

Replit rebuilt its long-running container-based sandbox platform around KVM-backed microVMs to provide stronger tenant isolation, persistent workspaces, cloud portability, and fast startup for increasingly autonomous agents. The new architecture combines Cloud Hypervisor, minimal guest kernels, in-guest containers, policy-controlled networking, credential brokers, eBPF and LSM monitoring, remote copy-on-write storage, and warm pools. Replit reports that the platform has been running in production for several months, supports agent workflows beyond code generation, acquires sandboxes in roughly 500 milliseconds, and enabled a disruption-free migration of hundreds of millions of projects; however, the article is primarily an engineering account of architecture and claimed operational outcomes rather than an independently audited evaluation of agent quality or security efficacy.

[Read source](https://frontier.replit.com/sandbox-engine-microvms-part-1/)

---

### Tools & Infrastructure

#### Evaluation and Observability for AI Agents at Scale

**Company:** whoop  
**Industry:** Healthcare

WHOOP built an evaluation and observability framework into its internal AI Studio after the number of production-oriented Agents grew beyond what manual testing and spreadsheet-based checks could support. The platform uses reusable synthetic member Personas, multimodal and conversational Input Sets, ground-truth labels, traditional and LLM-based metrics, trace-level analysis, production monitoring, and deployment gates. In a pre-launch Memory evaluation, it exposed an Agent that saved context for almost every interaction and rarely captured expiration dates; iterative testing subsequently improved alignment with expected save behavior and reduced unnecessary memories before the feature reached members. The approach provides a repeatable quality and safety process, although the reported results are internal, depend partly on authored ground truth and LLM-as-a-judge metrics, and do not by themselves establish real-world member impact.

[Read source](https://engineering.prod.whoop.com/ai-evaluation-framework/)

---

#### Recipe-Based LLM Agents for Proprietary Data Engineering

**Company:** meta  
**Industry:** Tech

Meta built DEmate, an internal AI assistant for data engineering workflows that require proprietary SQL dialects, orchestration systems, testing conventions, and code-review processes unavailable to general-purpose coding agents. DEmate uses approximately 70 structured recipes, progressive recipe chaining, context injection, deterministic generation steps, automated validation, and asynchronous integration with testing and CI systems. The system was integrated across Meta’s IDE, SQL, task-tracking, and analytics-agent surfaces and reportedly reached 3,500 weekly active users, thousands of automated diffs, and an 80% user acceptance rate for suggested code changes; however, the article provides limited details about evaluation methodology, baseline comparisons, failure rates, or production safety controls.

[Read source](https://medium.com/@AnalyticsAtMeta/how-we-built-demate-taming-llms-for-data-engineering-at-meta-d134e69637c5)

---

## Non-Technical Audience

Plain-language roundup: what was built, who built it, and what business outcome it produced.

### Research Highlights

#### Recursive Agent Orchestration for Large-Scale M&A Diligence

**Company:** harvey  
**Industry:** Legal

Harvey and Baseten developed a recursive language model (RLM) harness to perform M&A diligence over data rooms containing up to 5,000 documents and 80 million tokens, a workload too large for a single conventional model context. A root model uses a Python REPL to query the data room, delegates bounded review tasks to parallel sub-agents, and assembles their findings into a cited diligence memo. On Harvey's synthetic LAB Diligence benchmark, the harness increased mean rubric-criteria pass rate across seven models from 23.3% to 62.4%, while reinforcement-learning post-training of a Qwen3.5-122B-A10B root improved held-out performance from 29.9% to 63.0%. The results are promising but remain research-stage: they rely on synthetic data, LLM-based judging, substantial generation cost and latency, and have not demonstrated near-perfect accuracy or broad production outcomes.

[Read source](https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence)

---

### Industry News

#### Scaling Governed Self-Service Analytics with an Agent Harness

**Company:** klaviyo  
**Industry:** Tech

Klaviyo scaled internal analytics from a specialist workflow to a self-service system used by hundreds of employees by placing agents behind a governed harness called KBI. The system combines a curated knowledge layer, structured caveats, deterministic SQL and access checks, dbt Semantic Layer metrics, a hosted MCP gateway, and a progressively less trusted data-access model. Klaviyo reports that about half of warehouse users now query through KBI and that most warehouse queries come from agents, although the account is self-reported and does not provide independent accuracy, latency, cost, or user-satisfaction measurements.

[Read source](https://klaviyo.tech/how-klaviyo-scaled-analytics-by-getting-out-of-the-way-01836b9164f3)

---

#### MicroVM Sandbox Infrastructure for Autonomous Coding Agents

**Company:** replit  
**Industry:** Tech

Replit rebuilt its long-running container-based sandbox platform around KVM-backed microVMs to provide stronger tenant isolation, persistent workspaces, cloud portability, and fast startup for increasingly autonomous agents. The new architecture combines Cloud Hypervisor, minimal guest kernels, in-guest containers, policy-controlled networking, credential brokers, eBPF and LSM monitoring, remote copy-on-write storage, and warm pools. Replit reports that the platform has been running in production for several months, supports agent workflows beyond code generation, acquires sandboxes in roughly 500 milliseconds, and enabled a disruption-free migration of hundreds of millions of projects; however, the article is primarily an engineering account of architecture and claimed operational outcomes rather than an independently audited evaluation of agent quality or security efficacy.

[Read source](https://frontier.replit.com/sandbox-engine-microvms-part-1/)

---

### Tools & Infrastructure

#### Evaluation and Observability for AI Agents at Scale

**Company:** whoop  
**Industry:** Healthcare

WHOOP built an evaluation and observability framework into its internal AI Studio after the number of production-oriented Agents grew beyond what manual testing and spreadsheet-based checks could support. The platform uses reusable synthetic member Personas, multimodal and conversational Input Sets, ground-truth labels, traditional and LLM-based metrics, trace-level analysis, production monitoring, and deployment gates. In a pre-launch Memory evaluation, it exposed an Agent that saved context for almost every interaction and rarely captured expiration dates; iterative testing subsequently improved alignment with expected save behavior and reduced unnecessary memories before the feature reached members. The approach provides a repeatable quality and safety process, although the reported results are internal, depend partly on authored ground truth and LLM-as-a-judge metrics, and do not by themselves establish real-world member impact.

[Read source](https://engineering.prod.whoop.com/ai-evaluation-framework/)

---

#### Recipe-Based LLM Agents for Proprietary Data Engineering

**Company:** meta  
**Industry:** Tech

Meta built DEmate, an internal AI assistant for data engineering workflows that require proprietary SQL dialects, orchestration systems, testing conventions, and code-review processes unavailable to general-purpose coding agents. DEmate uses approximately 70 structured recipes, progressive recipe chaining, context injection, deterministic generation steps, automated validation, and asynchronous integration with testing and CI systems. The system was integrated across Meta’s IDE, SQL, task-tracking, and analytics-agent surfaces and reportedly reached 3,500 weekly active users, thousands of automated diffs, and an 80% user acceptance rate for suggested code changes; however, the article provides limited details about evaluation methodology, baseline comparisons, failure rates, or production safety controls.

[Read source](https://medium.com/@AnalyticsAtMeta/how-we-built-demate-taming-llms-for-data-engineering-at-meta-d134e69637c5)

---

## Closing

Have a use case worth featuring next week? Reply to share it.
