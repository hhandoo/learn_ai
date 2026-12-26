Below is a comprehensive prompt reference covering all the prompt types, techniques, agentic workflows, software engineering prompts, and prompt architectures we discussed.

I've structured it as **Markdown tables with practical examples**, primarily using software development, cybersecurity, enterprise applications, and Claude Code scenarios.

You can copy the tables directly into a `.md` file, GitHub README, Notion, or Obsidian.

# **Complete AI Prompt Engineering Reference**

## **1. Fundamental prompt types**

These define the purpose and structure of instructions given to an AI model.

| Prompt type              | Explanation                                                                                                         | Example                                                                                                                                                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **System Prompt**        | Establishes the AI's fundamental identity, behavioural rules, boundaries, and operating principles.                 | `You are a principal software architect. Always prioritize security, reliability, maintainability, and correctness. Never claim to have executed tests that you haven't run.` |
| **Developer Prompt**     | Provides application-level instructions about how the AI should operate within a particular product or environment. | `When working on this repository, use Django REST Framework for APIs, PostgreSQL for persistence, and follow the established project architecture.`                           |
| **User Prompt**          | Contains the actual request submitted by the user.                                                                  | `Audit my Django application for security vulnerabilities and fix all confirmed issues.`                                                                                      |
| **Context Prompt**       | Provides background information that helps the AI understand the task and its environment.                          | `The application uses Next.js, Django, PostgreSQL, Cloud Run, and Google Cloud Storage. The database stores metadata, not actual dataset files.`                              |
| **Instruction Prompt**   | Provides explicit directions about what the AI must do.                                                             | `Inspect every API endpoint, identify authorization weaknesses, implement fixes, and execute the relevant regression tests.`                                                  |
| **Role Prompt**          | Assigns the AI a professional role or area of expertise.                                                            | `Act as a principal cloud security architect with expertise in AWS, Azure, GCP, Kubernetes, and OWASP.`                                                                       |
| **Task Prompt**          | Defines a specific assignment, its objectives, scope, and expected completion criteria.                             | `Migrate the existing authentication system to secure JWT-based authentication without breaking existing integrations.`                                                       |
| **Constraint Prompt**    | Specifies restrictions and conditions that the AI must respect.                                                     | `Do not modify database schemas without migration scripts. Do not remove existing API functionality. Never expose credentials.`                                               |
| **Output-format Prompt** | Specifies the required structure and format of the AI's response.                                                   | `Return the findings in Markdown with severity, affected component, evidence, remediation, and test results.`                                                                 |
| **Persona Prompt**       | Defines the communication style, attitude, and interaction characteristics of the AI.                               | `Communicate like a senior engineering lead. Be direct, technically precise, critical of weak implementations, and avoid unnecessary explanations.`                           |

## **2. Advanced prompting techniques**

These techniques influence how an AI approaches a problem, learns from examples, evaluates alternatives, and produces results.

| Prompting technique                  | Explanation                                                                                       | Example                                                                                                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Zero-shot Prompting**              | Asks the AI to complete a task without providing examples.                                        | `Write a Python function that validates an Indian PIN code.`                                                                                                                        |
| **One-shot Prompting**               | Provides one example of the desired input/output behaviour.                                       | `Example: Input: 110001 → Output: Valid. Now write a validator that follows the same convention.`                                                                                   |
| **Few-shot Prompting**               | Provides multiple examples so the AI can recognize patterns and reproduce the expected behaviour. | `110001 → Valid; 12345 → Invalid; 560001 → Valid. Implement a validator using these examples.`                                                                                      |
| **Chain-of-Thought (CoT) Prompting** | Encourages structured problem-solving and intermediate reasoning.                                 | `Analyze the root causes of this database deadlock. Provide a concise explanation of the key reasoning and supporting evidence before proposing a fix.`                             |
| **Step-by-step Prompting**           | Instructs the AI to execute a task in a defined sequence.                                         | `First inspect the schema, then inspect queries, identify bottlenecks, optimize indexes, and finally benchmark the changes.`                                                        |
| **Self-Consistency Prompting**       | Compares independent solution approaches to identify a more reliable answer.                      | `Evaluate three independent approaches to distributed transaction management. Compare their correctness, failure handling, and operational complexity.`                             |
| **Tree-of-Thought (ToT)**            | Explores multiple possible solution paths before selecting one.                                   | `Explore PostgreSQL partitioning, sharding, and distributed databases for this workload. Compare their trade-offs and select the most suitable architecture.`                       |
| **ReAct Prompting**                  | Combines reasoning, tool usage, observations, and subsequent actions in an iterative workflow.    | `Inspect the repository, run relevant tests, examine failures, modify the affected code, and rerun the tests until the acceptance criteria are met.`                                |
| **Reflection Prompting**             | Asks the AI to review its previous work and identify improvements.                                | `Review your implementation. Identify overlooked edge cases, unnecessary complexity, and potential regressions. Improve the implementation where justified.`                        |
| **Self-Critique Prompting**          | Makes the AI evaluate its output against explicit quality standards.                              | `Score this API implementation against OWASP API Security Top 10, maintainability, error handling, and test coverage. Identify every failed criterion.`                             |
| **Decomposition Prompting**          | Breaks a large problem into smaller, manageable tasks.                                            | `Divide the enterprise security audit into authentication, authorization, API security, database security, infrastructure, dependencies, and frontend security.`                    |
| **Meta-Prompting**                   | Asks an AI to create, optimize, or evaluate another prompt.                                       | `Create a comprehensive Claude Code master prompt for auditing a production-grade SaaS platform. Include security, performance, compliance, testing, and remediation requirements.` |

## **3. Agentic AI and autonomous workflow prompts**

These are especially useful for Claude Code, OpenHands, Codex, and other AI coding agents.

| Prompt type                       | Explanation                                                                                     | Example                                                                                                                                                                                                               |
| --------------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agent Prompt**                  | Defines the agent's responsibilities, capabilities, boundaries, and operating behaviour.        | `You are an autonomous repository maintenance agent. Inspect, diagnose, implement, test, and document changes while respecting project constraints.`                                                                  |
| **Planning Prompt**               | Requires the agent to develop an execution plan before modifying anything.                      | `Inspect the complete repository and create a prioritized implementation plan. Identify dependencies, risks, affected components, and testing requirements.`                                                          |
| **Execution Prompt**              | Instructs the agent to carry out an approved plan.                                              | `Execute the approved implementation plan. Complete each phase, validate changes, and document unresolved issues.`                                                                                                    |
| **Tool-use Prompt**               | Defines how and when the agent should use its available tools.                                  | `Use terminal commands for repository inspection, Git for change tracking, test runners for validation, and browser automation for UI verification.`                                                                  |
| **Orchestration Prompt**          | Coordinates several agents, workflows, or specialized tasks.                                    | `Coordinate frontend, backend, security, and QA agents. Establish task dependencies, avoid conflicting file modifications, and consolidate their findings.`                                                           |
| **Delegation Prompt**             | Assigns independent subtasks to specialized agents.                                             | `Delegate the frontend accessibility audit to the UI agent and the API authorization audit to the security agent. Require evidence and independent reports.`                                                          |
| **Verification Prompt**           | Requires independent validation that completed work meets its requirements.                     | `Verify every implemented fix using relevant automated tests, static analysis, and manual checks. Do not accept unverified claims.`                                                                                   |
| **Debugging Prompt**              | Directs the AI to identify the underlying cause of a defect and resolve it.                     | `Reproduce the intermittent API timeout, inspect logs and traces, identify the root cause, implement a fix, and verify it under representative conditions.`                                                           |
| **Recovery Prompt**               | Defines how the agent should handle failed commands, broken changes, and unexpected situations. | `If a migration fails, stop dependent operations, preserve the existing data, inspect the failure, and develop a safe recovery procedure before retrying.`                                                            |
| **Continuous Improvement Prompt** | Encourages the agent to identify justified improvements beyond the immediate task.              | `After completing the requested changes, identify additional opportunities to improve performance, security, maintainability, and operational reliability. Do not implement unrelated changes without justification.` |
| **Security Audit Prompt**         | Directs systematic security analysis and vulnerability remediation.                             | `Perform a complete application security assessment covering OWASP risks, authentication, authorization, secrets, dependencies, infrastructure, and data exposure.`                                                   |
| **Quality Assurance Prompt**      | Defines how software quality should be assessed and validated.                                  | `Test critical business workflows, edge cases, error handling, API contracts, accessibility, and regression scenarios. Produce an evidence-based QA report.`                                                          |

## **4. Specialized software engineering prompts**

These prompts are focused on particular engineering disciplines and development activities.

| Prompt type                         | Explanation                                                                                      | Example                                                                                                                                                                              |
| ----------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Architecture Prompt**             | Designs or evaluates the overall technical architecture of an application.                       | `Design a highly available, fault-tolerant SaaS architecture capable of scaling horizontally across multiple regions.`                                                               |
| **Frontend Design Prompt**          | Defines frontend architecture, visual design, UX, accessibility, and interactions.               | `Redesign the dashboard with a distinctive enterprise visual identity. Avoid generic AI-generated aesthetics, excessive gradients, repetitive cards, and unnecessary animations.`    |
| **Backend Engineering Prompt**      | Focuses on backend business logic, API design, integrations, and service reliability.            | `Review the Django backend for transaction safety, API consistency, authorization enforcement, and scalable request processing.`                                                     |
| **Database Design Prompt**          | Designs database structures, relationships, indexes, constraints, and data integrity mechanisms. | `Review the PostgreSQL schema for normalization, referential integrity, indexing, query efficiency, and migration safety.`                                                           |
| **Code Review Prompt**              | Evaluates existing code for defects, maintainability, security, and coding standards.            | `Review every changed file. Identify logic defects, duplicated code, unsafe patterns, unnecessary abstractions, and potential regressions.`                                          |
| **Refactoring Prompt**              | Improves internal code structure while preserving intended external behaviour.                   | `Refactor the ingestion module to reduce duplication and improve separation of concerns without changing its public API or business logic.`                                          |
| **Performance Optimization Prompt** | Identifies bottlenecks and improves execution efficiency.                                        | `Profile the API, database queries, and background workers. Identify bottlenecks and optimize them using measurable benchmarks.`                                                     |
| **Scalability Prompt**              | Evaluates whether the application can handle growing workloads and concurrency.                  | `Evaluate the system for horizontal scalability, connection pooling, caching, queue throughput, database contention, and backpressure.`                                              |
| **Penetration Testing Prompt**      | Guides authorized testing to identify exploitable vulnerabilities.                               | `Perform authorized security testing against the staging environment. Test authentication, access control, injection, session handling, and exposed services.`                       |
| **Compliance Prompt**               | Evaluates the application against relevant legal, regulatory, and industry requirements.         | `Assess the application's applicable GDPR, Indian DPDP Act, contractual, and industry compliance obligations. Identify gaps and provide evidence-based remediation recommendations.` |
| **Documentation Prompt**            | Produces technical, operational, and user-facing documentation.                                  | `Generate accurate installation instructions, architecture documentation, API references, deployment guides, and troubleshooting procedures based on the actual implementation.`     |
| **Regression Testing Prompt**       | Checks that new modifications have not broken existing functionality.                            | `Run targeted and relevant regression tests covering existing authentication, dataset discovery, API access, downloads, and subscription workflows.`                                 |

## **5. Advanced prompt architectures**

These describe how multiple instructions, prompts, and workflows are organized.

| Prompt architecture     | Explanation                                                                                                                                    | Example                                                                                                                                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Master Prompt**       | A comprehensive prompt containing the main objectives, requirements, execution strategy, constraints, and deliverables for a large assignment. | `Conduct a complete enterprise security audit, remediate vulnerabilities, redesign the frontend, improve backend reliability, validate functionality, and produce a final report.`          |
| **Mega Prompt**         | An extensive instruction set combining multiple roles, disciplines, requirements, and workflows into one large prompt.                         | `Act as a principal architect, security engineer, frontend designer, backend engineer, DevOps specialist, and QA lead. Assess and improve the entire platform.`                             |
| **Multi-stage Prompt**  | Divides a task into predefined phases with separate completion criteria.                                                                       | `Phase 1: Discovery. Phase 2: Architecture review. Phase 3: Implementation. Phase 4: Testing. Phase 5: Final verification.`                                                                 |
| **Recursive Prompt**    | Repeats a process using previous outputs to improve subsequent iterations.                                                                     | `Review the implementation, identify defects, improve it, rerun the tests, and repeat until all defined acceptance criteria pass or a blocker is documented.`                               |
| **Dynamic Prompt**      | Adapts instructions based on changing information or task context.                                                                             | `If the application uses PostgreSQL, evaluate PostgreSQL-specific optimizations. If it uses MySQL, evaluate the corresponding MySQL architecture.`                                          |
| **Conditional Prompt**  | Defines different actions based on specified conditions.                                                                                       | `If a vulnerability is confirmed, assess its impact and implement a safe fix. If exploitation cannot be confirmed, document the evidence and uncertainty without claiming a vulnerability.` |
| **Hierarchical Prompt** | Organizes instructions into levels of authority and scope.                                                                                     | `Follow system instructions first, project-wide rules second, module-specific instructions third, and task-specific requirements within those boundaries.`                                  |
| **Modular Prompt**      | Separates reusable instructions into independent components.                                                                                   | `Load the common engineering standards, then apply the frontend module, security module, database module, and testing module as relevant.`                                                  |
| **Prompt Chain**        | Connects multiple prompts so that one stage's output becomes the next stage's input.                                                           | `Prompt 1: Analyze requirements. Prompt 2: Design architecture. Prompt 3: Implement code. Prompt 4: Test. Prompt 5: Audit the final implementation.`                                        |
| **Ensemble Prompting**  | Uses multiple independent models or evaluations to compare results and improve confidence.                                                     | `Ask three independent reviewers to assess the architecture for security, performance, and maintainability. Compare their findings and resolve disagreements using evidence.`               |

# **6. Additional important prompting concepts**

There are several other concepts worth knowing, especially when building advanced AI agents.

| Concept                                         | Explanation                                                                              | Example                                                                                                                                                   |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Grounding Prompt**                            | Requires answers to be based on supplied documents, source code, or verifiable evidence. | `Base all architectural recommendations on the actual repository. Do not invent modules, APIs, or dependencies.`                                          |
| **Retrieval-Augmented Generation (RAG) Prompt** | Instructs an AI to use retrieved external knowledge as supporting context.               | `Search the internal documentation for the authentication specification before answering. Cite the relevant document sections.`                           |
| **Guardrail Prompt**                            | Defines behavioural and safety restrictions.                                             | `Never execute destructive database operations without explicit approval. Never expose secrets or personal data.`                                         |
| **Adversarial Prompt**                          | Tests a system by presenting hostile or unexpected inputs.                               | `Evaluate whether the API correctly handles malformed requests, privilege escalation attempts, and unexpected input combinations.`                        |
| **Boundary-testing Prompt**                     | Focuses on edge cases and limits.                                                        | `Test zero, negative, null, extremely large, malformed, duplicate, and concurrent inputs.`                                                                |
| **Calibration Prompt**                          | Encourages the AI to communicate uncertainty and confidence appropriately.               | `Separate verified findings, likely issues, assumptions, and unknowns. Never present speculation as confirmed fact.`                                      |
| **Few-agent Debate**                            | Uses agents with different viewpoints to challenge proposed decisions.                   | `Have the architecture agent propose a solution and the security agent challenge its assumptions. Resolve disagreements with evidence.`                   |
| **Acceptance Criteria Prompt**                  | Defines objectively measurable conditions for considering a task complete.               | `The task is complete only when all critical tests pass, no new high-severity vulnerabilities remain, and all API contracts are preserved.`               |
| **Negative Prompt**                             | Explicitly describes things the AI must not generate or do.                              | `Do not use generic dashboard templates, unnecessary gradients, excessive rounded cards, placeholder content, or decorative UI elements without purpose.` |
| **Few-shot Structured Output**                  | Uses examples to teach a consistent structured response format.                          | `For every finding, return: ID, Severity, Component, Evidence, Impact, Fix, Verification.`                                                                |

# **7. How to combine these prompts in a real Claude Code project**

For an enterprise application such as HanduEDGE or a data engineering library such as HanduFLOW, I recommend this architecture:

## **Recommended prompt architecture**

Layer 1

**System instructions**

AI identity, behavioural principles, safety boundaries and operating rules.

Layer 2

**Developer / project instructions**

CLAUDE.md, architecture, coding standards, technology stack, project constraints.

Layer 3

**Skills, MCP and specialized agents**

Security, frontend, backend, database, legal research, DevOps, QA and other specialist capabilities.

Layer 4

**Master task prompt**

Objectives, task scope, deliverables, constraints and acceptance criteria.

Layer 5

**Planning and orchestration**

Task decomposition, agent delegation, dependencies and execution planning.

Layer 6

**Execution and tool use**

Repository inspection, implementation, terminal commands, browser testing and integrations.

Layer 7

**Independent verification**

Testing, security review, self-critique, regression validation and final reporting.

*Note: This is a recommended organizational architecture, not a literal Claude Code instruction-priority hierarchy. Claude Code has its own instruction precedence and mechanisms.*

## **8. Copy-ready master prompt template**

Here is a reusable structure you can adapt to almost any substantial Claude Code assignment.

# MASTER TASK PROMPT

## 1. ROLE AND EXPERTISE

Act as a team of senior specialists with expertise in:

- Software architecture
- Frontend and UX engineering
- Backend engineering
- Database engineering
- Cybersecurity
- Cloud and DevOps
- Quality assurance
- Legal and regulatory research (where applicable)

Use relevant available skills, tools, documentation, and specialist agents.

## 2. PROJECT CONTEXT

[Describe the project, technology stack, architecture, infrastructure, and existing functionality.]

## 3. PRIMARY OBJECTIVES

[Describe exactly what needs to be achieved.]

## 4. SCOPE OF WORK

[Define the modules, repositories, services, and components that must be inspected or modified.]

## 5. EXECUTION METHODOLOGY

1. Inspect the existing implementation.
2. Understand the architecture and dependencies.
3. Identify risks, defects, and improvement opportunities.
4. Develop a prioritized implementation plan.
5. Implement changes systematically.
6. Execute relevant automated and manual tests.
7. Perform independent verification.
8. Document all changes and unresolved issues.

## 6. CONSTRAINTS

- Preserve existing functionality unless explicitly instructed otherwise.
- Avoid unnecessary dependencies and architectural complexity.
- Never fabricate test results.
- Never ignore security vulnerabilities.
- Never expose credentials or sensitive information.
- Do not perform destructive operations without authorization.
- Follow existing project conventions unless there is a justified reason to change them.

## 7. QUALITY REQUIREMENTS

- Production-grade implementation.
- Secure coding practices.
- Maintainable architecture.
- Reliable error handling.
- Appropriate performance and scalability.
- Comprehensive test coverage for critical functionality.
- Accurate documentation.

## 8. ACCEPTANCE CRITERIA

[Define measurable conditions that must be satisfied before declaring completion.]

## 9. DELIVERABLES

- Initial assessment.
- Prioritized execution plan.
- Implementation changes.
- Test results and evidence.
- Security and quality findings.
- Documentation updates.
- Outstanding risks and recommendations.

## 10. FINAL REPORT

Provide a factual summary of completed work, changed files, tests executed, results, unresolved issues, and any limitations.

Do not declare the assignment complete until the defined acceptance criteria have been independently verified.

## **9. Important distinctions to remember**

Some terms are frequently confused:

| Common confusion                    | Actual distinction                                                                                                            |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| System prompt vs. Master prompt     | System prompt establishes operating instructions; master prompt defines a comprehensive assignment.                           |
| Role prompt vs. Persona prompt      | Role defines expertise; persona defines communication style and characteristics.                                              |
| Task prompt vs. Instruction prompt  | Task defines what to accomplish; instruction defines how to perform it.                                                       |
| CoT vs. Step-by-step                | CoT concerns reasoning approaches; step-by-step specifies an execution sequence.                                              |
| ReAct vs. Reflection                | ReAct combines reasoning and actions; reflection reviews previous work.                                                       |
| Agent vs. Skill                     | Agent is an execution entity; skill is a reusable set of specialized instructions and knowledge.                              |
| MCP vs. Prompt                      | MCP provides tools and integrations; prompts instruct the AI on how to use them.                                              |
| Master prompt vs. Mega prompt       | Master prompt is a comprehensive task specification; mega prompt is an informal term for an exceptionally extensive prompt.   |
| Prompt chain vs. Multi-stage prompt | Prompt chain passes outputs between prompts; multi-stage describes phased execution and may use a single or multiple prompts. |

**My advice:** For serious enterprise development, focus on System Instructions, Project Instructions, Role Prompting, Decomposition, ReAct, Orchestration, Grounding, Acceptance Criteria, and Independent Verification. These provide a much stronger foundation than simply making prompts longer.