# Weekly LLMOps Newsletter — 2026-12-11

A curated, audience-aware roundup of LLMOps case studies, production patterns, tools, and use cases. The same items appear below in two voices: one for engineers and one for business readers.

## Technical Audience

Engineering-flavoured roundup: tools, techniques, architectures, and production patterns from this week's items.

### Research Highlights

#### Fine-Tuning Embeddings for Dell’s Internal Enterprise Search

**Company:** dell  
**Industry:** Tech

Dell’s internal agentic search system struggled to retrieve relevant Confluence content for queries involving company-specific products, acronyms, and workflows. Dell fine-tuned the open-source Nomic Embed model using LLM-generated questions, relevant passages, and hard-negative examples, then evaluated retrieval and answer quality on a 300-question SME-verified dataset. The reported evaluation showed better source retrieval—described as an improvement of at least 12%—and an increase of a little more than 4% in answer-quality measures. The work was conducted on Dell infrastructure, with ongoing monitoring signals identified for detecting change and deciding when to retrain.

[Read source](https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/)

---

#### Fine-Tuning Retrieval Models for Legal Research

**Company:** harvey  
**Industry:** Legal

Harvey sought to improve the legal cases its research agents retrieve and cite, since retrieval quality affects answer relevance and the amount of context an agent must process. With Trajectory and NVIDIA’s open Nemotron recipe, Harvey fine-tuned Nemotron 3.5 Embed 8B and Nemotron 3.5 Rerank 8B using synthetic legal research questions and negative examples. On a Delaware case-law evaluation, the paired fine-tuned models improved Recall@32K from 48.0% to 54.1% and NDCG@10 from 0.317 to 0.360 versus the base Nemotron pair; an agent using them cited more labeled cases at every tested token budget. The reported results are promising but come from bounded evaluations, and the article describes plans to expand testing rather than establishing performance across all legal research workloads.

[Read source](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research)

---

#### Incident-Informed Risk Scoring and Agentic Code Review

**Company:** datadog  
**Industry:** Tech

Datadog faces a growing volume of pull requests as coding agents accelerate development, increasing the absolute number of changes that can trigger production incidents and contributing to production freezes. It turns incident findings into reusable reliability rules, benchmarks review agents against a curated historical dataset, and uses an internally fine-tuned diff-risk model plus other signals to determine review depth. The company reports a lower incident ratio and lower-severity incidents, while noting that the absolute number of incidents has not necessarily fallen because shipping volume continues to grow; it did not provide a quantified before-and-after outcome.

[Read source](https://www.youtube.com/watch?v=qgA9xm4GuS4)

---

#### Retrieval-Based Long-History Context for Ads Ranking

**Company:** meta  
**Industry:** Tech

Meta adapted retrieval-augmented generation design patterns to make selected long-term user engagement history available to production ads-ranking models without processing each person’s entire history on every request. It indexes time- and topic-based history units, retrieves relevant and diverse context using query-conditioned scoring and maximal marginal relevance, and supplies the results as ranking features or older training examples. Meta reports deployment in major ads-ranking models since 2025, a 1% click-through-rate lift on Facebook Feed and Reels, and improved efficiency compared with linear history scaling; the article also reports a 1.2% conversion-rate lift, though it provides limited evaluation detail.

[Read source](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/)

---

#### Interpreting Agent Tool Selection with Sparse Autoencoders

**Company:** dataiku  
**Industry:** Tech

Dataiku’s open-source Kiji Inspector aims to make open-weight LLM agents’ tool choices more inspectable by extracting activations at decision tokens and interpreting them with sparse autoencoders (SAEs). The toolkit includes training and evaluation workflows, feature descriptions, and a vLLM patch for retrieving inference activations. In reported experiments, contrastive feature analysis and activation ablation provided promising evidence that selected features relate to tool choice, but the results are preliminary: the training data was synthetic and domain-specific, some tool types were not explained, and the approach requires access to model weights and substantial compute.

[Read source](https://www.infoq.com/presentations/explainable-ai-llm-agent-decisions/)

---

### Industry News

#### Governed Multi-Model Agents for Mission-Critical IT Operations

**Company:** dxc_technology  
**Industry:** Tech

DXC Technology built DXC OASIS to use AI agents for diagnosing and resolving IT operations tasks in regulated environments, where uncontrolled access to production systems would create significant risk. The platform uses Amazon Bedrock as a governed, multi-model substrate and DXC’s own harness for orchestration, operational context, authorization, human approval, and auditability. DXC reports that, since general availability in March 2026, the system has reduced resolution time by an average of 95% across 56 measured use cases, with diagnostic accuracy of at least 92% against senior engineer judgment; the source does not provide independent validation or detailed measurement methodology.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-dxc-technology-built-a-multi-model-ai-substrate-on-amazon-bedrock/)

---

#### Production Agentic Customer Engagement on Amazon Bedrock

**Company:** moengage  
**Industry:** Tech

MoEngage extended its customer-engagement platform with Merlin AI agents that let marketing and product teams draft, analyze, and modify campaigns through conversational interfaces, while other agents make customer-level channel and content decisions. The production architecture converts existing OpenAPI 3.0 APIs into MCP tools, hosts the MCP server on Amazon Bedrock AgentCore Runtime, and uses Claude models on Amazon Bedrock for reasoning and generation. MoEngage reports that one customer, Glance, achieved 50% faster campaign go-live, 38% higher push-notification click-through rates, and roughly three times as many content variants per campaign; broader reported results include lower manual effort and infrastructure costs. These outcomes are company-reported, and the source does not provide evaluation methods or independent validation.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-moengage-built-agentic-customer-engagement-on-amazon-bedrock-agentcore/)

---

#### Autonomous AI Agents for Corporate Treasury Operations

**Company:** trovata  
**Industry:** Finance

Trovata applies Amazon Bedrock and Amazon Bedrock AgentCore to embed natural-language treasury queries and persistent, rules- or schedule-driven agents in its cash and liquidity management platform. The agents use Trovata’s verified API layer to access multi-bank data, with role-based access controls and logged queries and actions intended to keep automation within enterprise permission boundaries. The company reports faster reporting and reconciliation, time savings, and lower TMS costs, but the published account does not detail how these figures were measured or provide independent evaluation results.

[Read source](https://aws.amazon.com/blogs/machine-learning/autonomous-treasury-agents-how-trovata-built-an-ai-native-solution-on-amazon-bedrock-and-agentcore/)

---

#### Culture-Aware Video Discovery for Entertainment Marketing

**Company:** social_department  
**Industry:** Media & Entertainment

Social Department built QuickSearch to help entertainment marketers find culturally relevant scenes, quotes, meme frames, and trend-aligned clips across large video libraries—queries that conventional metadata and semantic search cannot express well. The system combines asynchronous video understanding and indexing with independently refreshed trend data, then uses hybrid retrieval, reranking, and action-specific editorial ranking on AWS. Social Department reports that discovery work formerly taking three to four days can take about ten minutes; these are company-reported observations, not results from a controlled benchmark.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-social-department-built-culture-aware-video-discovery/)

---

#### Operating Internal AI Agents and Email Security Detection in Production

**Company:** adaptive_security  
**Industry:** Tech

Adaptive Security deployed GenAI in two distinct production settings: internal agents that assist employees, including a customer-support drafting bot, and a multi-stage email-security pipeline that classifies messages as safe or malicious. The company paired human feedback and later LLM-as-judge comparisons for the support bot with a purpose-built evaluation framework, trace review, offline experiments, shadow testing, and sampled analyst labels for email detection. The team reports that its ongoing evaluation work enabled dozens of pipeline changes, an almost 80% reduction in false-positive rate, and more than two-thirds lower LLM cost per email; it also found that offline results could fail on live traffic and that agents, evaluations, and tool permissions require continuing operational oversight.

[Read source](https://www.youtube.com/watch?v=y9dJET0EOvI)

---

#### Scaling Isolated Financial Operations Agents

**Company:** duco  
**Industry:** Finance

Duco, a financial-services operations platform, moved beyond traditional machine-learning models to build production agents for reconciliation onboarding and exception investigation using Amazon Bedrock and Bedrock AgentCore. Its design combines tenant-specific runtimes and tools, a multi-model strategy, and on-demand MCP skill loading that the company says reduced agent context from about 200,000 to 20,000 tokens while improving evaluated response quality. Duco reports reconciliation deployments up to 10× faster; one global bank reported 70% lower onboarding costs and more than 20% higher straight-through processing. The account is an AWS customer story, and it does not provide independent validation or detailed evaluation methodology for these results.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-duco-transforms-financial-data-automation-with-amazon-bedrock-agentcore/)

---

#### Operating Coding Agents with Cost-per-Task Evaluation and Production Monitoring

**Company:** airbnb  
**Industry:** Tech

Airbnb uses coding agents in AirChat and AirChat Remote, routing model requests through an internal LLM gateway to Amazon Bedrock. To manage frequent model changes and production costs, it evaluates candidate models and reasoning-effort settings on representative engineering tasks, then compares those results with CloudWatch runtime metrics and aggregated gateway usage. Airbnb reports that evaluations can support a deployment decision overnight and that, after moving heavy users from one expensive model to a newer alternative, their spend on the main model fell to about one-seventh with roughly the same request volume; these results are organization-specific and are not presented as an independent benchmark.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-airbnb-uses-cost-per-task-to-operate-coding-agents-on-amazon-bedrock/)

---

#### Cross-Region inference routing for global model serving

**Company:** salesforce  
**Industry:** Tech

Salesforce’s Agentforce Foundation team serves in-house and open-source models across more than 30 Regions, but independently provisioned regional endpoints fragmented capacity and made local shortages an availability risk. Salesforce tested Amazon SageMaker AI inference routing as a managed layer in its Internal Gateway, allowing eligible requests to use pre-deployed endpoints across Regions and accounts while keeping residency-constrained traffic local. In the reported saturation test, traffic began shifting after local requests returned errors, about 78% of probe traffic moved to the remote Region, and traffic returned gradually after recovery; the test also showed a substantial latency increase before errors triggered failover, highlighting that the router responds to health signals rather than latency alone.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-salesforce-is-advancing-global-scale-model-serving-with-cross-region-inference-routing-in-amazon-sagemaker-ai/)

---

#### Agentic Website Experimentation and Personalization

**Company:** coframe  
**Industry:** Tech

Coframe is developing an AI platform to help businesses analyze, create, and test website experiences without relying on large, manually coordinated teams of designers, engineers, and growth specialists. Its Jarvis assistant uses a background multi-agent workflow to assess websites, identify conversion opportunities, generate experiment concepts and page variants, and prepare changes for review and deployment. Coframe describes customer results as positive and names companies including Dropbox and Replit, but the material provides no measured conversion lift or detailed evaluation results; a Chase Bank walkthrough is presented as a hypothetical demonstration, not a customer deployment.

[Read source](https://www.youtube.com/watch?v=308BzMT3-IM)

---

#### Conversational AI for Bankruptcy Intake and Lead Qualification

**Company:** stretto  
**Industry:** Legal

Stretto replaced a short web form on Bankruptcy.com with Tara, a phone-based AI agent that conducts bankruptcy intake interviews, captures structured financial information, and applies attorney-defined rules to support lead qualification and routing. Built with Amazon Nova 2 Sonic on Amazon Bedrock, a Twilio audio connection, and a post-call Claude 3 Haiku extraction pipeline, the system was introduced in phases and tested for voice quality, interruptions, adversarial inputs, and consent workflows. Stretto reports approximately 96% data-extraction accuracy in testing, an average completed-call duration of about eight minutes, a 20% relative conversion-rate increase in early production, and a 95% reduction in per-minute voice cost versus its previous solution; these are company-reported results, with broader rollout and independent validation not described.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/)

---

#### Automated Improvement Harness for an AI Support Agent

**Company:** doordash  
**Industry:** Tech

DoorDash built an internal AI support agent to help engineers troubleshoot its ML platform, then added an automated harness to identify unresolved questions and improve the agent and its documentation. The harness evaluates responses against resolution outcomes, classifies gaps as knowledge, capability, utilization, or correctness issues, and runs scheduled workflows with deterministic controls and bounded LLM interpretation. DoorDash reports that during the first couple of months the full resolution rate increased by over 200% and the workflows caught about 100 knowledge-base corrections and patches; the post does not specify the baseline, evaluation-set size, or measurement methodology, so these figures are company-reported results rather than independently verifiable evidence.

[Read source](https://careersatdoordash.com/blog/building-an-automated-improvement-harness-for-an-ai-support-agent/)

---

### Cool Use Cases

#### Agentic AI for Laboratory Instrument Support

**Company:** natera  
**Industry:** Healthcare

Natera built SWARM to preserve equipment troubleshooting knowledge and reduce delays in support for laboratory instruments. The system uses two Amazon Bedrock AgentCore runtimes, a document-grounded knowledge base, and Jira event processing to generate diagnostic reports and support interactive engineering follow-up. In a reported 90-day production evaluation, SWARM reduced average first response time from 17.4 hours to about 8 minutes and generated a first response for 96.2% of incoming tickets. These results are promising, though the article’s accuracy comparisons apply to a smaller subset with engineer-verified resolutions, and some confidence-tier samples are limited.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-natera-designed-an-agentic-ai-system-for-lab-ops-with-amazon-bedrock-agentcore/)

---

#### Multi-agent AI assistant for loan servicing

**Company:** loanpro  
**Industry:** Finance

LoanPro built a production multi-agent assistant to help lender servicing agents quickly understand borrower accounts and choose appropriate next steps, replacing manual navigation across account fields, histories, and support workflows. Using Anthropic Claude models through Amazon Bedrock, Strands Agents SDK, and Amazon Bedrock AgentCore, the system retrieves live data from LoanPro APIs, produces account summaries, and recommends or invokes workflow actions. The source reports summaries in under 15 seconds, up to 15% shorter customer calls, and nearly 8% fewer internal support tickets; these are vendor-reported outcomes, and the article does not provide independent validation or detailed measurement methodology.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-loanpro-built-an-agentic-ai-loan-servicing-assistant-with-amazon-bedrock-agentcore/)

---

#### Automating Generative AI Risk Assessments

**Company:** standard_bank_group  
**Industry:** Finance

Standard Bank Group worked with AWS Professional Services to reduce the manual effort of assessing generative AI applications against its existing policies and external AI standards. It built an assessment pipeline in its own AWS account that gathers documentation and code evidence, tests live application behavior, and uses an Amazon Bedrock foundation model as a constrained LLM-as-a-judge to evaluate more than 300 controls. The bank reports that, across six assessments, the process generated a risk report in about two hours rather than the traditional two-week review period, and that risk scores improved by 14% after remediation. The assessment supports existing risk committee decisions; it does not certify regulatory compliance, and the reported results do not establish the judge’s accuracy across all use cases.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/)

---

#### Reliable Multi-Agent Assistance for a Developer Community

**Company:** scania  
**Industry:** Tech

A developer-community operator built a Discord assistant to help roughly 5,700 members with onboarding, mentorship, project collaboration, and technical research that would otherwise require a human moderator to answer. The system uses Google Agent Development Kit (ADK) with Gemini 2.5 Flash, a thin routing agent, and specialized sequential and parallel agents. Production debugging exposed a streaming-loop bug that could return an early, incorrect branch result and stop other research from being synthesized; the implementation was changed to wait for all branches before replying, with a regression test added. The deployment also includes PII sanitization, caching, date injection, and lightweight Cloud Logging. The operator reports moving from Cloud Run to an E2 micro VM reduced the bot’s monthly cost from about $47 to roughly $3–4, while a separate issue with parallel branches producing conflicting outputs remains unresolved.

[Read source](https://www.youtube.com/watch?v=aHcf51UADUY)

---

#### Guardrails and Evaluation for an AI Small-Business Marketing Agent

**Company:** google  
**Industry:** Tech

Google Labs built an AI marketing product to help small businesses create on-brand business profiles, campaigns, and generated product imagery, with options to publish content to advertising and social platforms. Because multi-step agents can produce incomplete or poor outputs, compound errors, respond unpredictably to unusual inputs, and incur uncontrolled costs, the product uses scoped workflows, structured checks, bounded retries, user review, and separate quality evaluation and red-team testing. The approach is designed to make launch risks more manageable and to let Google loosen guardrails as model capabilities improve; the case describes these practices but does not report quantified production outcomes.

[Read source](https://www.youtube.com/watch?v=SFUkw0jVtuI)

---

### Tools & Infrastructure

#### GraphRAG Assistant for Pharmaceutical Manufacturing Documentation

**Company:** novo_nordisk  
**Industry:** Healthcare

Novo Nordisk’s Tablet-area Manufacturing Technology team developed an agentic AI assistant to help staff find current, in-scope manufacturing requirements across a large controlled-document portfolio. The system combines a curated knowledge graph in Amazon Neptune with hybrid lexical and vector search in Amazon OpenSearch Serverless, then uses Amazon Bedrock AgentCore agents to clarify ambiguous questions, retrieve and rerank evidence, and produce cited answers grounded in approved, effective documents. Novo reports that some SME tasks that previously took hours or days can be completed in minutes; the article does not provide quantified evaluation results or broader deployment metrics.

[Read source](https://aws.amazon.com/blogs/machine-learning/novo-nordisk-modernizes-manufacturing-process-documents-with-amazon-bedrock-agentcore/)

---

#### Agentic Test Orchestration for Regulated BFSI Workflows

**Company:** tcs  
**Industry:** Finance

TCS built a multi-tenant agentic test orchestrator for banking, financial services, and insurance clients to reduce the manual work between requirements and reviewable test evidence. Hosted on Amazon Bedrock AgentCore, specialized agents use project-scoped retrieval to generate and validate scenarios, Gherkin, and Java or Python tests, then route API and browser tests to appropriate Amazon ECS environments. TCS reports that a controlled benchmark of approximately 100 scenarios reduced average engineer effort from about two hours to 14 minutes per scenario—an 88% reduction—though the result is an internal comparison and may vary by workload. The system is designed to assist, not replace, quality engineers, who remain responsible for risk analysis and release decisions.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-tcs-built-an-agentic-test-orchestrator-with-amazon-bedrock-agentcore/)

---

#### Grounding Industrial AI in Plant Control and Verified Computation

**Company:** crossnokaye  
**Industry:** Other

CrossnoKaye’s ATLAS automation platform and AURA AI system address the difficulty of diagnosing industrial problems when equipment topology, control logic, alarms, and sensor data are split across vendor systems. Running on AWS, AURA uses Amazon Bedrock models to investigate plant state and Amazon Bedrock AgentCore Code Interpreter to execute Python analyses in isolated microVMs, with schema validation, cited evidence, and human review. CrossnoKaye reports deployment across more than 100 facilities and says investigations that previously took hours can produce cited Briefs in under four minutes; its operational and performance results are company-reported and are not independently validated in the source.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-crossnokaye-grounds-physical-ai-with-amazon-bedrock-agentcore/)

---

#### Governing and operating enterprise agent fleets

**Company:** bmw_group  
**Industry:** Automotive

BMW Group’s R&D organization, with more than 12,500 developers maintaining vehicle software and connected-vehicle services, describes a framework for scaling agentic AI without leaving governance to individual teams. The approach combines external policy enforcement, a registry, reusable MCP tools/skills/flows, specialized agents, infrastructure as code, and CI/CD gates for security, testing, evaluation, and deployment, with runtime monitoring for drift. BMW reports qualitatively that shared templates and automated controls reduced development costs, helped teams move agents to production faster, and improved quality; the article does not provide quantified results or independently measured comparisons.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-the-bmw-group-governs-hundreds-of-agents-across-thousands-of-developers/)

---

## Non-Technical Audience

Plain-language roundup: what was built, who built it, and what business outcome it produced.

### Research Highlights

#### Fine-Tuning Embeddings for Dell’s Internal Enterprise Search

**Company:** dell  
**Industry:** Tech

Dell’s internal agentic search system struggled to retrieve relevant Confluence content for queries involving company-specific products, acronyms, and workflows. Dell fine-tuned the open-source Nomic Embed model using LLM-generated questions, relevant passages, and hard-negative examples, then evaluated retrieval and answer quality on a 300-question SME-verified dataset. The reported evaluation showed better source retrieval—described as an improvement of at least 12%—and an increase of a little more than 4% in answer-quality measures. The work was conducted on Dell infrastructure, with ongoing monitoring signals identified for detecting change and deciding when to retrain.

[Read source](https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/)

---

#### Fine-Tuning Retrieval Models for Legal Research

**Company:** harvey  
**Industry:** Legal

Harvey sought to improve the legal cases its research agents retrieve and cite, since retrieval quality affects answer relevance and the amount of context an agent must process. With Trajectory and NVIDIA’s open Nemotron recipe, Harvey fine-tuned Nemotron 3.5 Embed 8B and Nemotron 3.5 Rerank 8B using synthetic legal research questions and negative examples. On a Delaware case-law evaluation, the paired fine-tuned models improved Recall@32K from 48.0% to 54.1% and NDCG@10 from 0.317 to 0.360 versus the base Nemotron pair; an agent using them cited more labeled cases at every tested token budget. The reported results are promising but come from bounded evaluations, and the article describes plans to expand testing rather than establishing performance across all legal research workloads.

[Read source](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research)

---

#### Incident-Informed Risk Scoring and Agentic Code Review

**Company:** datadog  
**Industry:** Tech

Datadog faces a growing volume of pull requests as coding agents accelerate development, increasing the absolute number of changes that can trigger production incidents and contributing to production freezes. It turns incident findings into reusable reliability rules, benchmarks review agents against a curated historical dataset, and uses an internally fine-tuned diff-risk model plus other signals to determine review depth. The company reports a lower incident ratio and lower-severity incidents, while noting that the absolute number of incidents has not necessarily fallen because shipping volume continues to grow; it did not provide a quantified before-and-after outcome.

[Read source](https://www.youtube.com/watch?v=qgA9xm4GuS4)

---

#### Retrieval-Based Long-History Context for Ads Ranking

**Company:** meta  
**Industry:** Tech

Meta adapted retrieval-augmented generation design patterns to make selected long-term user engagement history available to production ads-ranking models without processing each person’s entire history on every request. It indexes time- and topic-based history units, retrieves relevant and diverse context using query-conditioned scoring and maximal marginal relevance, and supplies the results as ranking features or older training examples. Meta reports deployment in major ads-ranking models since 2025, a 1% click-through-rate lift on Facebook Feed and Reels, and improved efficiency compared with linear history scaling; the article also reports a 1.2% conversion-rate lift, though it provides limited evaluation detail.

[Read source](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/)

---

#### Interpreting Agent Tool Selection with Sparse Autoencoders

**Company:** dataiku  
**Industry:** Tech

Dataiku’s open-source Kiji Inspector aims to make open-weight LLM agents’ tool choices more inspectable by extracting activations at decision tokens and interpreting them with sparse autoencoders (SAEs). The toolkit includes training and evaluation workflows, feature descriptions, and a vLLM patch for retrieving inference activations. In reported experiments, contrastive feature analysis and activation ablation provided promising evidence that selected features relate to tool choice, but the results are preliminary: the training data was synthetic and domain-specific, some tool types were not explained, and the approach requires access to model weights and substantial compute.

[Read source](https://www.infoq.com/presentations/explainable-ai-llm-agent-decisions/)

---

### Industry News

#### Governed Multi-Model Agents for Mission-Critical IT Operations

**Company:** dxc_technology  
**Industry:** Tech

DXC Technology built DXC OASIS to use AI agents for diagnosing and resolving IT operations tasks in regulated environments, where uncontrolled access to production systems would create significant risk. The platform uses Amazon Bedrock as a governed, multi-model substrate and DXC’s own harness for orchestration, operational context, authorization, human approval, and auditability. DXC reports that, since general availability in March 2026, the system has reduced resolution time by an average of 95% across 56 measured use cases, with diagnostic accuracy of at least 92% against senior engineer judgment; the source does not provide independent validation or detailed measurement methodology.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-dxc-technology-built-a-multi-model-ai-substrate-on-amazon-bedrock/)

---

#### Production Agentic Customer Engagement on Amazon Bedrock

**Company:** moengage  
**Industry:** Tech

MoEngage extended its customer-engagement platform with Merlin AI agents that let marketing and product teams draft, analyze, and modify campaigns through conversational interfaces, while other agents make customer-level channel and content decisions. The production architecture converts existing OpenAPI 3.0 APIs into MCP tools, hosts the MCP server on Amazon Bedrock AgentCore Runtime, and uses Claude models on Amazon Bedrock for reasoning and generation. MoEngage reports that one customer, Glance, achieved 50% faster campaign go-live, 38% higher push-notification click-through rates, and roughly three times as many content variants per campaign; broader reported results include lower manual effort and infrastructure costs. These outcomes are company-reported, and the source does not provide evaluation methods or independent validation.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-moengage-built-agentic-customer-engagement-on-amazon-bedrock-agentcore/)

---

#### Autonomous AI Agents for Corporate Treasury Operations

**Company:** trovata  
**Industry:** Finance

Trovata applies Amazon Bedrock and Amazon Bedrock AgentCore to embed natural-language treasury queries and persistent, rules- or schedule-driven agents in its cash and liquidity management platform. The agents use Trovata’s verified API layer to access multi-bank data, with role-based access controls and logged queries and actions intended to keep automation within enterprise permission boundaries. The company reports faster reporting and reconciliation, time savings, and lower TMS costs, but the published account does not detail how these figures were measured or provide independent evaluation results.

[Read source](https://aws.amazon.com/blogs/machine-learning/autonomous-treasury-agents-how-trovata-built-an-ai-native-solution-on-amazon-bedrock-and-agentcore/)

---

#### Culture-Aware Video Discovery for Entertainment Marketing

**Company:** social_department  
**Industry:** Media & Entertainment

Social Department built QuickSearch to help entertainment marketers find culturally relevant scenes, quotes, meme frames, and trend-aligned clips across large video libraries—queries that conventional metadata and semantic search cannot express well. The system combines asynchronous video understanding and indexing with independently refreshed trend data, then uses hybrid retrieval, reranking, and action-specific editorial ranking on AWS. Social Department reports that discovery work formerly taking three to four days can take about ten minutes; these are company-reported observations, not results from a controlled benchmark.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-social-department-built-culture-aware-video-discovery/)

---

#### Operating Internal AI Agents and Email Security Detection in Production

**Company:** adaptive_security  
**Industry:** Tech

Adaptive Security deployed GenAI in two distinct production settings: internal agents that assist employees, including a customer-support drafting bot, and a multi-stage email-security pipeline that classifies messages as safe or malicious. The company paired human feedback and later LLM-as-judge comparisons for the support bot with a purpose-built evaluation framework, trace review, offline experiments, shadow testing, and sampled analyst labels for email detection. The team reports that its ongoing evaluation work enabled dozens of pipeline changes, an almost 80% reduction in false-positive rate, and more than two-thirds lower LLM cost per email; it also found that offline results could fail on live traffic and that agents, evaluations, and tool permissions require continuing operational oversight.

[Read source](https://www.youtube.com/watch?v=y9dJET0EOvI)

---

#### Scaling Isolated Financial Operations Agents

**Company:** duco  
**Industry:** Finance

Duco, a financial-services operations platform, moved beyond traditional machine-learning models to build production agents for reconciliation onboarding and exception investigation using Amazon Bedrock and Bedrock AgentCore. Its design combines tenant-specific runtimes and tools, a multi-model strategy, and on-demand MCP skill loading that the company says reduced agent context from about 200,000 to 20,000 tokens while improving evaluated response quality. Duco reports reconciliation deployments up to 10× faster; one global bank reported 70% lower onboarding costs and more than 20% higher straight-through processing. The account is an AWS customer story, and it does not provide independent validation or detailed evaluation methodology for these results.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-duco-transforms-financial-data-automation-with-amazon-bedrock-agentcore/)

---

#### Operating Coding Agents with Cost-per-Task Evaluation and Production Monitoring

**Company:** airbnb  
**Industry:** Tech

Airbnb uses coding agents in AirChat and AirChat Remote, routing model requests through an internal LLM gateway to Amazon Bedrock. To manage frequent model changes and production costs, it evaluates candidate models and reasoning-effort settings on representative engineering tasks, then compares those results with CloudWatch runtime metrics and aggregated gateway usage. Airbnb reports that evaluations can support a deployment decision overnight and that, after moving heavy users from one expensive model to a newer alternative, their spend on the main model fell to about one-seventh with roughly the same request volume; these results are organization-specific and are not presented as an independent benchmark.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-airbnb-uses-cost-per-task-to-operate-coding-agents-on-amazon-bedrock/)

---

#### Cross-Region inference routing for global model serving

**Company:** salesforce  
**Industry:** Tech

Salesforce’s Agentforce Foundation team serves in-house and open-source models across more than 30 Regions, but independently provisioned regional endpoints fragmented capacity and made local shortages an availability risk. Salesforce tested Amazon SageMaker AI inference routing as a managed layer in its Internal Gateway, allowing eligible requests to use pre-deployed endpoints across Regions and accounts while keeping residency-constrained traffic local. In the reported saturation test, traffic began shifting after local requests returned errors, about 78% of probe traffic moved to the remote Region, and traffic returned gradually after recovery; the test also showed a substantial latency increase before errors triggered failover, highlighting that the router responds to health signals rather than latency alone.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-salesforce-is-advancing-global-scale-model-serving-with-cross-region-inference-routing-in-amazon-sagemaker-ai/)

---

#### Agentic Website Experimentation and Personalization

**Company:** coframe  
**Industry:** Tech

Coframe is developing an AI platform to help businesses analyze, create, and test website experiences without relying on large, manually coordinated teams of designers, engineers, and growth specialists. Its Jarvis assistant uses a background multi-agent workflow to assess websites, identify conversion opportunities, generate experiment concepts and page variants, and prepare changes for review and deployment. Coframe describes customer results as positive and names companies including Dropbox and Replit, but the material provides no measured conversion lift or detailed evaluation results; a Chase Bank walkthrough is presented as a hypothetical demonstration, not a customer deployment.

[Read source](https://www.youtube.com/watch?v=308BzMT3-IM)

---

#### Conversational AI for Bankruptcy Intake and Lead Qualification

**Company:** stretto  
**Industry:** Legal

Stretto replaced a short web form on Bankruptcy.com with Tara, a phone-based AI agent that conducts bankruptcy intake interviews, captures structured financial information, and applies attorney-defined rules to support lead qualification and routing. Built with Amazon Nova 2 Sonic on Amazon Bedrock, a Twilio audio connection, and a post-call Claude 3 Haiku extraction pipeline, the system was introduced in phases and tested for voice quality, interruptions, adversarial inputs, and consent workflows. Stretto reports approximately 96% data-extraction accuracy in testing, an average completed-call duration of about eight minutes, a 20% relative conversion-rate increase in early production, and a 95% reduction in per-minute voice cost versus its previous solution; these are company-reported results, with broader rollout and independent validation not described.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/)

---

#### Automated Improvement Harness for an AI Support Agent

**Company:** doordash  
**Industry:** Tech

DoorDash built an internal AI support agent to help engineers troubleshoot its ML platform, then added an automated harness to identify unresolved questions and improve the agent and its documentation. The harness evaluates responses against resolution outcomes, classifies gaps as knowledge, capability, utilization, or correctness issues, and runs scheduled workflows with deterministic controls and bounded LLM interpretation. DoorDash reports that during the first couple of months the full resolution rate increased by over 200% and the workflows caught about 100 knowledge-base corrections and patches; the post does not specify the baseline, evaluation-set size, or measurement methodology, so these figures are company-reported results rather than independently verifiable evidence.

[Read source](https://careersatdoordash.com/blog/building-an-automated-improvement-harness-for-an-ai-support-agent/)

---

### Cool Use Cases

#### Agentic AI for Laboratory Instrument Support

**Company:** natera  
**Industry:** Healthcare

Natera built SWARM to preserve equipment troubleshooting knowledge and reduce delays in support for laboratory instruments. The system uses two Amazon Bedrock AgentCore runtimes, a document-grounded knowledge base, and Jira event processing to generate diagnostic reports and support interactive engineering follow-up. In a reported 90-day production evaluation, SWARM reduced average first response time from 17.4 hours to about 8 minutes and generated a first response for 96.2% of incoming tickets. These results are promising, though the article’s accuracy comparisons apply to a smaller subset with engineer-verified resolutions, and some confidence-tier samples are limited.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-natera-designed-an-agentic-ai-system-for-lab-ops-with-amazon-bedrock-agentcore/)

---

#### Multi-agent AI assistant for loan servicing

**Company:** loanpro  
**Industry:** Finance

LoanPro built a production multi-agent assistant to help lender servicing agents quickly understand borrower accounts and choose appropriate next steps, replacing manual navigation across account fields, histories, and support workflows. Using Anthropic Claude models through Amazon Bedrock, Strands Agents SDK, and Amazon Bedrock AgentCore, the system retrieves live data from LoanPro APIs, produces account summaries, and recommends or invokes workflow actions. The source reports summaries in under 15 seconds, up to 15% shorter customer calls, and nearly 8% fewer internal support tickets; these are vendor-reported outcomes, and the article does not provide independent validation or detailed measurement methodology.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-loanpro-built-an-agentic-ai-loan-servicing-assistant-with-amazon-bedrock-agentcore/)

---

#### Automating Generative AI Risk Assessments

**Company:** standard_bank_group  
**Industry:** Finance

Standard Bank Group worked with AWS Professional Services to reduce the manual effort of assessing generative AI applications against its existing policies and external AI standards. It built an assessment pipeline in its own AWS account that gathers documentation and code evidence, tests live application behavior, and uses an Amazon Bedrock foundation model as a constrained LLM-as-a-judge to evaluate more than 300 controls. The bank reports that, across six assessments, the process generated a risk report in about two hours rather than the traditional two-week review period, and that risk scores improved by 14% after remediation. The assessment supports existing risk committee decisions; it does not certify regulatory compliance, and the reported results do not establish the judge’s accuracy across all use cases.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/)

---

#### Reliable Multi-Agent Assistance for a Developer Community

**Company:** scania  
**Industry:** Tech

A developer-community operator built a Discord assistant to help roughly 5,700 members with onboarding, mentorship, project collaboration, and technical research that would otherwise require a human moderator to answer. The system uses Google Agent Development Kit (ADK) with Gemini 2.5 Flash, a thin routing agent, and specialized sequential and parallel agents. Production debugging exposed a streaming-loop bug that could return an early, incorrect branch result and stop other research from being synthesized; the implementation was changed to wait for all branches before replying, with a regression test added. The deployment also includes PII sanitization, caching, date injection, and lightweight Cloud Logging. The operator reports moving from Cloud Run to an E2 micro VM reduced the bot’s monthly cost from about $47 to roughly $3–4, while a separate issue with parallel branches producing conflicting outputs remains unresolved.

[Read source](https://www.youtube.com/watch?v=aHcf51UADUY)

---

#### Guardrails and Evaluation for an AI Small-Business Marketing Agent

**Company:** google  
**Industry:** Tech

Google Labs built an AI marketing product to help small businesses create on-brand business profiles, campaigns, and generated product imagery, with options to publish content to advertising and social platforms. Because multi-step agents can produce incomplete or poor outputs, compound errors, respond unpredictably to unusual inputs, and incur uncontrolled costs, the product uses scoped workflows, structured checks, bounded retries, user review, and separate quality evaluation and red-team testing. The approach is designed to make launch risks more manageable and to let Google loosen guardrails as model capabilities improve; the case describes these practices but does not report quantified production outcomes.

[Read source](https://www.youtube.com/watch?v=SFUkw0jVtuI)

---

### Tools & Infrastructure

#### GraphRAG Assistant for Pharmaceutical Manufacturing Documentation

**Company:** novo_nordisk  
**Industry:** Healthcare

Novo Nordisk’s Tablet-area Manufacturing Technology team developed an agentic AI assistant to help staff find current, in-scope manufacturing requirements across a large controlled-document portfolio. The system combines a curated knowledge graph in Amazon Neptune with hybrid lexical and vector search in Amazon OpenSearch Serverless, then uses Amazon Bedrock AgentCore agents to clarify ambiguous questions, retrieve and rerank evidence, and produce cited answers grounded in approved, effective documents. Novo reports that some SME tasks that previously took hours or days can be completed in minutes; the article does not provide quantified evaluation results or broader deployment metrics.

[Read source](https://aws.amazon.com/blogs/machine-learning/novo-nordisk-modernizes-manufacturing-process-documents-with-amazon-bedrock-agentcore/)

---

#### Agentic Test Orchestration for Regulated BFSI Workflows

**Company:** tcs  
**Industry:** Finance

TCS built a multi-tenant agentic test orchestrator for banking, financial services, and insurance clients to reduce the manual work between requirements and reviewable test evidence. Hosted on Amazon Bedrock AgentCore, specialized agents use project-scoped retrieval to generate and validate scenarios, Gherkin, and Java or Python tests, then route API and browser tests to appropriate Amazon ECS environments. TCS reports that a controlled benchmark of approximately 100 scenarios reduced average engineer effort from about two hours to 14 minutes per scenario—an 88% reduction—though the result is an internal comparison and may vary by workload. The system is designed to assist, not replace, quality engineers, who remain responsible for risk analysis and release decisions.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-tcs-built-an-agentic-test-orchestrator-with-amazon-bedrock-agentcore/)

---

#### Grounding Industrial AI in Plant Control and Verified Computation

**Company:** crossnokaye  
**Industry:** Other

CrossnoKaye’s ATLAS automation platform and AURA AI system address the difficulty of diagnosing industrial problems when equipment topology, control logic, alarms, and sensor data are split across vendor systems. Running on AWS, AURA uses Amazon Bedrock models to investigate plant state and Amazon Bedrock AgentCore Code Interpreter to execute Python analyses in isolated microVMs, with schema validation, cited evidence, and human review. CrossnoKaye reports deployment across more than 100 facilities and says investigations that previously took hours can produce cited Briefs in under four minutes; its operational and performance results are company-reported and are not independently validated in the source.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-crossnokaye-grounds-physical-ai-with-amazon-bedrock-agentcore/)

---

#### Governing and operating enterprise agent fleets

**Company:** bmw_group  
**Industry:** Automotive

BMW Group’s R&D organization, with more than 12,500 developers maintaining vehicle software and connected-vehicle services, describes a framework for scaling agentic AI without leaving governance to individual teams. The approach combines external policy enforcement, a registry, reusable MCP tools/skills/flows, specialized agents, infrastructure as code, and CI/CD gates for security, testing, evaluation, and deployment, with runtime monitoring for drift. BMW reports qualitatively that shared templates and automated controls reduced development costs, helped teams move agents to production faster, and improved quality; the article does not provide quantified results or independently measured comparisons.

[Read source](https://aws.amazon.com/blogs/machine-learning/how-the-bmw-group-governs-hundreds-of-agents-across-thousands-of-developers/)

---

## Closing

Have a use case worth featuring next week? Reply to share it.
