# Architecture Recipes

## Decision Order

1. Reuse an existing agent/chat/RAG implementation if the repo already has one.
2. Use Mastra plus pgvector when the repo already uses Mastra, `@mastra/rag`, `@mastra/pg`, or a vector database.
3. Use the portable file-based vector index for most small portfolio sites.
4. For static sites, add a serverless/backend API or document the missing backend requirement.

## Portable File-Based RAG

Use this path for most Next.js, React, and small portfolio sites. It avoids a vector database while still giving real semantic retrieval.

Flow:

```text
markdown KB files
  -> index script chunks markdown
  -> embedding API generates vectors
  -> generated JSON index is committed or produced during deploy
  -> API route embeds visitor query
  -> cosine similarity selects top chunks
  -> model answers with retrieved context
```

Recommended files:

- `src/portfolio-agent/knowledge-base/*.md`
- `src/portfolio-agent/generated/index.json`
- `src/lib/portfolio-agent/chunking.ts`
- `src/lib/portfolio-agent/retriever.ts`
- `src/lib/portfolio-agent/prompt.ts`
- `src/app/api/portfolio-agent/route.ts` for Next App Router
- `src/components/PortfolioAgentChat.tsx`
- `scripts/portfolio-agent-index.ts`

Recommended dependencies when absent:

- `ai`
- `@ai-sdk/openai`
- `@ai-sdk/react` only if using AI SDK chat hooks
- `tsx` as a dev dependency if TypeScript scripts are used

Recommended env vars:

- `OPENAI_API_KEY`
- `PORTFOLIO_AGENT_MODEL`, optional, default to a small capable model already supported by the installed provider
- `PORTFOLIO_AGENT_EMBEDDING_MODEL`, optional, default to `text-embedding-3-small`

Keep the generated index reasonably small. For portfolio sites, 20-300 chunks are usually fine for JSON cosine search. Move to pgvector or another vector store when content grows, when multiple owners/tenants exist, or when updates must happen at runtime.

## Mastra Or Vector DB Path

Use this when the target repo already has Mastra or pgvector. Follow the repo's existing conventions rather than copying the portable templates blindly.

Typical pieces:

- agent definition with a `queryKnowledge` tool,
- markdown/content loader,
- chunker,
- indexer that writes embeddings to the vector store,
- retriever tool with topK, minScore, category/source metadata,
- chat route that streams the agent response,
- tests for chunking, retrieval filters, and tool behavior.

Preserve these production properties:

- generate all embeddings before deleting/replacing the old index,
- include metadata: `id`, `source`, `title`, `section`, `category`, `text`,
- filter low relevance results,
- avoid exposing raw scores to visitors,
- keep owner-specific answers grounded in retrieved context.

## Next.js App Router

Prefer a Node runtime route for server-side retrieval and model calls:

- `src/app/api/portfolio-agent/route.ts`
- `export const runtime = "nodejs";`
- optional `export const maxDuration = 30;`

Use the site's existing component style. If no chat components exist, add one compact client component and render it in the relevant landing page section.

## Vite, Astro, Remix, SvelteKit, Static Sites

Do not put API keys in browser code.

- Vite SPA: add a backend route, serverless function, or separate API service.
- Astro: use an endpoint such as `src/pages/api/portfolio-agent.ts` or the project's adapter-specific server route.
- Remix/SvelteKit: use the native action/route endpoint.
- Static HTML only: add a serverless function through Vercel, Netlify, Cloudflare Workers, or another backend. If the user refuses a backend, only add a non-AI contact/search UI.

## Provider Selection

Inspect installed dependencies and env files first.

- If `@ai-sdk/openai` and `OPENAI_API_KEY` are present, use them.
- If the repo uses Vercel AI Gateway, OpenAI-compatible providers, Azure, or another provider, follow that pattern.
- Keep provider selection isolated in one module so owners can swap models later.
- Use the same embedding model for indexing and retrieval.

## Rate Limiting

Public portfolio agents can become cost sinks. Add one of:

- existing site auth/rate-limit helper,
- per-device local fingerprint plus server count,
- IP-based limit in middleware or route,
- hosted rate-limit service,
- simple daily cap if the stack already has a database.

If no persistence exists, at least add conservative max input length, basic abuse refusal, and comments/TODOs for production rate limiting.
