# RAG Portfolio Skill

Reusable Codex skill for adding a knowledge-base-backed RAG assistant to portfolio, freelancer, consultant, agency, resume, and service websites.

The skill lives in:

```text
portfolio-rag-agent/
```

## What It Does

- Interviews the site owner for approved public facts.
- Creates an initial markdown knowledge base.
- Adds retrieval, chat API, and frontend chat UI guidance.
- Supports common portfolio stacks, with a portable Next.js + AI SDK template.
- Validates the implementation and tells the owner which content files need richer detail.

## Install

Ask Codex to install the skill from this repository path:

```text
github.com/simonsisay/rag-portfolio/tree/main/portfolio-rag-agent
```

Or install manually:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R portfolio-rag-agent "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Then invoke it:

```text
Use $portfolio-rag-agent to add a RAG assistant to this portfolio website.
```

## Notes

This skill creates a strong first working version, but the generated assistant is only as good as the approved owner content. After the first pass works, update the generated knowledge-base files with more precise projects, proof, pricing policy, links, contact workflow, and boundaries.
