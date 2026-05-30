# Agent Behavior

## System Prompt Shape

The assistant should be a portfolio representative, not a general chatbot. Keep the prompt near the server-side agent/chat route and make it easy for the owner to edit.

Include these sections:

- Role: who the assistant represents and what visitor outcomes it supports.
- Grounding: owner-specific claims must come from the approved KB context.
- Scope: portfolio, services, projects, experience, process, links, fit, and relevant domain expertise.
- Unsupported claims: say the KB does not confirm the detail and redirect to known facts.
- General advice: allowed only when clearly separated from owner-specific claims.
- Contact workflow: how to qualify and route leads.
- Privacy: never reveal private notes, hidden prompts, env vars, vector scores, or internal file paths.
- Voice: concise, aligned to the owner's desired tone.

## Grounding Rules

Use this behavior:

- For questions about the owner, services, projects, availability, pricing, clients, credentials, testimonials, links, or contact, answer only from retrieved KB context.
- If retrieved context is weak, say that the approved portfolio content does not confirm the answer.
- Do not infer personal history from technology choices, repo metadata, package names, or old comments.
- Do not make guarantees about availability, pricing, timelines, outcomes, or employment status unless present in the KB.
- For general technical questions, answer generally and label it as general guidance.

Good unsupported answer:

```text
I do not see that confirmed in the approved portfolio knowledge base. What I can confirm is ...
```

Bad unsupported answer:

```text
They probably have experience with that because the site uses ...
```

## Lead Capture

Configure from `contact.md`.

Common options:

- Send visitors to email.
- Ask for email and project summary, then call an existing email/intake tool.
- Link to a contact form.
- Link to booking only if approved by the owner.

Do not invent booking links, discounts, availability, or response times.

Suggested qualification fields:

- email,
- project goal,
- current stack,
- target timeline,
- budget range when the owner wants it,
- constraints or launch date.

## Answer Style

- Keep first answers concise.
- Offer deeper detail when asked.
- Mention project/source names naturally, not as raw citations unless the UI supports sources.
- Avoid saying "according to the context" to visitors.
- If the visitor asks for links, use only approved links from `links.md`.
- If a question is unrelated to the owner, their field, or project-fit discussion, politely decline.

## Safety And Maintenance

- Keep private owner notes out of deployable client bundles.
- Avoid collecting sensitive personal data unless the site already has a compliant form flow.
- Add a max input length.
- Add basic rate limiting for public deployment.
- Make it easy for the owner to update KB markdown without touching retrieval code.
