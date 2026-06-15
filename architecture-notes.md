# Architecture Notes

## Agentic AI, Context Engineering, and Multimodal Systems in a Real Product

This note describes a practical architecture for an AI-powered system that accepts multimodal user input, retrieves context, plans work, calls tools, requests approval for sensitive actions, evaluates behavior, and runs with production-grade monitoring and security.

The reference system could be a technical support copilot, engineering operations assistant, research workflow system, enterprise knowledge worker, or internal automation platform. The exact domain can change. The architectural responsibilities remain similar.

## System Overview

At a high level, the system has nine layers:

1. User input layer
2. Multimodal ingestion
3. Context retrieval
4. Agent planner
5. Tool execution layer
6. Human-in-the-loop approval
7. Evaluation layer
8. Monitoring and observability
9. Security and permissions

The key design principle is separation of responsibility. The model should reason, interpret, draft, compare, and plan. It should not be the source of truth for permissions, tool behavior, audit logging, or policy enforcement.

## User Input Layer

The user input layer captures intent and workflow state.

Inputs may include:

- Natural language instructions
- Uploaded files
- Screenshots
- Audio or video recordings
- Links to tickets, issues, documents, dashboards, or repositories
- Structured form fields
- Selected entities from the product UI
- Prior conversation state

This layer should avoid treating every user request as plain text. A mature system preserves structure where possible. If the user selects a customer account, a deployment, and a log range, those should remain typed references, not ambiguous strings inside a prompt.

Important responsibilities:

- Capture user intent and explicit constraints
- Preserve typed entity references
- Attach user identity and organization context
- Record the active workspace or workflow
- Normalize files and inputs into ingestion jobs
- Create an initial request trace ID for observability

Design note: the UI should make uncertainty visible. If the system is about to inspect production logs, send an email, update a ticket, or modify a record, the user should understand that boundary before execution.

## Multimodal Ingestion

Multimodal ingestion converts raw artifacts into useful representations.

Inputs can include documents, images, screenshots, audio, video, code files, logs, diagrams, and tabular data. Each format needs a pipeline that extracts the information required by downstream reasoning and retrieval.

Typical ingestion outputs:

- OCR text from images and scanned PDFs
- Document structure, headings, sections, tables, and page references
- Image descriptions or region-level annotations
- Audio transcripts with timestamps and speaker labels
- Video scene summaries and key frames
- Code symbols, dependencies, and file relationships
- Log events with timestamps, severity, service, and trace IDs
- Embeddings for semantic retrieval
- Metadata for filtering and access control

The ingestion layer should preserve provenance. If the agent later claims that a deployment failed because of a configuration mismatch, the system should be able to point back to the relevant log line, document section, screenshot region, or API response.

Design considerations:

- Use asynchronous ingestion for large files
- Store raw artifacts separately from extracted representations
- Track extraction confidence and parser errors
- Apply permissions before indexing
- Keep modality-specific metadata available for retrieval and citations
- Avoid flattening rich artifacts too early

## Context Retrieval

The context retrieval layer decides what the model sees.

This is one of the most important parts of the system. A powerful model with weak context behaves like a confident generalist. A well-contextualized model can behave like a domain-aware assistant.

Context sources may include:

- Vector search over documents, tickets, transcripts, and knowledge bases
- Keyword or hybrid search for exact identifiers and domain terms
- Structured database queries
- Application state
- User preferences and durable memory
- Recently observed tool outputs
- Workflow history
- Policy and compliance rules
- Retrieved multimodal artifacts or extracted summaries

Retrieval should be permission-aware by default. The system should not retrieve first and filter later inside the prompt. Authorization belongs outside the model.

Recommended retrieval flow:

1. Parse the task and identify likely context needs.
2. Generate structured retrieval queries.
3. Apply tenant, user, role, and data-scope filters.
4. Retrieve candidates using hybrid search.
5. Rerank candidates based on relevance, freshness, authority, and source quality.
6. Compress or summarize when needed.
7. Attach citations, metadata, and confidence signals.
8. Provide the agent with a context bundle, not an unstructured pile of chunks.

Context engineering is not prompt stuffing. The goal is to deliver the minimum sufficient context with provenance and priority.

## Agent Planner

The agent planner turns a user goal and a context bundle into an execution plan.

The planner may be implemented as a single model call, a graph-based workflow, a state machine with model-driven steps, or a hybrid system. For production use, constrained planners are often easier to debug and safer to operate than fully open-ended loops.

Planner responsibilities:

- Interpret user intent
- Identify missing information
- Decide whether retrieval is sufficient
- Select tools from an allowed capability set
- Create a step-by-step plan
- Estimate risk level
- Determine which steps require approval
- Stop when the task is complete or blocked

The planner should operate against explicit tool contracts. Each tool should have a schema, description, input constraints, output format, error model, and permission requirements.

Useful planner guardrails:

- Maximum step count
- Maximum execution time
- Tool allowlist per user and workflow
- Required approval for external side effects
- Confidence thresholds for sensitive actions
- Loop detection
- Structured plan and rationale logging

The planner should be allowed to say, "I do not have enough information." In production AI systems, a well-timed refusal or clarification is often better than a polished wrong answer.

## Tool Execution Layer

The tool execution layer turns agent decisions into bounded system actions.

Tools may include:

- Internal APIs
- Database query services
- Search services
- Ticketing systems
- Email or messaging platforms
- Code execution sandboxes
- CI/CD systems
- Document generation services
- CRM or ERP integrations
- File storage systems

Tool execution should be deterministic from the system's perspective. The model proposes a tool call; the backend validates it, checks permissions, executes it, logs it, and returns a structured result.

Tooling requirements:

- Strong input validation
- Idempotency keys for write operations
- Timeouts and retries
- Rate limits
- Clear error types
- Sandboxing for code or shell execution
- Secrets isolation
- Output normalization
- Audit logs
- Rollback or compensation paths where possible

Never rely on the model to enforce tool safety. The model can decide that a tool might be useful. The platform decides whether that tool is allowed.

## Human-in-the-Loop Approval

Human approval is required when the system crosses a meaningful risk boundary.

Examples:

- Sending external communications
- Modifying customer records
- Changing permissions
- Deploying code
- Updating financial data
- Deleting or moving data
- Triggering irreversible workflows
- Acting under low confidence

Approval should be part of the product design, not an afterthought. A good approval UI shows what the agent intends to do, why it wants to do it, what evidence supports the action, and what will happen if the user approves.

Approval packet contents:

- Proposed action
- Target system or entity
- Generated payload or diff
- Relevant context and citations
- Risk level
- Confidence signals
- Expected side effects
- Rollback or recovery option

Human-in-the-loop design should preserve momentum without hiding risk. The best systems make approval feel like reviewing a well-prepared change request, not supervising a black box.

## Evaluation Layer

Evaluation is the engineering discipline that prevents AI systems from becoming anecdote-driven.

A production system should evaluate behavior before deployment and during operation.

Evaluation targets:

- Retrieval relevance
- Context precision and recall
- Groundedness of answers
- Tool-call correctness
- Workflow completion
- Latency
- Cost
- Safety policy adherence
- Refusal quality
- Human approval accuracy
- Regression against known edge cases

Evaluation methods:

- Golden task sets
- Synthetic adversarial tasks
- Human review queues
- LLM-as-judge with calibration
- Tool-call replay tests
- Retrieval benchmarks
- End-to-end workflow simulations
- Online feedback and outcome tracking

For agentic systems, evaluate the trace, not just the final answer. A final response can look correct while the system used the wrong source, skipped an approval, or called an unnecessary tool.

## Monitoring and Observability

Observability makes AI behavior debuggable.

Logs should capture more than the final model response. Engineers need visibility into the full chain of events.

Recommended trace data:

- User request and typed entities
- Ingestion job status
- Retrieval queries and retrieved sources
- Context bundle construction
- Model inputs and outputs, with sensitive data handling
- Planner decisions
- Tool calls and results
- Approval requests and user decisions
- Evaluation scores
- Errors, retries, timeouts, and fallbacks
- Token usage, latency, and cost

Useful dashboards:

- Request volume by workflow
- Latency by layer
- Tool failure rates
- Retrieval miss rates
- Approval acceptance and rejection rates
- Escalation frequency
- Hallucination or grounding issue reports
- Cost per completed workflow
- Model and prompt version performance

AI observability should support root-cause analysis. When a user reports a bad outcome, the team should be able to answer whether the issue came from retrieval, context assembly, model reasoning, tool execution, permissions, evaluation coverage, or product UX.

## Security and Permissions

Security must be enforced outside the model.

Agentic AI expands the attack surface because the system can observe data and take actions. Prompt injection, data leakage, overbroad tool access, malicious documents, and confused-deputy behavior become practical risks.

Security requirements:

- Authenticate every user
- Authorize every data access and tool call
- Apply tenant isolation
- Use scoped credentials
- Separate instructions from retrieved content
- Treat external content as untrusted
- Sanitize tool inputs and outputs
- Prevent secrets from entering prompts
- Maintain audit logs for sensitive actions
- Require approval for high-impact operations
- Rate-limit expensive or risky workflows
- Red-team prompt injection and data exfiltration paths

Permission checks should happen at multiple points:

- Before retrieval
- Before context assembly
- Before tool execution
- Before displaying generated output
- Before storing memory
- Before taking external action

The model can explain a policy, but infrastructure must enforce it.

## Production Design Principles

Several principles make the architecture more reliable:

- Prefer typed references over ambiguous text when connecting to product state.
- Keep tool contracts narrow, explicit, and observable.
- Use retrieval provenance and citations for high-impact claims.
- Design memory as a governed data system, not a hidden prompt cache.
- Evaluate workflows with traces, not only final answers.
- Make approval packets reviewable and specific.
- Keep security and permissions deterministic.
- Version prompts, tools, retrieval configs, and evaluation sets.
- Build fallbacks for missing context, tool failure, and low confidence.
- Optimize for useful completion, not maximum autonomy.

## Example Workflow

A user asks: "Review this incident, summarize customer impact, and draft the update for approval."

The system might execute the following flow:

1. Capture the incident ID, user identity, workspace, and requested output.
2. Retrieve incident logs, deployment history, customer tickets, status page updates, and internal notes.
3. Ingest attached screenshots or call transcripts if provided.
4. Build a context bundle with source references and freshness metadata.
5. Ask the planner to identify the incident timeline, affected customers, unresolved uncertainty, and required tools.
6. Query internal services for current mitigation status.
7. Draft a customer-facing update with citations to internal evidence.
8. Run evaluation checks for factual grounding, tone, missing impact details, and policy compliance.
9. Present the draft to a human reviewer with supporting evidence.
10. Send the update only after approval.
11. Log the full trace for auditability and future evaluation.

This is agentic AI as production software: not an unconstrained model loop, but a composed system that reasons, retrieves, acts, checks, and asks for permission.

## Final Note

The future of AI products will be shaped by how well engineering teams design the system around the model.

Agentic behavior needs workflow control. Context needs architecture. Multimodal input needs ingestion and representation. Tool use needs permissions and observability. Production deployment needs evaluation and operational discipline.

The model is powerful, but the product is the loop.

