# Weekly LLMOps Newsletter — 2026-12-24

A curated, audience-aware roundup of LLMOps case studies, production patterns, tools, and use cases. The same items appear below in two voices: one for engineers and one for business readers.

## Technical Audience

Engineering-flavoured roundup: tools, techniques, architectures, and production patterns from this week's items.

### Research Highlights

#### Benchmarking Long-Horizon Legal AI Agents

**Company:** harvey  
**Industry:** Legal

Harvey developed and released the open-source Legal Agent Benchmark (LAB) to assess whether frontier models can complete complex legal tasks, and to make performance, agent behavior, cost, and latency more visible. On a holdout set scored against expert-curated rubrics requiring every criterion to pass, the leading tested model achieved a 7.1% all-pass rate; results also varied by practice area and model family. Analysis associated research coverage, post-draft validation, and revision with better scores, while the most capable configuration cost about $50.90 and took roughly 22 minutes per task. These findings inform agent design and deployment tradeoffs, but the benchmark is an evaluation program—not evidence that the reported configurations are already deployed in customer production workflows.

[Read source](https://www.harvey.ai/blog/legal-agent-benchmark-initial-results)

---

#### Autonomous ML Experimentation for Product Reranking

**Company:** shopify  
**Industry:** E-commerce

Shopify built Tangent, an agentic system that runs ML experimentation workflows on its Tangle pipeline platform, to help engineers iterate on a large product-reranking model. Tangent can analyze results, propose changes, modify pipelines, launch and monitor runs, and report findings; a Linux- and Kubernetes-based hosting platform provides persistent agent environments and routes service access through a proxy that keeps credentials out of agent containers. In the reported experiment, richer product features and additional, harder training data improved some recall-at-precision metrics, though results were mixed across thresholds and the article does not establish that the resulting model was deployed to production.

[Read source](https://www.linux.com/news/shopifys-tangle-and-tangent)

---

#### Measuring whether service knowledge improves coding-agent plans

**Company:** grab  
**Industry:** Tech

Grab built a versioned knowledge base for backend services to give coding agents context about code flows, configuration, risks, and past engineering decisions—information not readily available from source code alone. It tested the knowledge base by replaying 50 merged changes from a large backend service: paired agents planned against the same pre-merge code and scrubbed request, with only one agent receiving the knowledge-base skill, and an LLM grader scored plans against the merged diff. Across five agent stacks from three model providers, the knowledge base improved planning scores, with the largest gains for weaker baselines; however, the published results evaluate plans rather than successfully implemented or deployed code.

[Read source](https://engineering.grab.com/replaying-merged-changes-knowledge-base-coding-agents-better)

---

### Industry News

#### Agent-assisted platform engineering and cloud agent operations

**Company:** anthropic  
**Industry:** Tech

Anthropic faced rapidly growing request volume on a CPU-intensive Python API platform and wanted to offer reliable, secure cloud-based agents. It used Claude and coding agents to help migrate the API layer to Rust and build a managed-agent architecture, while shifting engineering workflows toward automated verification, risk-based review, and agent-assisted operations. The API rewrite took about five to six months and the redesigned agent system was reported to use roughly one-third the CPU of its initial design; these gains came with substantial human work in architecture, verification, cross-team coordination, and production accountability.

[Read source](https://www.youtube.com/watch?v=9oNvKMd7xJo)

---

#### Evaluating and Operating Agent Skills at Enterprise Scale

**Company:** uber  
**Industry:** Tech

Uber scaled its internal Markdown-based agent skills marketplace from one skill in October 2025 to more than 5,000 in a year, with over one million invocations in a month. To manage quality and portability across agent platforms, it built a shared distribution and configuration tool, tiered governance, Skill Workshop for authoring and evaluation, and OpenTelemetry-based usage measurement that omits prompts and file contents. Its evaluation program combines fixed golden cases, real prompts graded on agent trajectories, author-created cases, remote execution environments, ablation tests, and human feedback. Uber reports efficiency and quality gains for selected skills, while noting that non-deterministic models and subjective judgments make evaluation imperfect and that difficult, high-impact workflows remain an open challenge.

[Read source](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)

---

#### Scaling Personalized Video Advertising with Generative AI

**Company:** bark  
**Industry:** E-commerce

Bark’s manual social-ad production workflow took weeks and could not readily support creative variations for multiple customer segments. In collaboration with AWS, Bark developed an AI-assisted pipeline that uses Amazon Bedrock for audience analysis, creative development, and quality evaluation, and custom video-generation models hosted on SageMaker for assembling short ads, with human review at key approval points. The article reports that 15–30-second ads took about 12–15 minutes to generate and that experimental content scores were higher than those for Bark’s existing campaign library on the reported dimensions. The results are promising but remain experimental: the article does not report campaign performance or operating costs, and describes the solution as under business evaluation.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-bark-com-and-aws-collaborated-to-build-a-scalable-video-generation-solution/)

---

#### Combining Evaluation and Monitoring to Improve an AI System

**Company:** clay  
**Industry:** Tech

Clay is listed as using evaluations and monitoring to improve Claygent, its AI system. The available source identifies this production-improvement approach but gives no details about the underlying models, evaluation design, monitoring signals, deployment architecture, or measured results, so the scale and effectiveness of the improvements cannot be assessed from this material.

[Read source](https://blog.langchain.com/customers-clay/)

---

#### A Database-Backed Virtual Filesystem for Documentation Assistants

**Company:** mintlify  
**Industry:** Tech

Mintlify replaced slow, per-session sandbox provisioning for its documentation assistant with ChromaFs, a read-only virtual filesystem that maps shell commands to queries against its existing Chroma documentation index. Built with just-bash, it lets the assistant list and traverse documentation, retrieve complete pages from indexed chunks, and search efficiently using database filtering followed by in-memory matching. Mintlify reports reducing p90 session startup from about 46 seconds to about 100 milliseconds and avoiding additional per-conversation compute by reusing existing infrastructure; these are company-reported results, and the article does not provide independent benchmarks or detailed evaluation of retrieval quality and access-control behavior.

[Read source](https://www.mintlify.com/blog/how-we-built-a-virtual-filesystem-for-our-assistant)

---

#### AI-Assisted HIL/SIL Failure Triage and Test Generation

**Company:** cognition  
**Industry:** Automotive

Cognition reports deploying Devin across automotive hardware-in-the-loop (HIL) and software-in-the-loop (SIL) engineering workflows to address growing test and issue volumes. Scheduled and event-triggered agents analyze test outputs, logs, crash reports, and code; produce triage reports; and support requirement mapping, test generation, and HIL-to-SIL conversion. The company reports faster test development, higher test-generation throughput, and substantial time savings in customer deployments, but these figures are customer-specific and not independently validated in the article. Human review remains important, and broad regulatory interpretation and integration with proprietary HIL software are identified limitations.

[Read source](https://cognition.ai/blog/how-to-automate-failure-triages-and-10x-test-generation-what-weve-learned-deploying-ai-across-hilsil-workflows)

---

#### Scaling Engineering Through Agentic Development and Automated Review

**Company:** posthog  
**Industry:** Tech

PostHog increased its monthly pull-request volume while growing engineering headcount by only 10%, using coding agents and automation to accelerate implementation, CI follow-up, and code review. Agents opened about 70% of monorepo PRs, while StampHog combined deterministic checks with LLM review to approve a subset of lower-risk changes or escalate them to humans; separate browser-testing and PR-management agents further reduced review toil. PostHog reported 4,725 PRs shipped in June 2026, 20% of PRs approved by StampHog, and stable service reliability, but these are company-reported results and do not establish that agent use alone caused the throughput gains or prove code quality across all changes.

[Read source](https://posthog.com/blog/10k-prs-a-month)

---

#### Scaling Agentic Go-to-Market Workflows

**Company:** clay  
**Industry:** Tech

Clay uses production LLM agents to research, enrich, qualify, and act on company and contact data for go-to-market teams. Its earlier table-based agents, which search the public web and return structured results, have been rebuilt alongside Sculptor, an agent that can use a CLI in a cloud sandbox to compose workflows from Clay’s platform capabilities. The company has added tracing, evaluation, throttling, and a shared data-context layer as usage and workload complexity have grown. Clay reports that the newer agent is more expressive and that users are adopting workflows, but it has not yet established systematic measures tying agent-built campaigns to downstream outcomes such as prospect responses.

[Read source](https://www.youtube.com/watch?v=qjPcaZf_plo)

---

#### Scaling AI Customer Service and AI-Native Software Delivery

**Company:** intercom  
**Industry:** Tech

Intercom responded to slowing growth and the ability of generative AI to automate customer support by building Finn, an AI customer service product, and iterating on it through an experimentation-focused development process. Finn grew to handle roughly one million customer-service resolutions per week, with thousands of companies using it; Intercom also reports developing specialized models that outperform general-purpose models. In parallel, the company reorganized software development around a centrally supported coding-agent workflow, shared agent skills, usage telemetry, and changes to review and deployment processes. Intercom reports rapid adoption and increased engineering throughput, while noting that the productivity goal and process are still evolving and that code generation alone does not remove downstream bottlenecks.

[Read source](http://www.youtube.com/watch?v=2pJ7O0bvNYI)

---

#### Evaluating and Improving an Internal Analytics Agent

**Company:** grab  
**Industry:** Tech

Grab built an analytics agent on its internal BriX platform to answer fulfilment-metric questions from teams across its delivery and mobility marketplace, using reviewed context documents and certified data sources. To address confident but potentially incorrect answers, analysts created a golden-question evaluation set with explicit answer contracts, failure triage to accountable owners, and human approval of changes. Correctness rose from 15.1% on the initial 119-question set to 91.4% four months later, although the exam and agent changed during that period, so the improvement is not a controlled comparison. Separate experiments also indicated that restructuring one topic’s documents reduced token use and tool calls without changing its pass count in that run.

[Read source](https://engineering.grab.com/part-1-grading-an-analytics-agent)

---

#### Evaluating an Internal IT Support Agent

**Company:** openai  
**Industry:** Tech

OpenAI describes an internal IT agent that handles hundreds of IT tickets daily, including hardware replacements, access management, and software requests. The agent was initially built with the Agents SDK, tools, skills, and an approval mechanism. OpenAI’s evaluation approach is an iterative loop: inspect real traces, group recurring errors, improve the harness, create focused tests based on information available at each step, calibrate automated judges against human labels, and rerun evaluations on fresh traces. The source gives no quantitative evaluation results or detailed implementation and model specifications, so the effectiveness and limits of the system cannot be independently assessed from this account.

[Read source](https://x.com/sahkho/status/2131060501841113418)

---

#### A Confidence-Gated Cascade for Synopsis Factuality Checking

**Company:** netflix  
**Industry:** Media & Entertainment

Netflix needed to check the factuality of show- and episode-level synopses at scale, including errors that are technically true but create a misleading impression. It replaced repeated long-context holistic model calls with a cascade using specialized literal and implicature judges, confidence-based escalation, and targeted secondary checks of uncertain reasoning. On its custom benchmark, the system increased Recall-FAIL from 0.77 to 0.86, improved overlap between model and human rationales from about 69% to about 82%, and reduced show-level evaluation cost by 52.4%; the reported episode-level cascade with summaries cost 15% less than the existing no-summary holistic pipeline. Median latency increased, though Netflix reports it remained within an acceptable range.

[Read source](https://netflixtechblog.com/fact-checking-at-scale-building-a-more-accurate-and-efficient-synopsis-factuality-system-d7d85859d808)

---

#### CPU Infrastructure and Benchmarking for Agentic AI

**Company:** arm  
**Industry:** Tech

Arm frames agentic AI as a shift from isolated model requests to stateful workflows that plan, call tools, coordinate agents, and execute code or other actions across cloud and edge systems. Its proposed infrastructure approach emphasizes CPUs for orchestration, state and context management, sandboxed tool execution, cloud-native services, and keeping AI accelerators utilized, with model reasoning split between CPUs and accelerators. Arm describes a benchmarking framework developed with industry partners and reports a per-rack performance result for its AGI CPU against a competitor, but the presentation provides limited benchmark methodology or independent validation; the framework is positioned as an initial proposal rather than an established industry standard.

[Read source](https://www.youtube.com/watch?v=dECG1NNfK80)

---

#### Agent-Assisted Inference Infrastructure Optimization

**Company:** z_ai  
**Industry:** Tech

Z AI used its GLM-5.3-powered Infra Agent, working with engineers and a structured experimental environment, to build and optimize the production inference service for GLM-5.3-Flash on a cluster of more than 100,000 Chinese-made AI accelerators. The team supplied attributable feedback through correctness tests, microbenchmarks, runtime traces, logs, and end-to-end benchmarks, enabling the agent to diagnose numerical and concurrency bugs and optimize kernels. Z AI reports that the system reached production readiness in under two weeks and achieved roughly 3× end-to-end throughput versus its initial baseline; the account is company-reported and does not provide independent verification or detailed workload and cost methodology.

[Read source](https://z.ai/blog/glm-built-its-inference-infrastructure)

---

#### AI-Assisted Performance Optimization for Web and Desktop Apps

**Company:** anthropic  
**Industry:** Tech

Anthropic used an internal Claude agent in Slack to investigate and improve performance across claude.ai and the Claude desktop app. The agent analyzed telemetry, built and ran benchmarks, proposed code changes, and monitored deployments, while engineers set priorities, reviewed every change, and controlled rollouts. Anthropic reports that thirteen p75 measurements across four core journeys improved by a 3.1× geometric mean over a two-week sprint, with more than 3,000 changes merged and no customer-facing incidents or rollbacks. The results are company-reported; the approach depended on human review and safeguards, and some lab metrics were retained only when they correlated with real-world performance.

[Read source](https://claude.dev/blog/how-we-made-claude-ai-faster)

---

### Cool Use Cases

#### Automating Flaky-Test Investigation with an Iterative AI Agent

**Company:** gumroad  
**Industry:** E-commerce

Gumroad used Gumclaw, its OpenClaw-based team assistant, with an open-source autoresearch plugin to investigate flaky tests by repeatedly proposing code changes and running the test suite in CI. Over one week, the reported results were 206 commits, 94 CI runs, and 13 merged PRs addressing 13 flaky tests, along with discovery of a file-ID remapping bug. The account describes a promising way to automate repetitive test-debugging work, but does not specify the LLM, safeguards, or statistical criteria used to establish that each fix was reliable.

[Read source](https://gianfrancopiana.com/blog/autoresearch-flaky-tests)

---

#### Context Engineering for a Faster, Lower-Cost Scheduling Assistant

**Company:** wix  
**Industry:** Tech

Wix improved how its AI scheduling assistant resolves vague contact references such as “Schedule a meeting with Jake” by moving candidate selection and data preparation out of the LLM and into a deterministic context-engineering pipeline. The pipeline normalizes contact and interaction data, ranks candidates, represents them with readable slugs, and sends a compact shortlist to Gemini Flash 2.0 with instructions to return a minimal JSON decision. In tests of 150 mock requests per run in Wix’s Evaluation Center, Wix reports about a 96% reduction in context tokens, a 45.8% reduction in average duration, and an average cost reduction of approximately 23.2× versus its raw-context baseline. The post does not provide detailed accuracy results or enough methodology to independently validate the comparisons.

[Read source](https://www.wix.engineering/post/the-art-behind-better-ai-how-we-achieved-a-46-speed-boost-and-23-cost-reduction)

---

### Tools & Infrastructure

#### An Enterprise Assembly Line for Governed AI Agents

**Company:** jpmorgan_chase  
**Industry:** Finance

JPMorgan Chase developed Jarvis to address the time and governance burden of building AI agents within a financial institution’s existing infrastructure and controls. Rather than creating each agent from scratch, Jarvis provides a reusable, composable development and operations framework for agent skills, enterprise security, integration, deployment, monitoring, and evaluation. The approach combines offline and online evaluations, tracing, ongoing performance monitoring, and human subject-matter-expert review to support agents in production and improve them over time. The presenters report reducing the effort to build an agent from months to minutes and describe a move from one agent to a fleet, but provide no independent benchmarks or detailed deployment metrics.

[Read source](https://www.youtube.com/watch?v=VpHYPfvfy0o)

---

#### Observability and Evaluation for Distributed Coding-Agent Skills

**Company:** langfuse  
**Industry:** Tech

Langfuse built an engineering loop for improving its coding-agent skill, which is used both by Halo in the Langfuse app and by external agents where Langfuse cannot directly observe execution. It combines production traces and user feedback with versioned skill bundles, offline task suites, and isolated Harbor runs on Modal across Claude Code, Codex, and Cursor. The setup links skill versions to traces and verifier scores, supports staged comparisons before release, and enables rollback or rollout without redeploying Halo. Langfuse reports an average of 2,136 unique daily clones of its skills repository, but the text does not quantify task-quality gains and notes that external-agent usage remains only partially observable.

[Read source](https://langfuse.com/blog/2026-12-03-engineering-the-langfuse-skill)

---

#### Risk-Based Agentic Code Review and Verification

**Company:** block  
**Industry:** Tech

Block developed an AI-assisted code review system to help verify the growing volume of code authored by software agents, while preserving human responsibility for changes that reach production. The system evaluates multiple specialized reviewers against a corpus of expert-reviewed changes, filters their findings through coordinator and judge agents, and routes changes to more or less costly review based on risk. Block reports that using six reviewers increased recall for high-severity issues from 32% to 50% compared with one reviewer, while its precision-first approach aims to limit false positives and protect reviewer attention. The approach remains a tradeoff: lower-severity issues may be missed, multi-model review can be expensive, and some changes still require human inspection.

[Read source](https://www.youtube.com/watch?v=f6OVURAlYXI)

---

#### Out-of-Band Capture for Production GenAI Requests

**Company:** netflix  
**Industry:** Media & Entertainment

Netflix needed to analyze the prompts, multimodal inputs, model responses, and tool calls flowing through its GenAI gateways, since ordinary operational metrics cannot show what an interaction contains. It built a format-agnostic capture pipeline at the Envoy-based service mesh layer, with fail-open processing to protect serving availability. After an initial on-host design exposed resource, durability, streaming, and payload-size limits, Netflix moved payload-heavy processing to a dedicated data logging cluster that assembles interactions, stores oversized content in object storage, and sends normalized events through DataMesh to Iceberg for offline analysis. The post describes the architecture and tradeoffs but reports no quantified improvement in model quality, cost, or reliability.

[Read source](https://netflixtechblog.medium.com/how-netflix-sees-inside-genai-requests-09a835d6335a)

---

#### Operationalizing a Multi-Agent DevOps Incident Response System

**Company:** aws  
**Industry:** Tech

AWS describes how it is moving its DevOps Agent beyond a working prototype toward more reliable production incident investigation. The agent uses a lead agent to plan investigations and delegate context-heavy tasks to specialized sub-agents; the team’s improvement process combines rubric-based LLM evaluations, trace-based trajectory analysis, faster local and isolated testing, controlled baseline comparisons, and regular review of production samples. The article presents these practices as a way to identify failures and reduce regressions, but does not report quantified improvements or claim that the approach eliminates the challenges of evaluating agents across varied customer environments.

[Read source](https://efekarakus.com/2026/01/17/from-ai-agent-prototype-to-product.html)

---

## Non-Technical Audience

Plain-language roundup: what was built, who built it, and what business outcome it produced.

### Research Highlights

#### Benchmarking Long-Horizon Legal AI Agents

**Company:** harvey  
**Industry:** Legal

Harvey developed and released the open-source Legal Agent Benchmark (LAB) to assess whether frontier models can complete complex legal tasks, and to make performance, agent behavior, cost, and latency more visible. On a holdout set scored against expert-curated rubrics requiring every criterion to pass, the leading tested model achieved a 7.1% all-pass rate; results also varied by practice area and model family. Analysis associated research coverage, post-draft validation, and revision with better scores, while the most capable configuration cost about $50.90 and took roughly 22 minutes per task. These findings inform agent design and deployment tradeoffs, but the benchmark is an evaluation program—not evidence that the reported configurations are already deployed in customer production workflows.

[Read source](https://www.harvey.ai/blog/legal-agent-benchmark-initial-results)

---

#### Autonomous ML Experimentation for Product Reranking

**Company:** shopify  
**Industry:** E-commerce

Shopify built Tangent, an agentic system that runs ML experimentation workflows on its Tangle pipeline platform, to help engineers iterate on a large product-reranking model. Tangent can analyze results, propose changes, modify pipelines, launch and monitor runs, and report findings; a Linux- and Kubernetes-based hosting platform provides persistent agent environments and routes service access through a proxy that keeps credentials out of agent containers. In the reported experiment, richer product features and additional, harder training data improved some recall-at-precision metrics, though results were mixed across thresholds and the article does not establish that the resulting model was deployed to production.

[Read source](https://www.linux.com/news/shopifys-tangle-and-tangent)

---

#### Measuring whether service knowledge improves coding-agent plans

**Company:** grab  
**Industry:** Tech

Grab built a versioned knowledge base for backend services to give coding agents context about code flows, configuration, risks, and past engineering decisions—information not readily available from source code alone. It tested the knowledge base by replaying 50 merged changes from a large backend service: paired agents planned against the same pre-merge code and scrubbed request, with only one agent receiving the knowledge-base skill, and an LLM grader scored plans against the merged diff. Across five agent stacks from three model providers, the knowledge base improved planning scores, with the largest gains for weaker baselines; however, the published results evaluate plans rather than successfully implemented or deployed code.

[Read source](https://engineering.grab.com/replaying-merged-changes-knowledge-base-coding-agents-better)

---

### Industry News

#### Agent-assisted platform engineering and cloud agent operations

**Company:** anthropic  
**Industry:** Tech

Anthropic faced rapidly growing request volume on a CPU-intensive Python API platform and wanted to offer reliable, secure cloud-based agents. It used Claude and coding agents to help migrate the API layer to Rust and build a managed-agent architecture, while shifting engineering workflows toward automated verification, risk-based review, and agent-assisted operations. The API rewrite took about five to six months and the redesigned agent system was reported to use roughly one-third the CPU of its initial design; these gains came with substantial human work in architecture, verification, cross-team coordination, and production accountability.

[Read source](https://www.youtube.com/watch?v=9oNvKMd7xJo)

---

#### Evaluating and Operating Agent Skills at Enterprise Scale

**Company:** uber  
**Industry:** Tech

Uber scaled its internal Markdown-based agent skills marketplace from one skill in October 2025 to more than 5,000 in a year, with over one million invocations in a month. To manage quality and portability across agent platforms, it built a shared distribution and configuration tool, tiered governance, Skill Workshop for authoring and evaluation, and OpenTelemetry-based usage measurement that omits prompts and file contents. Its evaluation program combines fixed golden cases, real prompts graded on agent trajectories, author-created cases, remote execution environments, ablation tests, and human feedback. Uber reports efficiency and quality gains for selected skills, while noting that non-deterministic models and subjective judgments make evaluation imperfect and that difficult, high-impact workflows remain an open challenge.

[Read source](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)

---

#### Scaling Personalized Video Advertising with Generative AI

**Company:** bark  
**Industry:** E-commerce

Bark’s manual social-ad production workflow took weeks and could not readily support creative variations for multiple customer segments. In collaboration with AWS, Bark developed an AI-assisted pipeline that uses Amazon Bedrock for audience analysis, creative development, and quality evaluation, and custom video-generation models hosted on SageMaker for assembling short ads, with human review at key approval points. The article reports that 15–30-second ads took about 12–15 minutes to generate and that experimental content scores were higher than those for Bark’s existing campaign library on the reported dimensions. The results are promising but remain experimental: the article does not report campaign performance or operating costs, and describes the solution as under business evaluation.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-bark-com-and-aws-collaborated-to-build-a-scalable-video-generation-solution/)

---

#### Combining Evaluation and Monitoring to Improve an AI System

**Company:** clay  
**Industry:** Tech

Clay is listed as using evaluations and monitoring to improve Claygent, its AI system. The available source identifies this production-improvement approach but gives no details about the underlying models, evaluation design, monitoring signals, deployment architecture, or measured results, so the scale and effectiveness of the improvements cannot be assessed from this material.

[Read source](https://blog.langchain.com/customers-clay/)

---

#### A Database-Backed Virtual Filesystem for Documentation Assistants

**Company:** mintlify  
**Industry:** Tech

Mintlify replaced slow, per-session sandbox provisioning for its documentation assistant with ChromaFs, a read-only virtual filesystem that maps shell commands to queries against its existing Chroma documentation index. Built with just-bash, it lets the assistant list and traverse documentation, retrieve complete pages from indexed chunks, and search efficiently using database filtering followed by in-memory matching. Mintlify reports reducing p90 session startup from about 46 seconds to about 100 milliseconds and avoiding additional per-conversation compute by reusing existing infrastructure; these are company-reported results, and the article does not provide independent benchmarks or detailed evaluation of retrieval quality and access-control behavior.

[Read source](https://www.mintlify.com/blog/how-we-built-a-virtual-filesystem-for-our-assistant)

---

#### AI-Assisted HIL/SIL Failure Triage and Test Generation

**Company:** cognition  
**Industry:** Automotive

Cognition reports deploying Devin across automotive hardware-in-the-loop (HIL) and software-in-the-loop (SIL) engineering workflows to address growing test and issue volumes. Scheduled and event-triggered agents analyze test outputs, logs, crash reports, and code; produce triage reports; and support requirement mapping, test generation, and HIL-to-SIL conversion. The company reports faster test development, higher test-generation throughput, and substantial time savings in customer deployments, but these figures are customer-specific and not independently validated in the article. Human review remains important, and broad regulatory interpretation and integration with proprietary HIL software are identified limitations.

[Read source](https://cognition.ai/blog/how-to-automate-failure-triages-and-10x-test-generation-what-weve-learned-deploying-ai-across-hilsil-workflows)

---

#### Scaling Engineering Through Agentic Development and Automated Review

**Company:** posthog  
**Industry:** Tech

PostHog increased its monthly pull-request volume while growing engineering headcount by only 10%, using coding agents and automation to accelerate implementation, CI follow-up, and code review. Agents opened about 70% of monorepo PRs, while StampHog combined deterministic checks with LLM review to approve a subset of lower-risk changes or escalate them to humans; separate browser-testing and PR-management agents further reduced review toil. PostHog reported 4,725 PRs shipped in June 2026, 20% of PRs approved by StampHog, and stable service reliability, but these are company-reported results and do not establish that agent use alone caused the throughput gains or prove code quality across all changes.

[Read source](https://posthog.com/blog/10k-prs-a-month)

---

#### Scaling Agentic Go-to-Market Workflows

**Company:** clay  
**Industry:** Tech

Clay uses production LLM agents to research, enrich, qualify, and act on company and contact data for go-to-market teams. Its earlier table-based agents, which search the public web and return structured results, have been rebuilt alongside Sculptor, an agent that can use a CLI in a cloud sandbox to compose workflows from Clay’s platform capabilities. The company has added tracing, evaluation, throttling, and a shared data-context layer as usage and workload complexity have grown. Clay reports that the newer agent is more expressive and that users are adopting workflows, but it has not yet established systematic measures tying agent-built campaigns to downstream outcomes such as prospect responses.

[Read source](https://www.youtube.com/watch?v=qjPcaZf_plo)

---

#### Scaling AI Customer Service and AI-Native Software Delivery

**Company:** intercom  
**Industry:** Tech

Intercom responded to slowing growth and the ability of generative AI to automate customer support by building Finn, an AI customer service product, and iterating on it through an experimentation-focused development process. Finn grew to handle roughly one million customer-service resolutions per week, with thousands of companies using it; Intercom also reports developing specialized models that outperform general-purpose models. In parallel, the company reorganized software development around a centrally supported coding-agent workflow, shared agent skills, usage telemetry, and changes to review and deployment processes. Intercom reports rapid adoption and increased engineering throughput, while noting that the productivity goal and process are still evolving and that code generation alone does not remove downstream bottlenecks.

[Read source](http://www.youtube.com/watch?v=2pJ7O0bvNYI)

---

#### Evaluating and Improving an Internal Analytics Agent

**Company:** grab  
**Industry:** Tech

Grab built an analytics agent on its internal BriX platform to answer fulfilment-metric questions from teams across its delivery and mobility marketplace, using reviewed context documents and certified data sources. To address confident but potentially incorrect answers, analysts created a golden-question evaluation set with explicit answer contracts, failure triage to accountable owners, and human approval of changes. Correctness rose from 15.1% on the initial 119-question set to 91.4% four months later, although the exam and agent changed during that period, so the improvement is not a controlled comparison. Separate experiments also indicated that restructuring one topic’s documents reduced token use and tool calls without changing its pass count in that run.

[Read source](https://engineering.grab.com/part-1-grading-an-analytics-agent)

---

#### Evaluating an Internal IT Support Agent

**Company:** openai  
**Industry:** Tech

OpenAI describes an internal IT agent that handles hundreds of IT tickets daily, including hardware replacements, access management, and software requests. The agent was initially built with the Agents SDK, tools, skills, and an approval mechanism. OpenAI’s evaluation approach is an iterative loop: inspect real traces, group recurring errors, improve the harness, create focused tests based on information available at each step, calibrate automated judges against human labels, and rerun evaluations on fresh traces. The source gives no quantitative evaluation results or detailed implementation and model specifications, so the effectiveness and limits of the system cannot be independently assessed from this account.

[Read source](https://x.com/sahkho/status/2131060501841113418)

---

#### A Confidence-Gated Cascade for Synopsis Factuality Checking

**Company:** netflix  
**Industry:** Media & Entertainment

Netflix needed to check the factuality of show- and episode-level synopses at scale, including errors that are technically true but create a misleading impression. It replaced repeated long-context holistic model calls with a cascade using specialized literal and implicature judges, confidence-based escalation, and targeted secondary checks of uncertain reasoning. On its custom benchmark, the system increased Recall-FAIL from 0.77 to 0.86, improved overlap between model and human rationales from about 69% to about 82%, and reduced show-level evaluation cost by 52.4%; the reported episode-level cascade with summaries cost 15% less than the existing no-summary holistic pipeline. Median latency increased, though Netflix reports it remained within an acceptable range.

[Read source](https://netflixtechblog.com/fact-checking-at-scale-building-a-more-accurate-and-efficient-synopsis-factuality-system-d7d85859d808)

---

#### CPU Infrastructure and Benchmarking for Agentic AI

**Company:** arm  
**Industry:** Tech

Arm frames agentic AI as a shift from isolated model requests to stateful workflows that plan, call tools, coordinate agents, and execute code or other actions across cloud and edge systems. Its proposed infrastructure approach emphasizes CPUs for orchestration, state and context management, sandboxed tool execution, cloud-native services, and keeping AI accelerators utilized, with model reasoning split between CPUs and accelerators. Arm describes a benchmarking framework developed with industry partners and reports a per-rack performance result for its AGI CPU against a competitor, but the presentation provides limited benchmark methodology or independent validation; the framework is positioned as an initial proposal rather than an established industry standard.

[Read source](https://www.youtube.com/watch?v=dECG1NNfK80)

---

#### Agent-Assisted Inference Infrastructure Optimization

**Company:** z_ai  
**Industry:** Tech

Z AI used its GLM-5.3-powered Infra Agent, working with engineers and a structured experimental environment, to build and optimize the production inference service for GLM-5.3-Flash on a cluster of more than 100,000 Chinese-made AI accelerators. The team supplied attributable feedback through correctness tests, microbenchmarks, runtime traces, logs, and end-to-end benchmarks, enabling the agent to diagnose numerical and concurrency bugs and optimize kernels. Z AI reports that the system reached production readiness in under two weeks and achieved roughly 3× end-to-end throughput versus its initial baseline; the account is company-reported and does not provide independent verification or detailed workload and cost methodology.

[Read source](https://z.ai/blog/glm-built-its-inference-infrastructure)

---

#### AI-Assisted Performance Optimization for Web and Desktop Apps

**Company:** anthropic  
**Industry:** Tech

Anthropic used an internal Claude agent in Slack to investigate and improve performance across claude.ai and the Claude desktop app. The agent analyzed telemetry, built and ran benchmarks, proposed code changes, and monitored deployments, while engineers set priorities, reviewed every change, and controlled rollouts. Anthropic reports that thirteen p75 measurements across four core journeys improved by a 3.1× geometric mean over a two-week sprint, with more than 3,000 changes merged and no customer-facing incidents or rollbacks. The results are company-reported; the approach depended on human review and safeguards, and some lab metrics were retained only when they correlated with real-world performance.

[Read source](https://claude.dev/blog/how-we-made-claude-ai-faster)

---

### Cool Use Cases

#### Automating Flaky-Test Investigation with an Iterative AI Agent

**Company:** gumroad  
**Industry:** E-commerce

Gumroad used Gumclaw, its OpenClaw-based team assistant, with an open-source autoresearch plugin to investigate flaky tests by repeatedly proposing code changes and running the test suite in CI. Over one week, the reported results were 206 commits, 94 CI runs, and 13 merged PRs addressing 13 flaky tests, along with discovery of a file-ID remapping bug. The account describes a promising way to automate repetitive test-debugging work, but does not specify the LLM, safeguards, or statistical criteria used to establish that each fix was reliable.

[Read source](https://gianfrancopiana.com/blog/autoresearch-flaky-tests)

---

#### Context Engineering for a Faster, Lower-Cost Scheduling Assistant

**Company:** wix  
**Industry:** Tech

Wix improved how its AI scheduling assistant resolves vague contact references such as “Schedule a meeting with Jake” by moving candidate selection and data preparation out of the LLM and into a deterministic context-engineering pipeline. The pipeline normalizes contact and interaction data, ranks candidates, represents them with readable slugs, and sends a compact shortlist to Gemini Flash 2.0 with instructions to return a minimal JSON decision. In tests of 150 mock requests per run in Wix’s Evaluation Center, Wix reports about a 96% reduction in context tokens, a 45.8% reduction in average duration, and an average cost reduction of approximately 23.2× versus its raw-context baseline. The post does not provide detailed accuracy results or enough methodology to independently validate the comparisons.

[Read source](https://www.wix.engineering/post/the-art-behind-better-ai-how-we-achieved-a-46-speed-boost-and-23-cost-reduction)

---

### Tools & Infrastructure

#### An Enterprise Assembly Line for Governed AI Agents

**Company:** jpmorgan_chase  
**Industry:** Finance

JPMorgan Chase developed Jarvis to address the time and governance burden of building AI agents within a financial institution’s existing infrastructure and controls. Rather than creating each agent from scratch, Jarvis provides a reusable, composable development and operations framework for agent skills, enterprise security, integration, deployment, monitoring, and evaluation. The approach combines offline and online evaluations, tracing, ongoing performance monitoring, and human subject-matter-expert review to support agents in production and improve them over time. The presenters report reducing the effort to build an agent from months to minutes and describe a move from one agent to a fleet, but provide no independent benchmarks or detailed deployment metrics.

[Read source](https://www.youtube.com/watch?v=VpHYPfvfy0o)

---

#### Observability and Evaluation for Distributed Coding-Agent Skills

**Company:** langfuse  
**Industry:** Tech

Langfuse built an engineering loop for improving its coding-agent skill, which is used both by Halo in the Langfuse app and by external agents where Langfuse cannot directly observe execution. It combines production traces and user feedback with versioned skill bundles, offline task suites, and isolated Harbor runs on Modal across Claude Code, Codex, and Cursor. The setup links skill versions to traces and verifier scores, supports staged comparisons before release, and enables rollback or rollout without redeploying Halo. Langfuse reports an average of 2,136 unique daily clones of its skills repository, but the text does not quantify task-quality gains and notes that external-agent usage remains only partially observable.

[Read source](https://langfuse.com/blog/2026-12-03-engineering-the-langfuse-skill)

---

#### Risk-Based Agentic Code Review and Verification

**Company:** block  
**Industry:** Tech

Block developed an AI-assisted code review system to help verify the growing volume of code authored by software agents, while preserving human responsibility for changes that reach production. The system evaluates multiple specialized reviewers against a corpus of expert-reviewed changes, filters their findings through coordinator and judge agents, and routes changes to more or less costly review based on risk. Block reports that using six reviewers increased recall for high-severity issues from 32% to 50% compared with one reviewer, while its precision-first approach aims to limit false positives and protect reviewer attention. The approach remains a tradeoff: lower-severity issues may be missed, multi-model review can be expensive, and some changes still require human inspection.

[Read source](https://www.youtube.com/watch?v=f6OVURAlYXI)

---

#### Out-of-Band Capture for Production GenAI Requests

**Company:** netflix  
**Industry:** Media & Entertainment

Netflix needed to analyze the prompts, multimodal inputs, model responses, and tool calls flowing through its GenAI gateways, since ordinary operational metrics cannot show what an interaction contains. It built a format-agnostic capture pipeline at the Envoy-based service mesh layer, with fail-open processing to protect serving availability. After an initial on-host design exposed resource, durability, streaming, and payload-size limits, Netflix moved payload-heavy processing to a dedicated data logging cluster that assembles interactions, stores oversized content in object storage, and sends normalized events through DataMesh to Iceberg for offline analysis. The post describes the architecture and tradeoffs but reports no quantified improvement in model quality, cost, or reliability.

[Read source](https://netflixtechblog.medium.com/how-netflix-sees-inside-genai-requests-09a835d6335a)

---

#### Operationalizing a Multi-Agent DevOps Incident Response System

**Company:** aws  
**Industry:** Tech

AWS describes how it is moving its DevOps Agent beyond a working prototype toward more reliable production incident investigation. The agent uses a lead agent to plan investigations and delegate context-heavy tasks to specialized sub-agents; the team’s improvement process combines rubric-based LLM evaluations, trace-based trajectory analysis, faster local and isolated testing, controlled baseline comparisons, and regular review of production samples. The article presents these practices as a way to identify failures and reduce regressions, but does not report quantified improvements or claim that the approach eliminates the challenges of evaluating agents across varied customer environments.

[Read source](https://efekarakus.com/2026/01/17/from-ai-agent-prototype-to-product.html)

---

## Closing

Have a use case worth featuring next week? Reply to share it.
