# BLACK GLASS
## Autonomous Security Research & Penetration Testing Platform
### Project Definition and Product Vision

You are being tasked with researching, designing and creating a complete software application called **Black Glass**.

Black Glass is a substantially expanded, independently developed evolution of the architectural concept behind ARTEX, an autonomous penetration testing harness.

This is not simply an AI chatbot with security tools attached. It is an interconnected, multi-agent security environment in which specialised AI agents collaborate, plan, investigate, analyse infrastructure, validate findings and communicate their discoveries through a unified operator workspace.

The objective is to create a fully realised Windows application, hosted through Docker, with a sophisticated visual interface and an intelligent multi-agent operating environment.

The finished product should be something that an operator can launch, configure, interact with and use as a complete security research and validation platform.

---

# 1. ARTEX RESEARCH

The initial subject of investigation is ARTEX.

Research what ARTEX actually is, how it operates, its architectural philosophy, its use of AI models, agent coordination, tools, harnesses, prompts and contextual environments.

Understand the relationship between its planning agent, primary agent and worker agents, as well as how they collaborate to accomplish an operator-defined objective.

Examine how ARTEX manages tool access, agent context, information sharing, discoveries, infrastructure relationships and operator interaction.

The objective is to understand the underlying concept, identify its most valuable characteristics and establish how Black Glass can become a considerably more capable and sophisticated implementation of the same general idea.

Research should include publicly available documentation, repositories, demonstrations, technical references and visual material.

ARTEX is a reference point, not a limitation on what Black Glass can become.

---

# 2. WHAT BLACK GLASS IS

Black Glass is an intelligent, multi-agent security research and penetration testing environment.

An operator provides an objective and the relevant scope. Black Glass coordinates a collection of specialised AI agents to investigate that objective within its designated environment.

The platform revolves around three fundamental participants:

**The Main Agent**

The primary intelligence and operator-facing interface. It understands the operator's objectives, maintains overall context, communicates with the other agents and provides a unified representation of the investigation.

**The Planning Agent**

The central planning intelligence. It evaluates objectives, establishes investigative priorities, coordinates work and assesses the discoveries returned by other agents.

**Worker Agents**

A variable collection of specialised agents working on independent responsibilities. They share relevant information, communicate with the planning agent and contribute observations, evidence and discoveries to the overall investigation.

The platform should support a variety of different AI models and providers, with different models being assigned to different responsibilities.

Black Glass is intended to create an environment in which multiple AI agents can work together as a coordinated security research team rather than as disconnected model conversations.

---

# 3. THE AGENT ENVIRONMENT

Every agent within Black Glass has an individual identity, responsibility, working context and set of available capabilities.

The agents exist within a common project environment but do not necessarily share identical information or permissions.

The operator should have visibility into the responsibilities, activities, communications and progress of every agent.

The environment includes:

- A primary coordinating intelligence.
- A dedicated planning intelligence.
- Multiple independently operating workers.
- Individual agent contexts.
- Shared project knowledge.
- Internal agent communication.
- Task allocation and reassignment.
- Persistent working history.
- Individual tool availability.
- Agent-specific instructions.
- Model selection and configuration.
- Continuous coordination and reassessment.

Workers should be able to communicate discoveries, request information, share relevant observations and receive updated objectives.

The Planning Agent should evaluate incoming information and determine its relevance to the wider investigation.

The system should distinguish between proposed observations, established facts, unverified hypotheses and validated findings.

The operator should be able to inspect and understand these relationships.

---

# 4. THE SECURITY RESEARCH ENVIRONMENT

Black Glass is fundamentally intended for authorised penetration testing, vulnerability research, application security analysis and security validation.

Its environment is designed around designated testing infrastructure and an isolated laboratory.

The platform should understand the difference between the operator's research material, the designated testing environment and assets that are outside the applicable scope.

Its capabilities encompass:

- Infrastructure discovery.
- Application analysis.
- Source-code analysis.
- Service and configuration assessment.
- Vulnerability research.
- Security weakness identification.
- Finding validation.
- Evidence collection.
- Technical reporting.
- Remediation tracking.
- Retesting and verification.

The operator should be able to configure the available environment, services, resources and permitted outbound research connectivity.

The laboratory should be capable of hosting applications and services that agents can inspect and validate.

Agent capabilities should correspond to their individual responsibilities and the permissions assigned to them.

An individual agent should not be able to independently redefine its permissions or expand the project's designated testing scope.

---

# 5. CONTEXT, INSTRUCTIONS AND TOOL ACCESS

An essential characteristic of Black Glass is the quality of the environment in which its AI agents operate.

Agents should have sufficiently detailed contextual understanding to perform their responsibilities without continuously requiring the operator to restate information.

This includes understanding:

- The overall project.
- The current objective.
- The applicable scope.
- Their individual responsibility.
- Available tools.
- Their working environment.
- Previous discoveries.
- Relevant agent communications.
- Existing evidence.
- Current task progress.

The platform should have a dedicated instruction and context system for its AI participants, including an AGENTS.md-style project instruction framework.

Different agents should have different contextual responsibilities rather than receiving an identical generic instruction set.

Black Glass should support a diverse collection of tools and integrations, including file analysis, source-code inspection, scripting, local test execution, documentation retrieval, web research, evidence handling and compatible external tool integrations.

The available tools and execution capabilities should be visible and understandable to the operator.

---

# 6. THE VISUAL DISCOVERY SYSTEM

One of the defining characteristics of Black Glass is its connected visual representation of the entire investigation.

The operator should not have to interpret the platform exclusively through chat messages, terminal output or conventional tables.

The environment should have a comprehensive graph-based visual suite in which discoveries, infrastructure, relationships, tasks and evidence are represented spatially.

### Exploration Graph

The Exploration Graph represents the intellectual progression of an investigation.

It includes objectives, agent activity, intentions, observations, facts, hypotheses, findings, evidence and planning decisions.

The graph should make it possible to follow how a discovery originated, which agent contributed it, what evidence supports it and how it relates to the overall objective.

### Infrastructure Graph

The Infrastructure Graph represents the environment being investigated.

It includes applications, services, containers, networks, endpoints, dependencies, relationships and relevant infrastructure information.

The operator should be able to understand the environment as an interconnected system rather than a disconnected inventory of assets.

### Exploit and Validation Graph

The Exploit and Validation Graph represents potential weaknesses, their affected components, relevant relationships, supporting evidence and validation status.

It should distinguish between suspected issues and confirmed findings.

The graph should make the relationships between weaknesses, their prerequisites, potential impact, evidence and remediation understandable.

### Scope Graph

The Scope Graph visually represents the designated environment and its boundaries.

It should communicate which assets are included, excluded, discovered, examined, validated or awaiting attention.

### Connected Discovery Model

These visualisations should not exist independently.

An observation made by a worker should be capable of becoming part of the wider investigation once assessed by the planning intelligence.

The relevant graph, asset information, evidence references and investigation status should reflect the accepted information.

The operator should be able to follow the progression of these discoveries in real time.

---

# 7. THE OPERATOR WHITEBOARD AND SHARED WORKSPACE

Black Glass should have a dedicated interactive workspace.

This is the common environment in which the operator can understand and participate in the investigation.

It encompasses agent activity, discoveries, infrastructure relationships, task progress, evidence, annotations and communications.

The whiteboard should allow the operator to visually explore and interpret the investigation, inspect connected findings, add annotations and communicate additional context.

Agents should contribute relevant structured discoveries to this environment.

The operator should be able to observe the collective work of the agents without having to navigate separate conversations to understand what is happening.

The interface should make it immediately apparent what is being investigated, what has been discovered, what is currently happening and what remains outstanding.

---

# 8. AGENT COMMUNICATION AND COORDINATION

Communication between agents is a fundamental part of Black Glass.

It should not be limited to the Main Agent receiving isolated final responses from individual workers.

Agents should exist within a connected working environment in which relevant information can be shared and coordinated.

The system should represent:

- Agent-to-agent communication.
- Planning instructions.
- Worker assignments.
- Discovery submissions.
- Requests for additional information.
- Progress updates.
- Task dependencies.
- Planning decisions.
- Execution failures.
- Operator interventions.

The operator should be able to inspect the internal communication environment and understand how the different agents contribute to the same objective.

Agent activity, communication and task status should be represented throughout the interface.

---

# 9. EXECUTION RELIABILITY

Black Glass is intended to operate as a persistent, dependable working environment.

Failures should be identifiable, recorded and understandable.

The system should support automatic retries for recoverable upstream failures, with up to five attempts using appropriate variations where applicable.

Permission failures, scope violations and other non-recoverable conditions should be reported rather than repeatedly retried.

The operator should be able to inspect failures, their origins, affected agents and the relevant execution history.

Failed operations should not silently disappear or cause the wider investigation to lose its working context.

---

# 10. MODEL PROVIDERS AND CONFIGURATION

Black Glass should include a dedicated model-management environment.

The operator should be able to configure multiple LLM providers, input their API credentials, select individual models and assign those models to different participants in the agent environment.

The platform should accommodate providers such as:

- Anthropic.
- OpenAI.
- OpenAI-compatible providers.
- Local model providers.
- Additional compatible services.

Different agent roles should be independently configurable.

The operator should be able to see which model is assigned to which agent and understand the associated usage.

Model profiles should represent connection information, model identity, context capabilities, usage, costs and connection status.

API credentials should remain protected within the application.

---

# 11. VISUAL IDENTITY AND USER EXPERIENCE

The visual experience is a major component of the Black Glass identity.

The application should feel like a premium, modern desktop web application with a distinct visual personality.

**Linear is the primary design reference.**

Study its design language, interface density, typography, layouts, spacing, transitions, navigation and interaction patterns.

X and other contemporary web applications are secondary references.

The intention is to create an interface that feels futuristic, refined, animated and exceptionally well composed without becoming visually overwhelming.

### Dark mode

Dark mode is the primary visual identity.

It should feel comfortable during extended working sessions.

Its visual language should include:

- Deep charcoal surfaces.
- Restrained accent colours.
- Refined typography.
- Carefully layered panels.
- Subtle borders.
- Sophisticated graph visualisation.
- Clear activity indicators.
- Excellent readability.
- Consistent spacing.

Avoid excessive glowing effects, overly saturated colours and unnecessary decorative elements.

### Light mode

Light mode should have its own considered visual identity.

It should feel clean, contemporary and technically sophisticated, with a carefully composed visual hierarchy.

### Motion and animation

Motion is an important part of the product experience.

The application should have refined transitions, responsive interactions, live graph changes, animated agent states, node connections, activity updates and contextual interface feedback.

Research modern motion design and animation practices.

Animations should make the application feel alive and responsive while preserving readability and comfort.

The overall design should feel cohesive across every part of the platform.

---

# 12. WINDOWS APPLICATION AND DOCKER ENVIRONMENT

Black Glass is intended for Windows 11.

The application should be hosted through Docker and operate as a locally accessible web-based desktop experience.

Its environment should support:

- The main application.
- Agent orchestration.
- Model integrations.
- Worker environments.
- Laboratory applications.
- Persistent project data.
- Task history.
- Evidence storage.
- Application configuration.

The operator should be able to launch, stop, monitor and manage the platform through an understandable Windows experience.

Important project information, model configuration, task history, findings and evidence should persist between application sessions.

The platform should remain usable as the number of agents, tasks, discoveries and visual relationships grows.

---

# 13. THE FINISHED BLACK GLASS EXPERIENCE

The intended finished product is a single unified environment with the following characteristics:

**Intelligence:** Multiple specialised AI agents working towards shared objectives.

**Coordination:** A central planning and communication environment connecting the agents.

**Context:** Individually maintained agent instructions, working information and capabilities.

**Security:** A designated laboratory environment with clearly defined scope and execution permissions.

**Research:** Application, infrastructure and vulnerability research capabilities.

**Discovery:** Interconnected graphs representing infrastructure, investigation and findings.

**Visualisation:** An interactive whiteboard and live operator workspace.

**Model flexibility:** Multiple configurable LLM providers and agent-specific model assignments.

**Reliability:** Persistent task state, recoverable failures and comprehensive activity history.

**Presentation:** An exceptionally refined dark and light visual experience inspired by modern premium software.

**Deployment:** A fully operational Windows-compatible application hosted through Docker.

---

# 14. PROJECT EXPECTATION

Black Glass is the product being created, not simply a theoretical architecture.

The objective is to produce a complete, functional application whose interface, agent environment, visualisations and underlying services represent the product described above.

The final experience should feel like an advanced security research command environment in which an operator coordinates an intelligent team of specialised AI agents.

It should be visually compelling, technically mature, extensible and capable of supporting increasingly complex research projects.

The research into ARTEX establishes the conceptual foundation. Black Glass is the independent product that emerges from that research.

The defining ambition is to create an environment in which the entire security research process, its participating intelligence, its discoveries, its infrastructure and its evidence are represented within one connected, living workspace.
