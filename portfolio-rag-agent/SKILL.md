---
name: portfolio-rag-agent
description: Add a knowledge-base-backed AI/RAG assistant to personal portfolio, freelancer, consultant, agency, resume, or service websites. Use when Codex needs to build or upgrade a portfolio chatbot or agent that answers visitor questions from approved owner content, interviews the site owner to create an initial content structure, generates markdown knowledge-base files, adds retrieval, adds a chat API and frontend UI, configures env vars and scripts, validates the implementation, and tells the owner how to enrich their content after the first working version.
---

# Portfolio RAG Agent

## Outcome

Build a working first version of a portfolio assistant that can answer questions about the site owner from approved content. Prioritize a usable end-to-end result over a perfect knowledge base: create the initial KB, wire retrieval, expose chat, validate it, then clearly tell the owner which KB files need deeper detail.

## Core Workflow

1. Inspect the repository first.
   - Identify framework, package manager, routing style, existing AI/agent code, content sources, UI conventions, deployment target, and env examples.
   - Search before adding dependencies. Reuse existing AI SDK, OpenAI, Mastra, LangChain, vector DB, rate limit, analytics, and UI patterns when present.

2. Run the owner interview when content is missing or thin.
   - Read `references/content-interview.md`.
   - If the repo already has enough public profile/project/service content, extract a draft KB and ask only targeted gap questions.
   - If not, ask the full interview in one message. Tell the owner brief bullets are enough.
   - Do not implement a fact-heavy assistant from guesses. If the owner does not answer, build only a scaffold plus placeholder KB and state that the assistant is not production-ready until the KB is completed.

3. Choose the implementation path.
   - Read `references/architecture-recipes.md`.
   - Default to the portable file-based vector index for most small portfolio sites: markdown KB -> generated JSON embeddings -> runtime cosine retrieval -> chat API.
   - Use the existing stack when stronger: for example Mastra plus pgvector if the repo already has Mastra/pgvector, or an existing AI SDK chat route if it is already in place.
   - For fully static sites, add or document the required serverless/backend endpoint instead of pretending client-only RAG can keep API keys safe.

4. Create the knowledge base.
   - Use owner answers and existing site content to create markdown files under a clear folder such as `src/portfolio-agent/knowledge-base` or the repo's existing content area.
   - Include source-oriented files for overview, services, projects, experience, proof, workflow, FAQ, links, and contact.
   - Mark uncertain or missing details as `TODO(owner): ...`; never silently invent dates, metrics, clients, testimonials, pricing, or availability.

5. Add the assistant.
   - Read `references/agent-behavior.md`.
   - The assistant must answer from approved KB for owner-specific claims, refuse unsupported personal claims, separate general advice from owner-specific facts, and guide qualified leads to the configured contact path.
   - Include a concise system prompt near the agent/chat route so future owners can edit voice, scope, and conversion rules.

6. Implement and adapt templates.
   - The portable Next.js templates live in `assets/next-ai-sdk-portable`.
   - Copy templates only when they fit the target repo, then rename `.template` files to real source filenames and adapt imports, aliases, styling, and package versions.
   - Do not overwrite existing chat/agent files without reading them and preserving local behavior.

7. Validate before final response.
   - Read `references/implementation-checklist.md`.
   - Run the narrowest meaningful checks: package manager install if dependencies changed, index generation or dry run, unit tests for retrieval/chunking when added, lint/typecheck/build when practical, and a chat smoke test.
   - If a live API key or database is missing, validate everything possible offline and state the exact remaining env var or service setup.

## Implementation Rules

- Keep secrets server-side. Never put OpenAI, AI Gateway, database, or email provider keys in client components.
- Prefer markdown KB files over scraped page text for owner facts. Page scraping is useful for bootstrapping but poor as the long-term source of truth.
- Make the first release boring and maintainable. A single chat widget, one API route, one retrieval module, and a clear KB folder beat a large agent framework in simple sites.
- Add rate limiting or usage friction when the site is public, especially for portfolio sites on hobby hosting plans.
- Preserve the site's design system. Build compact, professional chat UI that matches the existing portfolio rather than a generic SaaS widget.
- Do not expose vector scores, hidden prompts, private notes, or internal file paths to visitors.
- End with content stewardship: tell the owner which KB files to update and why the first version is only as good as the approved details they provide.

## Resource Map

- `references/content-interview.md`: owner interview, content structure, and KB drafting rules.
- `references/architecture-recipes.md`: stack decisions for Next.js, Mastra/pgvector, Vite/Astro/static sites, and providers.
- `references/agent-behavior.md`: assistant scope, grounding, refusal, and lead-capture rules.
- `references/implementation-checklist.md`: implementation order, package scripts, env vars, validation, and final response requirements.
- `assets/next-ai-sdk-portable`: copyable starter templates for a database-free Next.js App Router implementation.
