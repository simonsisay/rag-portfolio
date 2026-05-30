# Implementation Checklist

## Before Editing

- Confirm package manager from lockfile.
- Inspect existing env examples before adding variables.
- Inspect existing API routes, components, aliases, styling, and tests.
- Decide whether to use existing agent/RAG code, Mastra/vector DB, or the portable file index.

## Portable Path Steps

1. Add markdown KB files from the interview and existing portfolio content.
2. Add chunking, indexer, retriever, prompt, API route, and chat UI.
3. Add dependencies only when missing.
4. Add package scripts:

```json
{
  "portfolio-agent:index": "tsx scripts/portfolio-agent-index.ts",
  "portfolio-agent:check": "tsx scripts/portfolio-agent-index.ts --dry-run"
}
```

5. Add env documentation to the repo's existing `.env.example` or equivalent:

```text
OPENAI_API_KEY=
PORTFOLIO_AGENT_OWNER_NAME=
PORTFOLIO_AGENT_MODEL=gpt-4.1-mini
PORTFOLIO_AGENT_EMBEDDING_MODEL=text-embedding-3-small
```

6. Run the index script after KB files exist.
7. Render the chat component somewhere useful, usually near contact/services or as a compact floating widget.
8. Add tests where the repo already has test infrastructure:
   - chunking creates non-empty chunks,
   - retrieval returns relevant chunks for obvious owner questions,
   - unsupported questions do not invent owner facts,
   - API returns a controlled error when the index/env is missing.

## Validation

Run the checks that fit the repo:

- package manager install if dependencies changed,
- `portfolio-agent:check` or equivalent dry run,
- index generation when API keys are available,
- unit tests for added retrieval/chunking,
- lint/typecheck/build,
- local chat smoke test.

If API keys are unavailable, do not fake a successful live test. Validate chunking, file generation, route imports, and UI rendering; then state the exact command the owner should run after setting env vars.

## Final Response Requirements

Include:

- files changed,
- how to run or rebuild the index,
- env vars required,
- validation results,
- the exact KB folder the owner should edit next,
- a clear note that the first KB is an initial draft and better answers require richer owner-provided details.

Use wording like:

```text
The agent is wired and grounded on the initial KB at <path>. The generated content is intentionally a first draft from your answers/site copy. Update the KB files with more specific projects, proof, pricing policy, links, and boundaries before treating it as final.
```

## Common Failure Modes

- No API key: add env docs and leave the index command ready.
- No backend on static site: add a serverless/API requirement instead of client-side secrets.
- Thin owner answers: scaffold and add `TODO(owner)` markers.
- Existing chatbot present: upgrade retrieval and prompts without replacing unrelated UI.
- Large content set: switch from JSON index to vector DB.
- Build breaks from template imports: adapt aliases and package versions to the target repo before final validation.
