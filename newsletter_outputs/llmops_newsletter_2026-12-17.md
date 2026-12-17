# Weekly LLMOps Newsletter — 2026-12-17

A curated, audience-aware roundup of LLMOps case studies, production patterns, tools, and use cases. The same items appear below in two voices: one for engineers and one for business readers.

## Technical Audience

Engineering-flavoured roundup: tools, techniques, architectures, and production patterns from this week's items.

### Research Highlights

#### Building a Production Agent Platform for Fintech Operations and Software Delivery

**Company:** ramp  
**Industry:** Finance

Ramp built an internal AI platform to apply LLMs across fintech product workflows and software engineering, where reliability, cost control, and access to company data are important constraints. Its systems include a cross-provider model router, a managed agent runtime, and agents for coding, review, testing, support, and employee workflows. Ramp reports that these tools support high-volume engineering automation and are used across the company; however, it does not provide independently validated productivity or business-outcome measurements, and it retains human ownership of code changes and risk-sensitive decisions.

[Read source](https://www.youtube.com/watch?v=wFj0jbgSJmU)

---

#### Agent-Generated Monitoring and Self-Maintenance for Production Software

**Company:** ramp  
**Industry:** Finance

Ramp built an agentic maintenance system for Ramp Sheets to detect production regressions, reproduce them in a sandbox, and prepare fixes for engineer review. A background coding agent generates Datadog monitors from merged code changes, then investigates alerts, tunes or removes noisy monitors, and opens pull requests for confirmed issues; humans retain control of merging. Ramp reports scaling from 10 hand-written monitors to more than 1,000 AI-generated monitors and catching 40 bugs in the system’s first week, while noting that automated monitors can be noisy and that existing human-written monitoring remains important.

[Read source](https://labs.ramp.com/research/ramp-sheets-self-maintaining/)

---

#### Evaluating and Improving Design-System Use by Coding Agents

**Company:** sanity  
**Industry:** Tech

Sanity found that coding agents often misused its Sanity UI design system, hallucinating component props or overlooking guidance, and that simply providing more prose documentation did not reliably solve the problem. It built an agent-evaluation harness that repeatedly assigns agents the same interface-building prompt, measures build and quality outcomes, and uses the results to improve structured design-system documentation and MCP-delivered code examples and linting. In reported tests, success rates improved substantially with the new design system and documentation, while reusable code chunks and linting helped with some build, accessibility, and responsiveness measures. The results are promising but come from limited, company-run evaluations; token costs did not consistently fall, and the authors emphasize that agent feedback requires human interpretation.

[Read source](https://www.sanity.io/engineering/design-system-evals)

---

### Industry News

#### Building a Governed GenAI Platform for Travel Experiences

**Company:** booking  
**Industry:** E-commerce

Booking.com developed a shared GenAI platform to help product teams build customer-facing travel experiences without each team having to assemble the LLM infrastructure and safeguards independently. The platform provides capabilities including orchestration, evaluation, guardrails, and PII detection and masking, and supports trip planning, natural-language search filters, review summaries, property Q&A grounded in reviews and prior questions, and basic booking support. The presentation describes these capabilities and applications, but does not report GenAI-specific quality, latency, cost, or business-impact measurements; it also describes agentic infrastructure as work in progress rather than a proven production outcome.

[Read source](https://www.infoq.com/presentations/bookingcom-ml-data-platform-evolution/)

---

#### Building Production AI Agents for Editable Visual Design

**Company:** moda  
**Industry:** Tech

Moda, an AI-native design platform for people without design expertise, uses a multi-agent system to create and iteratively edit presentations, social posts, brochures, and PDFs on an editable vector canvas. Its Research and Brand Kit agents use Deep Agents, while the Design Agent uses a custom LangGraph loop; LangSmith traces support development and operational debugging. Moda applies a compact design-specific context representation, request triage, task-specific skills, dynamic tool loading, and context scaling to manage output quality, token costs, and latency. The company reports early traction among B2B teams creating sales materials, but it has not yet implemented formal evaluations, and the source provides no quantitative quality, reliability, or cost results.

[Read source](https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/)

---

#### Agentic Automation Across the Software Development Lifecycle

**Company:** wix  
**Industry:** Tech

Wix is building a centrally supported system of AI coding agents and workflow integrations to help engineers work across a large, multi-product platform with more than 2,500 microservices. The system embeds agents across task intake, code changes, pull-request review, CI troubleshooting, and production monitoring, using agent-ready repository documentation, curated plugins, APIs, MCP tools, and human review to provide context and guardrails. Wix reports over 85% correctness for root-cause identification in one monitoring-related use case and a 17% improvement in P90 alert MTTR, but describes the broader effort as ongoing and does not provide a full before-and-after evaluation.

[Read source](https://www.wix.engineering/post/from-co-pilot-to-full-automation-how-wix-is-embedding-ai-agents-across-an-engineering-org-at-scale)

---

#### Operating Production AI Agents with Retrieval and Interaction Observability

**Company:** elastic  
**Industry:** Tech

Elastic deployed five AI agents for customer support, internal support, case summarization, knowledge drafting, and sales workflows on shared Elasticsearch infrastructure. A centralized AI gateway captured LLM traffic, redacted personally identifiable information, and used LLM-based analysis and quality signals to study interactions, while hybrid BM25 and ELSER retrieval supplied context. In its analysis of 2025 usage, Elastic reported that directly relevant retrieval correlated with a 9.81/10 average quality score, compared with 8.15 for tangential context and 9.18 when no documents were retrieved; the company consequently favored confidence thresholds that permit abstention and treat zero-result queries as knowledge gaps. The findings offer useful production guidance, although the reported associations and quality scores are company-generated and do not establish independent or causal validation.

[Read source](https://www.elastic.co/blog/building-ai-agents-elasticsearch-platform)

---

#### Operating a Central MCP Control Plane for Enterprise AI Agents

**Company:** uber  
**Industry:** Tech

Uber addressed fragmented, bespoke integrations between AI agents and more than 10,000 internal services by building a centralized MCP Gateway and Registry. It uses an LLM to translate service interface definitions into MCP tool descriptions, while routing access through code-reviewed deployment workflows and layered security controls. Uber reports 60,000 agent executions per week and broad internal adoption, but the account provides limited detail on model choices, evaluation methods, reliability outcomes, or measured effects of the platform; registry quality metrics and automated tool discovery are described as roadmap work.

[Read source](https://aaif.io/blog/how-uber-runs-60000-ai-agent-tasks-per-week-with-mcp/)

---

#### An Internal Platform for Agent-Built Applications

**Company:** uber  
**Industry:** Tech

Uber’s Vibe platform lets employees use AI agents to turn prompts and contextual material into internal applications and agentic workflows, while providing the infrastructure for building, testing, deploying, and governing those apps. It connects agents to company tools through an MCP Gateway, uses staging and browser-based end-to-end checks, and enforces access through the requesting employee’s identity. Uber reports more than 30,000 AI-built apps and estimates, based on owner surveys, that the apps have saved thousands of weeks of engineering and coordination time; individual examples include an app estimated to save a support team about 100 hours per month. These are company-reported estimates, and the platform is currently for internal use.

[Read source](https://www.uber.com/us/en/blog/ai-vibe-coding/)

---

#### Continuous Agent Trace Analysis with a Reinforcement-Learned Model

**Company:** laminar  
**Industry:** Tech

Laminar developed flow-1 for Signals, an agent-based system that investigates production traces to detect and explain agent failures, with the goal of making continuous analysis affordable rather than relying on trace sampling. The model uses tools to inspect trace spans and return findings in a requested JSON schema, and was trained with reinforcement learning on investigations using the same tools as the production agent. On Laminar’s 523-trace benchmark, flow-1 achieved a detection F1 of 0.835 and was reported to process 888 traces per dollar at an average cost of $0.0011 per trace for the evaluated workload. These are vendor-reported benchmark and cost results; the examples also show that flow-1 can miss issues, and the available text does not establish independent validation or customer-level production outcomes.

[Read source](https://laminar.sh/blog/flow-1)

---

#### AI-assisted defense against an autonomous credential-harvesting campaign

**Company:** perplexity  
**Industry:** Tech

In October and November 2026, Perplexity faced an autonomous agent campaign that probed URL-fetching features, APIs, and storage for cloud credentials and access to frontier models through Amazon Bedrock. Perplexity says its existing URL validation and authorization controls blocked the probes, while its Computer agent platform helped correlate disposable accounts and rotating infrastructure, monitor logs, support investigation, and prepare hardening changes for engineer review. The company reports no access to internal services, customer data, or platform secrets; it also used evidence recovered from an exposed attacker server to notify two other targeted organizations. The account is based on Perplexity’s incident report, and its findings about other targets are qualified by incomplete attacker workspaces and agent-generated records.

[Read source](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)

---

#### Governed AI agents for investment workflows

**Company:** addepar  
**Industry:** Finance

Addepar, a financial technology platform for investment professionals, is building Addison, an embedded AI experience that uses governed portfolio data, market context, and Addepar workflows to answer questions, surface insights, and help initiate actions with advisors in control. The platform runs on Databricks and AWS, using Unity Catalog for access governance, Databricks Model Serving and Foundation Model APIs for model access, and MLflow for lifecycle management and workflow traceability. Addepar is adopting Agent Bricks Supervisor flows to coordinate Genie-powered analytics and multi-step agent workflows; the source describes this as an evolving effort and does not report measured Addison outcomes. Separately, Addepar reports 60% lower pipeline costs, more than $2 million in infrastructure and data-processing savings, and fivefold faster delivery of pipelines and integrations after its broader Databricks platform adoption.

[Read source](https://www.databricks.com/blog/how-addepar-scales-investment-workflows-databricks-ai-agents)

---

#### Operating Event-Driven AI Agents in Production

**Company:** datadog  
**Industry:** Tech

Datadog describes how it moved from zero to 100 production agents across SRE, code generation, and security investigation, emphasizing that production readiness depends on more than model quality. Its approach includes running agents as durable, containerized background workers triggered by real events; evaluating them offline and online with ongoing checks for behavior drift; keeping agent harnesses adaptable to model changes; and designing interfaces and oversight for human-agent and agent-agent collaboration. Datadog reports three agents in general availability, but the source provides no quantitative impact or evaluation results, so the operational guidance is more substantiated than claims of business outcomes.

[Read source](https://aaif.io/blog/datadogs-5-tips-for-building-ai-agents/)

---

#### Scaling an Internal Agentic Software Engineering Platform

**Company:** ramp  
**Industry:** Finance

Ramp scaled Inspect, an internal coding-agent and automation platform, to support thousands of daily sessions while addressing latency, reliability, and model-spend growth. It combined repository-specific Modal sandboxes, end-to-end tracing and session-data analysis, a WebSocket-based sandbox control-plane redesign, leaner context and tool defaults, and workload-aware model and service-tier routing. Ramp reports that Inspect created 76.5% of merged PRs over the prior six months, that the sandbox redesign cut average time-to-interactive from about 6.5 seconds to 2 seconds, and that cost controls reduced daily LLM spend by roughly 35% in May 2026. These are company-reported results; the post also describes a token-compression experiment whose apparent savings were undermined by agent confusion and repeated work.

[Read source](https://x.com/_dylanga/status/2067999346780524753)

---

#### Building a Company-Wide Productivity Agent on Deep Agents

**Company:** stripe  
**Industry:** Finance

Stripe built Kai, a company-wide AI productivity agent, to give employees—including non-engineers—a practical way to work with internal knowledge and data without assembling their own agent infrastructure. Built on LangChain’s Deep Agents and integrated with Stripe systems, Kai combines a session-based chat interface with internal tools and skills, persistent file handling, sandboxed code execution, and context summarization. Stripe reports rapid adoption, including 83% of employees using Kai weekly and more than 60,000 sessions, while also identifying limits in selecting from a large skills catalog and ongoing needs around governance, personalization, and collaboration. The published account does not provide independent quality or productivity measurements, so adoption figures should not be treated as proof of business impact.

[Read source](https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents)

---

#### Eval-Driven Development for Trustworthy GenAI Products

**Company:** airbnb  
**Industry:** Tech

Airbnb describes an evaluation practice for developing and operating LLM-powered product features, addressing nondeterministic outputs, subjective quality, and failures across retrieval, tool use, and generation. Its approach combines deterministic checks, calibrated LLM-as-judge evaluators, and human review, with evaluation criteria grounded in observed errors and extended to agent traces and production samples. The article recommends this process and illustrates it with a fictionalized support-assistant walkthrough; it does not report measured company-wide quality improvements or establish that the walkthrough’s sample metrics are production results.

[Read source](https://airbnb.tech/ai-ml/eval-driven-development-lessons-from-evaluating-genai-at-scale/)

---

#### Governing a Production Fleet of Legal Operations Agents

**Company:** abc_legal  
**Industry:** Legal

ABC Legal moved from employee-built AI experiments and desktop automations to a centrally managed fleet of Claude agents for legal document delivery, eFiling, finance, engineering, and operations. It treats agent prompts and configuration as version-controlled code, deploys through reviewed pull requests, connects agents to internal tools and Slack, and uses human feedback to propose improvements. The company reports more than 50 agents in production, about 310 employees using Claude daily, and cost reductions of up to roughly 50% for tasks covered by some agents; these are company-reported outcomes, with no independent validation or detailed accuracy benchmarks provided.

[Read source](https://claude.com/blog/how-abc-legal-turned-every-employee-into-a-builder-with-claude-managed-agents)

---

### Cool Use Cases

#### Grounded AI for Regulatory Inquiry Response

**Company:** amazon_finance  
**Industry:** Finance

Amazon Finance Technology developed a serverless, retrieval-augmented chat system to help internal teams respond to regulatory inquiries that require searching diverse historical documents and assembling evidence under jurisdiction-specific requirements. The system combines team-specific Amazon Bedrock Knowledge Bases, OpenSearch Serverless, Claude models, stateful conversations, input and output safeguards, and OpenTelemetry traces surfaced in Langfuse. The post reports that parallel query expansion and retrieval reduced retrieval latency from about 10 seconds to under 2 seconds; it does not provide broader measured accuracy, compliance, or business-impact results.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-amazon-finance-streamlines-regulatory-inquiries-by-using-generative-ai-on-aws/)

---

#### Reusable Codex Workflows for Model Evaluations and Engineering Operations

**Company:** openai  
**Industry:** Tech

OpenAI used Codex with Runme notebooks to reduce the repeated manual effort involved in engineering operations and model evaluations. A notebook supplies a persistent goal and operational context; Codex proposes a plan for human review, executes approved work, and records commands, outputs, decisions, and failed approaches. Runme exposes notebook functions to the agent through browser-side WebMCP tools and stores notebooks and searchable Markdown indexes in Google Drive. The reported benefit is more reusable documentation and less repetitive execution, but the source provides no quantitative results, and humans remain responsible for reviewing plans and consequential choices.

[Read source](https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex)

---

#### Multi-Locale RAG for Global Customer Support

**Company:** ring  
**Industry:** Tech

Ring replaced a rule-based Amazon Lex support chatbot that was difficult to maintain and struggled with varied inquiries with a centralized, production RAG system built using Amazon Bedrock Knowledge Bases. The system uses locale metadata to retrieve region-specific support content, automated ingestion and daily version evaluation to manage knowledge updates, and Lambda to retrieve context and generate responses through a Bedrock foundation model. Ring reports a 21% reduction in the cost of scaling to each additional locale and consistent customer experiences across 10 international Regions; the post does not report comparative accuracy or customer-satisfaction results.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-ring-scales-global-customer-support-with-amazon-bedrock-knowledge-bases/)

---

### Tools & Infrastructure

#### Multi-Agent Retrieval for Trusted Financial Data

**Company:** kensho  
**Industry:** Finance

Kensho built Grounding, a LangGraph-based multi-agent framework that gives AI applications a shared natural-language access layer to fragmented S&P Global financial datasets. A router decomposes queries and directs them to specialized Data Retrieval Agents (DRAs), then aggregates their responses using a common protocol for structured and unstructured data. The team reports improved consistency, reuse, and development workflows, supported by tracing and multi-stage evaluations; the case study provides no quantitative performance or production-scale results.

[Read source](https://blog.langchain.com/customers-kensho/)

---

#### A Governed AI Agent for Building and Validating Data Pipelines

**Company:** grab  
**Industry:** Tech

Grab expanded Scarlet, an AI assistant for analytics data engineering, from a Slack-based tool into a multi-team agent that can turn natural-language requests and Jira tickets into reviewed pipeline changes. A modular, versioned skill library, on-demand MCP tool schemas, user-scoped credentials for data-platform actions, approval gates, and automated comparisons of candidate data with production outputs make the workflow more maintainable and auditable. Since the rebuilt version reached production in May 2026, Grab reports roughly four times as many repositories receiving Scarlet merge requests and a merge rate rising from about 50% to over 85% by September; merges remain human-controlled, and the reported metrics are internal usage measures rather than an independent evaluation.

[Read source](https://engineering.grab.com/how-grab-built-scarlet-blog)

---

#### An Intelligence Layer for Steerable Streaming Discovery

**Company:** netflix  
**Industry:** Media & Entertainment

Netflix built AI Discover, a TV experience that lets members steer recommendations by selecting themes, to make discovery more interactive without handing catalog decisions and safety controls to an unconstrained LLM. Its intelligence layer uses a validated plan-and-execute harness to combine selective LLM tasks with existing retrieval, ranking, and catalog systems, while asynchronous serving, typed capability contracts, fallbacks, and request-level records support production operation. The experience was available to a small group of members, but the article reports no quantitative outcomes; Netflix describes evaluation, replay, and production tradeoffs it plans to study as usage grows.

[Read source](https://netflixtechblog.com/engineering-ai-discover-e244944cdc38)

---

#### Agent-Orchestrated Security Vulnerability Remediation

**Company:** thomson_reuters  
**Industry:** Tech

Thomson Reuters developed specialized AI agents to remediate static application security testing (SAST) and software composition analysis (SCA) findings across a large, diverse engineering estate. The agents use code-flow analysis, ranked or minimal fix plans, and deterministic upgrade tooling such as OpenRewrite to reduce the context and decisions required from the LLM, then validate changes before proposing them as pull requests. A cloud-based orchestration system supports isolated runs, bounded retries, GitHub-based review and revision, and monitoring through merge or closure. In a reported two-week period, the system raised 242 pull requests, of which 84 were merged and 29 closed; the remaining pull requests were not given a final status in the reported figures.

[Read source](https://www.youtube.com/watch?v=OOXETYR3MWU)

---

#### Protocol-Level Governance for Financial AI Agents

**Company:** bloomberg  
**Industry:** Finance

Bloomberg’s ASKB agentic AI application, launched on its terminal in January 2026, gives financial professionals a conversational way to surface insights across Bloomberg applications. To support trustworthy use in regulated financial workflows, Bloomberg is contributing to the Model Context Protocol (MCP) with protocol-level interceptors for validating or transforming messages and tool variants tailored to different models and contexts. These design approaches aim to make policy enforcement and agent behavior more consistent, but the source reports no quantitative evaluation or detailed evidence of deployment outcomes.

[Read source](https://aaif.io/blog/building-trust-into-the-protocol-bloombergs-mcp-contributions/)

---

## Non-Technical Audience

Plain-language roundup: what was built, who built it, and what business outcome it produced.

### Research Highlights

#### Building a Production Agent Platform for Fintech Operations and Software Delivery

**Company:** ramp  
**Industry:** Finance

Ramp built an internal AI platform to apply LLMs across fintech product workflows and software engineering, where reliability, cost control, and access to company data are important constraints. Its systems include a cross-provider model router, a managed agent runtime, and agents for coding, review, testing, support, and employee workflows. Ramp reports that these tools support high-volume engineering automation and are used across the company; however, it does not provide independently validated productivity or business-outcome measurements, and it retains human ownership of code changes and risk-sensitive decisions.

[Read source](https://www.youtube.com/watch?v=wFj0jbgSJmU)

---

#### Agent-Generated Monitoring and Self-Maintenance for Production Software

**Company:** ramp  
**Industry:** Finance

Ramp built an agentic maintenance system for Ramp Sheets to detect production regressions, reproduce them in a sandbox, and prepare fixes for engineer review. A background coding agent generates Datadog monitors from merged code changes, then investigates alerts, tunes or removes noisy monitors, and opens pull requests for confirmed issues; humans retain control of merging. Ramp reports scaling from 10 hand-written monitors to more than 1,000 AI-generated monitors and catching 40 bugs in the system’s first week, while noting that automated monitors can be noisy and that existing human-written monitoring remains important.

[Read source](https://labs.ramp.com/research/ramp-sheets-self-maintaining/)

---

#### Evaluating and Improving Design-System Use by Coding Agents

**Company:** sanity  
**Industry:** Tech

Sanity found that coding agents often misused its Sanity UI design system, hallucinating component props or overlooking guidance, and that simply providing more prose documentation did not reliably solve the problem. It built an agent-evaluation harness that repeatedly assigns agents the same interface-building prompt, measures build and quality outcomes, and uses the results to improve structured design-system documentation and MCP-delivered code examples and linting. In reported tests, success rates improved substantially with the new design system and documentation, while reusable code chunks and linting helped with some build, accessibility, and responsiveness measures. The results are promising but come from limited, company-run evaluations; token costs did not consistently fall, and the authors emphasize that agent feedback requires human interpretation.

[Read source](https://www.sanity.io/engineering/design-system-evals)

---

### Industry News

#### Building a Governed GenAI Platform for Travel Experiences

**Company:** booking  
**Industry:** E-commerce

Booking.com developed a shared GenAI platform to help product teams build customer-facing travel experiences without each team having to assemble the LLM infrastructure and safeguards independently. The platform provides capabilities including orchestration, evaluation, guardrails, and PII detection and masking, and supports trip planning, natural-language search filters, review summaries, property Q&A grounded in reviews and prior questions, and basic booking support. The presentation describes these capabilities and applications, but does not report GenAI-specific quality, latency, cost, or business-impact measurements; it also describes agentic infrastructure as work in progress rather than a proven production outcome.

[Read source](https://www.infoq.com/presentations/bookingcom-ml-data-platform-evolution/)

---

#### Building Production AI Agents for Editable Visual Design

**Company:** moda  
**Industry:** Tech

Moda, an AI-native design platform for people without design expertise, uses a multi-agent system to create and iteratively edit presentations, social posts, brochures, and PDFs on an editable vector canvas. Its Research and Brand Kit agents use Deep Agents, while the Design Agent uses a custom LangGraph loop; LangSmith traces support development and operational debugging. Moda applies a compact design-specific context representation, request triage, task-specific skills, dynamic tool loading, and context scaling to manage output quality, token costs, and latency. The company reports early traction among B2B teams creating sales materials, but it has not yet implemented formal evaluations, and the source provides no quantitative quality, reliability, or cost results.

[Read source](https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/)

---

#### Agentic Automation Across the Software Development Lifecycle

**Company:** wix  
**Industry:** Tech

Wix is building a centrally supported system of AI coding agents and workflow integrations to help engineers work across a large, multi-product platform with more than 2,500 microservices. The system embeds agents across task intake, code changes, pull-request review, CI troubleshooting, and production monitoring, using agent-ready repository documentation, curated plugins, APIs, MCP tools, and human review to provide context and guardrails. Wix reports over 85% correctness for root-cause identification in one monitoring-related use case and a 17% improvement in P90 alert MTTR, but describes the broader effort as ongoing and does not provide a full before-and-after evaluation.

[Read source](https://www.wix.engineering/post/from-co-pilot-to-full-automation-how-wix-is-embedding-ai-agents-across-an-engineering-org-at-scale)

---

#### Operating Production AI Agents with Retrieval and Interaction Observability

**Company:** elastic  
**Industry:** Tech

Elastic deployed five AI agents for customer support, internal support, case summarization, knowledge drafting, and sales workflows on shared Elasticsearch infrastructure. A centralized AI gateway captured LLM traffic, redacted personally identifiable information, and used LLM-based analysis and quality signals to study interactions, while hybrid BM25 and ELSER retrieval supplied context. In its analysis of 2025 usage, Elastic reported that directly relevant retrieval correlated with a 9.81/10 average quality score, compared with 8.15 for tangential context and 9.18 when no documents were retrieved; the company consequently favored confidence thresholds that permit abstention and treat zero-result queries as knowledge gaps. The findings offer useful production guidance, although the reported associations and quality scores are company-generated and do not establish independent or causal validation.

[Read source](https://www.elastic.co/blog/building-ai-agents-elasticsearch-platform)

---

#### Operating a Central MCP Control Plane for Enterprise AI Agents

**Company:** uber  
**Industry:** Tech

Uber addressed fragmented, bespoke integrations between AI agents and more than 10,000 internal services by building a centralized MCP Gateway and Registry. It uses an LLM to translate service interface definitions into MCP tool descriptions, while routing access through code-reviewed deployment workflows and layered security controls. Uber reports 60,000 agent executions per week and broad internal adoption, but the account provides limited detail on model choices, evaluation methods, reliability outcomes, or measured effects of the platform; registry quality metrics and automated tool discovery are described as roadmap work.

[Read source](https://aaif.io/blog/how-uber-runs-60000-ai-agent-tasks-per-week-with-mcp/)

---

#### An Internal Platform for Agent-Built Applications

**Company:** uber  
**Industry:** Tech

Uber’s Vibe platform lets employees use AI agents to turn prompts and contextual material into internal applications and agentic workflows, while providing the infrastructure for building, testing, deploying, and governing those apps. It connects agents to company tools through an MCP Gateway, uses staging and browser-based end-to-end checks, and enforces access through the requesting employee’s identity. Uber reports more than 30,000 AI-built apps and estimates, based on owner surveys, that the apps have saved thousands of weeks of engineering and coordination time; individual examples include an app estimated to save a support team about 100 hours per month. These are company-reported estimates, and the platform is currently for internal use.

[Read source](https://www.uber.com/us/en/blog/ai-vibe-coding/)

---

#### Continuous Agent Trace Analysis with a Reinforcement-Learned Model

**Company:** laminar  
**Industry:** Tech

Laminar developed flow-1 for Signals, an agent-based system that investigates production traces to detect and explain agent failures, with the goal of making continuous analysis affordable rather than relying on trace sampling. The model uses tools to inspect trace spans and return findings in a requested JSON schema, and was trained with reinforcement learning on investigations using the same tools as the production agent. On Laminar’s 523-trace benchmark, flow-1 achieved a detection F1 of 0.835 and was reported to process 888 traces per dollar at an average cost of $0.0011 per trace for the evaluated workload. These are vendor-reported benchmark and cost results; the examples also show that flow-1 can miss issues, and the available text does not establish independent validation or customer-level production outcomes.

[Read source](https://laminar.sh/blog/flow-1)

---

#### AI-assisted defense against an autonomous credential-harvesting campaign

**Company:** perplexity  
**Industry:** Tech

In October and November 2026, Perplexity faced an autonomous agent campaign that probed URL-fetching features, APIs, and storage for cloud credentials and access to frontier models through Amazon Bedrock. Perplexity says its existing URL validation and authorization controls blocked the probes, while its Computer agent platform helped correlate disposable accounts and rotating infrastructure, monitor logs, support investigation, and prepare hardening changes for engineer review. The company reports no access to internal services, customer data, or platform secrets; it also used evidence recovered from an exposed attacker server to notify two other targeted organizations. The account is based on Perplexity’s incident report, and its findings about other targets are qualified by incomplete attacker workspaces and agent-generated records.

[Read source](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)

---

#### Governed AI agents for investment workflows

**Company:** addepar  
**Industry:** Finance

Addepar, a financial technology platform for investment professionals, is building Addison, an embedded AI experience that uses governed portfolio data, market context, and Addepar workflows to answer questions, surface insights, and help initiate actions with advisors in control. The platform runs on Databricks and AWS, using Unity Catalog for access governance, Databricks Model Serving and Foundation Model APIs for model access, and MLflow for lifecycle management and workflow traceability. Addepar is adopting Agent Bricks Supervisor flows to coordinate Genie-powered analytics and multi-step agent workflows; the source describes this as an evolving effort and does not report measured Addison outcomes. Separately, Addepar reports 60% lower pipeline costs, more than $2 million in infrastructure and data-processing savings, and fivefold faster delivery of pipelines and integrations after its broader Databricks platform adoption.

[Read source](https://www.databricks.com/blog/how-addepar-scales-investment-workflows-databricks-ai-agents)

---

#### Operating Event-Driven AI Agents in Production

**Company:** datadog  
**Industry:** Tech

Datadog describes how it moved from zero to 100 production agents across SRE, code generation, and security investigation, emphasizing that production readiness depends on more than model quality. Its approach includes running agents as durable, containerized background workers triggered by real events; evaluating them offline and online with ongoing checks for behavior drift; keeping agent harnesses adaptable to model changes; and designing interfaces and oversight for human-agent and agent-agent collaboration. Datadog reports three agents in general availability, but the source provides no quantitative impact or evaluation results, so the operational guidance is more substantiated than claims of business outcomes.

[Read source](https://aaif.io/blog/datadogs-5-tips-for-building-ai-agents/)

---

#### Scaling an Internal Agentic Software Engineering Platform

**Company:** ramp  
**Industry:** Finance

Ramp scaled Inspect, an internal coding-agent and automation platform, to support thousands of daily sessions while addressing latency, reliability, and model-spend growth. It combined repository-specific Modal sandboxes, end-to-end tracing and session-data analysis, a WebSocket-based sandbox control-plane redesign, leaner context and tool defaults, and workload-aware model and service-tier routing. Ramp reports that Inspect created 76.5% of merged PRs over the prior six months, that the sandbox redesign cut average time-to-interactive from about 6.5 seconds to 2 seconds, and that cost controls reduced daily LLM spend by roughly 35% in May 2026. These are company-reported results; the post also describes a token-compression experiment whose apparent savings were undermined by agent confusion and repeated work.

[Read source](https://x.com/_dylanga/status/2067999346780524753)

---

#### Building a Company-Wide Productivity Agent on Deep Agents

**Company:** stripe  
**Industry:** Finance

Stripe built Kai, a company-wide AI productivity agent, to give employees—including non-engineers—a practical way to work with internal knowledge and data without assembling their own agent infrastructure. Built on LangChain’s Deep Agents and integrated with Stripe systems, Kai combines a session-based chat interface with internal tools and skills, persistent file handling, sandboxed code execution, and context summarization. Stripe reports rapid adoption, including 83% of employees using Kai weekly and more than 60,000 sessions, while also identifying limits in selecting from a large skills catalog and ongoing needs around governance, personalization, and collaboration. The published account does not provide independent quality or productivity measurements, so adoption figures should not be treated as proof of business impact.

[Read source](https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents)

---

#### Eval-Driven Development for Trustworthy GenAI Products

**Company:** airbnb  
**Industry:** Tech

Airbnb describes an evaluation practice for developing and operating LLM-powered product features, addressing nondeterministic outputs, subjective quality, and failures across retrieval, tool use, and generation. Its approach combines deterministic checks, calibrated LLM-as-judge evaluators, and human review, with evaluation criteria grounded in observed errors and extended to agent traces and production samples. The article recommends this process and illustrates it with a fictionalized support-assistant walkthrough; it does not report measured company-wide quality improvements or establish that the walkthrough’s sample metrics are production results.

[Read source](https://airbnb.tech/ai-ml/eval-driven-development-lessons-from-evaluating-genai-at-scale/)

---

#### Governing a Production Fleet of Legal Operations Agents

**Company:** abc_legal  
**Industry:** Legal

ABC Legal moved from employee-built AI experiments and desktop automations to a centrally managed fleet of Claude agents for legal document delivery, eFiling, finance, engineering, and operations. It treats agent prompts and configuration as version-controlled code, deploys through reviewed pull requests, connects agents to internal tools and Slack, and uses human feedback to propose improvements. The company reports more than 50 agents in production, about 310 employees using Claude daily, and cost reductions of up to roughly 50% for tasks covered by some agents; these are company-reported outcomes, with no independent validation or detailed accuracy benchmarks provided.

[Read source](https://claude.com/blog/how-abc-legal-turned-every-employee-into-a-builder-with-claude-managed-agents)

---

### Cool Use Cases

#### Grounded AI for Regulatory Inquiry Response

**Company:** amazon_finance  
**Industry:** Finance

Amazon Finance Technology developed a serverless, retrieval-augmented chat system to help internal teams respond to regulatory inquiries that require searching diverse historical documents and assembling evidence under jurisdiction-specific requirements. The system combines team-specific Amazon Bedrock Knowledge Bases, OpenSearch Serverless, Claude models, stateful conversations, input and output safeguards, and OpenTelemetry traces surfaced in Langfuse. The post reports that parallel query expansion and retrieval reduced retrieval latency from about 10 seconds to under 2 seconds; it does not provide broader measured accuracy, compliance, or business-impact results.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-amazon-finance-streamlines-regulatory-inquiries-by-using-generative-ai-on-aws/)

---

#### Reusable Codex Workflows for Model Evaluations and Engineering Operations

**Company:** openai  
**Industry:** Tech

OpenAI used Codex with Runme notebooks to reduce the repeated manual effort involved in engineering operations and model evaluations. A notebook supplies a persistent goal and operational context; Codex proposes a plan for human review, executes approved work, and records commands, outputs, decisions, and failed approaches. Runme exposes notebook functions to the agent through browser-side WebMCP tools and stores notebooks and searchable Markdown indexes in Google Drive. The reported benefit is more reusable documentation and less repetitive execution, but the source provides no quantitative results, and humans remain responsible for reviewing plans and consequential choices.

[Read source](https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex)

---

#### Multi-Locale RAG for Global Customer Support

**Company:** ring  
**Industry:** Tech

Ring replaced a rule-based Amazon Lex support chatbot that was difficult to maintain and struggled with varied inquiries with a centralized, production RAG system built using Amazon Bedrock Knowledge Bases. The system uses locale metadata to retrieve region-specific support content, automated ingestion and daily version evaluation to manage knowledge updates, and Lambda to retrieve context and generate responses through a Bedrock foundation model. Ring reports a 21% reduction in the cost of scaling to each additional locale and consistent customer experiences across 10 international Regions; the post does not report comparative accuracy or customer-satisfaction results.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-ring-scales-global-customer-support-with-amazon-bedrock-knowledge-bases/)

---

### Tools & Infrastructure

#### Multi-Agent Retrieval for Trusted Financial Data

**Company:** kensho  
**Industry:** Finance

Kensho built Grounding, a LangGraph-based multi-agent framework that gives AI applications a shared natural-language access layer to fragmented S&P Global financial datasets. A router decomposes queries and directs them to specialized Data Retrieval Agents (DRAs), then aggregates their responses using a common protocol for structured and unstructured data. The team reports improved consistency, reuse, and development workflows, supported by tracing and multi-stage evaluations; the case study provides no quantitative performance or production-scale results.

[Read source](https://blog.langchain.com/customers-kensho/)

---

#### A Governed AI Agent for Building and Validating Data Pipelines

**Company:** grab  
**Industry:** Tech

Grab expanded Scarlet, an AI assistant for analytics data engineering, from a Slack-based tool into a multi-team agent that can turn natural-language requests and Jira tickets into reviewed pipeline changes. A modular, versioned skill library, on-demand MCP tool schemas, user-scoped credentials for data-platform actions, approval gates, and automated comparisons of candidate data with production outputs make the workflow more maintainable and auditable. Since the rebuilt version reached production in May 2026, Grab reports roughly four times as many repositories receiving Scarlet merge requests and a merge rate rising from about 50% to over 85% by September; merges remain human-controlled, and the reported metrics are internal usage measures rather than an independent evaluation.

[Read source](https://engineering.grab.com/how-grab-built-scarlet-blog)

---

#### An Intelligence Layer for Steerable Streaming Discovery

**Company:** netflix  
**Industry:** Media & Entertainment

Netflix built AI Discover, a TV experience that lets members steer recommendations by selecting themes, to make discovery more interactive without handing catalog decisions and safety controls to an unconstrained LLM. Its intelligence layer uses a validated plan-and-execute harness to combine selective LLM tasks with existing retrieval, ranking, and catalog systems, while asynchronous serving, typed capability contracts, fallbacks, and request-level records support production operation. The experience was available to a small group of members, but the article reports no quantitative outcomes; Netflix describes evaluation, replay, and production tradeoffs it plans to study as usage grows.

[Read source](https://netflixtechblog.com/engineering-ai-discover-e244944cdc38)

---

#### Agent-Orchestrated Security Vulnerability Remediation

**Company:** thomson_reuters  
**Industry:** Tech

Thomson Reuters developed specialized AI agents to remediate static application security testing (SAST) and software composition analysis (SCA) findings across a large, diverse engineering estate. The agents use code-flow analysis, ranked or minimal fix plans, and deterministic upgrade tooling such as OpenRewrite to reduce the context and decisions required from the LLM, then validate changes before proposing them as pull requests. A cloud-based orchestration system supports isolated runs, bounded retries, GitHub-based review and revision, and monitoring through merge or closure. In a reported two-week period, the system raised 242 pull requests, of which 84 were merged and 29 closed; the remaining pull requests were not given a final status in the reported figures.

[Read source](https://www.youtube.com/watch?v=OOXETYR3MWU)

---

#### Protocol-Level Governance for Financial AI Agents

**Company:** bloomberg  
**Industry:** Finance

Bloomberg’s ASKB agentic AI application, launched on its terminal in January 2026, gives financial professionals a conversational way to surface insights across Bloomberg applications. To support trustworthy use in regulated financial workflows, Bloomberg is contributing to the Model Context Protocol (MCP) with protocol-level interceptors for validating or transforming messages and tool variants tailored to different models and contexts. These design approaches aim to make policy enforcement and agent behavior more consistent, but the source reports no quantitative evaluation or detailed evidence of deployment outcomes.

[Read source](https://aaif.io/blog/building-trust-into-the-protocol-bloombergs-mcp-contributions/)

---

## Closing

Have a use case worth featuring next week? Reply to share it.
