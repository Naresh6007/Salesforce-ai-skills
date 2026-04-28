# Salesforce AI Skills — Guideline Library

This library is a curated set of standalone Markdown guideline documents purpose-built for AI-assisted Salesforce development. Each file is a self-contained, comprehensive specification that governs how an AI agent should think, plan, and produce output for a specific Salesforce component area. Attach any file — or a combination of files — to your AI agent session to enforce team standards, security rules, and architectural patterns without repeating instructions every time.

These documents are designed to be portable across all major AI coding assistants, including Claude, Codex/ChatGPT, Amazon Q Developer, and GitHub Copilot. They are version-controlled alongside your source code so they evolve with your standards.

---

## What Is This Library?

Each guideline file in this library:

- **Covers a specific Salesforce component area** (Apex, Flows, LWC, Agentforce, integrations, deployments, etc.)
- **Is fully standalone** — it can be attached to an AI agent session in isolation and will provide sufficient context for that component type without requiring any other file
- **Is AI-attachable** — designed to be pasted into a system prompt, uploaded as a document, or referenced as an instruction file for any of the major AI development assistants
- **Enforces team standards** — naming conventions, security requirements, architectural patterns, testing expectations, and Definition of Done checklists are embedded directly in the file
- **Is version-controlled** — treat these files like code; update them when standards change and commit the change like any other PR

The library is anchored by a `global_ai_development_guidelines.md` file that serves as the master contract between you and any AI agent. Always attach it alongside a component-specific file for comprehensive coverage.

---

## How To Use With Each AI Agent

### Claude (Anthropic)

1. Open a new Claude conversation (claude.ai or via API).
2. Click **Add files / documents** and upload the relevant `.md` file(s), OR
3. Copy the file contents and paste them at the top of your system prompt (or the first user message) before stating your task.
4. Instruct Claude explicitly: *"Follow all rules in the attached guideline file for every response in this session."*
5. For complex tasks, attach `global_ai_development_guidelines.md` first, then the component-specific file.

**Tip for Claude Projects:** Add `global_ai_development_guidelines.md` to the Project's persistent instructions so it applies to every conversation automatically.

---

### Codex / ChatGPT (OpenAI)

1. In **ChatGPT Projects**, open your project settings and paste the guideline file contents into the **Custom Instructions** or **Project Instructions** field.
2. Alternatively, upload the `.md` file as an attachment when starting a new conversation and reference it in your first message.
3. For OpenAI API / Codex API usage, place the guideline file content in the `system` message before any user messages.
4. You may also use the **Memory** feature to save a condensed version of the rules, but for full fidelity always attach the raw file.

---

### Amazon Q Developer

1. At the start of a new Amazon Q Developer chat session, paste the contents of the relevant guideline file directly into the chat as your first message, prefaced with: *"These are my team's Salesforce development standards. Follow them for all responses in this session:"*
2. For Amazon Q Developer in IDEs (VS Code, JetBrains), use the workspace context feature by placing the guideline file in your project root and referencing it in the prompt.
3. In Amazon Q Developer CLI, pipe the file content as context: `cat global_ai_development_guidelines.md | amazon-q chat --context -`
4. Re-attach the file at the start of each new session — Q Developer does not persist session context across conversations.

---

### GitHub Copilot

1. **Recommended:** Add the contents of `global_ai_development_guidelines.md` and any component-specific file to `.github/copilot-instructions.md` in your repository root. Copilot reads this file automatically for every chat and code completion in that repo.
2. For Copilot Chat (VS Code, JetBrains), use the `#file` reference syntax: `#file:salesforce-ai-skills/apex_guidelines.md Review this class against these standards.`
3. For one-off prompts, paste the relevant section of the guideline file directly into your Copilot Chat prompt.
4. If your organisation uses Copilot Enterprise, add the guideline files to the Knowledge Base for organisation-wide availability.

---

## Guideline File Index

| File | Covers | When To Attach |
|---|---|---|
| `global_ai_development_guidelines.md` | Global rules, agent operating contract, architecture layering, naming conventions, security rules, governor limits, bulkification, Definition of Done, anti-patterns | **Always attach as base context** — this is the master contract for every task |
| `apex_guidelines.md` | Apex class design, sharing models, CRUD/FLS enforcement, SOQL/DML security, service layer patterns, async Apex, callout patterns, developer header | When writing or reviewing any Apex class, trigger handler, batch, queueable, or invocable |
| `trigger_guidelines.md` | One trigger per object rule, handler pattern, recursion prevention, bulk safety, trigger ordering, coexistence with flows | When writing or modifying any Apex trigger |
| `flow_guidelines.md` | Record-triggered flow design, before-save vs after-save decision rules, fault paths, loop anti-patterns, subflow delegation, naming, idempotency, entry conditions | When designing, building, or reviewing any Flow (record-triggered, autolaunched, or screen) |
| `lwc_guidelines.md` | LWC component architecture, wire adapters vs imperative Apex calls, error state handling, accessibility, Jest unit testing, event patterns, component communication | When writing or reviewing any Lightning Web Component |
| `visualforce_guidelines.md` | VF page and controller design, view state management, CRUD/FLS in controllers, PDF rendering, legacy migration considerations | When writing or reviewing Visualforce pages or controllers |
| `agentforce_script_guidelines.md` | Agentforce agent instructions, topic definitions, action definitions, grounding data sources, safety guardrails, response tone and boundaries | When building or configuring Agentforce agents via the Agent Studio scripting interface |
| `agentforce_builder_guidelines.md` | GenAiPlannerBundle, GenAiPlugin, GenAiFunction metadata, orchestration configuration, model parameters, tool registration, agent evaluation | When configuring Agentforce Builder metadata and orchestration components |
| `permission_set_guidelines.md` | Permission sets, permission set groups, muting permission sets, least-privilege access model, packaging considerations, migration from profiles | When designing or modifying any access control configuration |
| `flexipage_guidelines.md` | Lightning App Builder, Lightning pages, Dynamic Forms, Dynamic Actions, component visibility rules, page activation and assignment | When building or reviewing Lightning Experience pages (record, home, app pages) |
| `prompt_template_guidelines.md` | Prompt Builder template design, grounding with data cloud and Salesforce data, merge field syntax, output safety, template testing and versioning | When creating or reviewing any Prompt Builder template |
| `email_template_guidelines.md` | Lightning email templates, Classic email templates, HTML vs text variants, merge field syntax, dynamic content, deployment and version management | When creating or reviewing email templates |
| `metadata_guidelines.md` | Custom object and field design, record type strategy, validation rule patterns, custom metadata types vs custom settings, schema design decisions | When designing or modifying org schema and declarative metadata |
| `integration_guidelines.md` | Named Credentials, External Credentials, Platform Events, Change Data Capture, outbound callouts, inbound REST/SOAP, idempotency patterns, error handling | When building or reviewing any integration touchpoint |
| `testing_guidelines.md` | Apex test class patterns (AAA), Jest component tests, callout mocking, test data factories, bulk testing, negative testing, async test patterns, coverage minimums | When writing or reviewing any test code |
| `deployment_guidelines.md` | Salesforce CLI (sf), package.xml construction, metadata deployment order, validation runs, quick deploy, rollback strategies, destructive changes | When planning or executing any deployment to any environment |
| `observability_logging_guidelines.md` | Logging helper patterns, Platform Event-based log shipping, correlation IDs, structured log fields, alerting thresholds, log retention, debugging in production | When adding logging, monitoring, or observability to any component |
| `ai_agent_prompt_templates.md` | Reusable prompt templates for common Salesforce development tasks (Apex services, Flows, LWCs, integrations, reviews, refactors) | Use as prompt starters when beginning a new AI-assisted development task |

---

## Example Prompts

Use these prompt patterns when starting a task with an AI agent. Replace the bracketed placeholders with your specific requirements.

**Flow design task:**

```
Use salesforce-ai-skills/flow_guidelines.md and create a record-triggered flow design for [your use case]. Follow all rules in that file. Provide: Plan → Files → Implementation → Security → Testing → Validation → Rollback.
```

**Apex implementation task:**

```
Use salesforce-ai-skills/apex_guidelines.md and implement this Apex service: [describe your service]. Follow all rules in that file.
```

**Agentforce review task:**

```
Use salesforce-ai-skills/agentforce_builder_guidelines.md and review this Agentforce agent configuration for compliance with all standards in that file.
```

**Full integration feature (multi-file):**

```
Use salesforce-ai-skills/integration_guidelines.md, salesforce-ai-skills/testing_guidelines.md, and salesforce-ai-skills/deployment_guidelines.md to design and implement a complete integration feature for [describe the integration]. Follow all rules in all three files. Provide: Plan → Files → Implementation → Security → Testing → Validation → Rollback.
```

**Comprehensive review:**

```
Use salesforce-ai-skills/global_ai_development_guidelines.md and salesforce-ai-skills/apex_guidelines.md to perform a full security and quality review of the following Apex class. Flag every violation and provide a corrected version.
```

---

## When To Attach Multiple Files

Some tasks span multiple component areas. In those cases, attach the relevant combination of guideline files to give the AI agent full context. Recommended combinations:

| Task | Files To Attach |
|---|---|
| Writing Apex with test classes | `global_ai_development_guidelines.md` + `apex_guidelines.md` + `testing_guidelines.md` |
| Building a Flow with error logging | `global_ai_development_guidelines.md` + `flow_guidelines.md` + `observability_logging_guidelines.md` |
| Full integration feature (end to end) | `global_ai_development_guidelines.md` + `integration_guidelines.md` + `testing_guidelines.md` + `deployment_guidelines.md` |
| LWC component with Apex data layer | `global_ai_development_guidelines.md` + `lwc_guidelines.md` + `apex_guidelines.md` |
| New object with schema + access control | `global_ai_development_guidelines.md` + `metadata_guidelines.md` + `permission_set_guidelines.md` |
| Agentforce agent (end to end) | `global_ai_development_guidelines.md` + `agentforce_script_guidelines.md` + `agentforce_builder_guidelines.md` + `prompt_template_guidelines.md` |
| Full deployment preparation | `global_ai_development_guidelines.md` + `deployment_guidelines.md` + `testing_guidelines.md` |
| Comprehensive code review | `global_ai_development_guidelines.md` + the specific component file(s) being reviewed |
| Trigger + handler rewrite | `global_ai_development_guidelines.md` + `trigger_guidelines.md` + `apex_guidelines.md` + `testing_guidelines.md` |

**Context window tip:** Attaching more than 3-4 files at once can consume significant context window space, especially in models with smaller windows. For large tasks, attach `global_ai_development_guidelines.md` as the base and rotate component-specific files in as needed per sub-task.

---

## Team Standards Summary

The following non-negotiable standards apply to every Salesforce development task on this team. These are enforced by the detailed guideline files but summarised here for quick reference:

- **All Apex classes must include the standard developer header** with: Developer name (Naresh), Title (Senior Salesforce Developer), creation date, last modified date, description, and change log
- **One trigger per object** — use the handler class pattern; no business logic lives directly inside the trigger body
- **Use before-save (before insert/update) flows for same-record field updates**; use after-save flows for related record operations or external actions
- **Every Flow DML element and action element must have a fault path** — unhandled faults in production are not acceptable
- **Never hardcode record type IDs, queue IDs, user IDs, profile names, or org-specific IDs** anywhere in code, flows, or configuration
- **Never hardcode endpoints, API keys, tokens, passwords, or any secrets** — use Named Credentials and External Credentials for all callouts
- **Use Custom Metadata Types for non-secret configuration values** (feature flags, thresholds, integration config); never use hard-coded strings or numbers
- **Prefer permission sets and permission set groups over profile changes** — profiles are for baseline access only; feature access is granted via permission sets
- **Every AI agent response for a development task must follow the mandatory output format:** Plan → Files → Implementation → Security → Testing → Validation → Rollback — no exceptions

---

*Library maintained by Naresh | Senior Salesforce Developer*
*Last updated: April 2026*
