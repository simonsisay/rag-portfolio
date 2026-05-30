# Content Interview

## Use This Interview

Ask the interview before implementation when the repository does not already contain enough public owner content to build a grounded assistant. Ask it in one message and wait for the answer unless the user explicitly asks for only a scaffold.

If existing content is available, first draft facts from the repo, then ask only for the gaps and confirmations. Do not ask for private details the assistant should not know.

## Interview Prompt

Use or adapt this prompt:

```text
Before I build the portfolio agent, I need approved source material so it does not invent facts about you. Brief bullets are enough.

1. Overview: Who are you, what do you do, who do you help, and what outcome do you want visitors to associate with you?
2. Positioning: What should the assistant say makes your approach different from similar people or agencies?
3. Services/offers: What do you offer today? Include package types, engagement modes, price ranges, timelines, or say what should stay private.
4. Ideal visitor: Who is this site for, and what questions do you most want the assistant to answer?
5. Projects: List 3-6 projects or case studies. For each: problem, your role, stack, result, public link, and anything it must not claim.
6. Experience: Summarize years of experience, roles, industries, notable teams/clients, credentials, and any claims that need careful wording.
7. Technical stack: What tools, languages, frameworks, platforms, AI tools, databases, and deployment systems are you comfortable being associated with?
8. Process: How do you usually take a project from first conversation to shipped result?
9. Proof: Testimonials, metrics, launches, users, revenue, reliability wins, or other evidence the assistant may mention.
10. Contact workflow: Should the assistant send people to email, a form, Calendly, social DMs, or a custom intake flow? What details should it collect first?
11. Boundaries: Topics the assistant should refuse, claims it must not make, personal details to exclude, competitors/employers to avoid, or legal/compliance constraints.
12. Voice: How should it sound? Give 3-5 adjectives and any phrases it should avoid.
13. Links: Approved links for portfolio, GitHub, LinkedIn, projects, resume, blog, contact, and anything else visitors may ask for.
14. FAQs: What are 5-10 questions visitors already ask you?

After your answers, I will create an initial knowledge base and agent. You will still need to enrich the generated content files with more detail after the first version works.
```

## Initial KB Structure

Create these files unless the target repo has a stronger local convention:

- `overview.md`: identity, positioning, audience, current focus, short bio.
- `services.md`: offers, engagement modes, pricing policy, availability policy.
- `projects.md`: case studies with problem, role, stack, result, links, and caveats.
- `experience.md`: roles, timeline, skills, industries, credentials, careful claims.
- `workflow.md`: discovery, scoping, delivery process, communication, handoff.
- `proof.md`: testimonials, metrics, shipped outcomes, public credibility.
- `faq.md`: common visitor questions and approved answers.
- `links.md`: approved URLs and when to use them.
- `contact.md`: lead qualification, intake questions, booking/email behavior.
- `boundaries.md`: topics to refuse, private facts, unsupported claims, compliance notes.

## Drafting Rules

- Treat the KB as the source of truth for owner-specific claims.
- Use concise sections and concrete facts. Prefer bullets over long marketing copy.
- Preserve uncertainty explicitly with `TODO(owner): ...`.
- Add a `Last updated:` line when the repo already uses content metadata.
- Keep private notes out of the public KB unless the assistant needs them and they are safe to deploy server-side.
- Do not fabricate testimonials, metrics, named clients, employment history, pricing, credentials, or availability.
- Convert vague answers into structured placeholders, not made-up detail.

## Minimum Ready Content

For a useful first version, the KB should have at least:

- one clear overview paragraph,
- three approved services or capability areas,
- two projects or representative work examples,
- contact path and lead qualification rules,
- explicit boundaries for unsupported/private claims,
- approved links.

If the owner provides less, build the scaffold but state that the live assistant should stay hidden or clearly labeled experimental until the KB is enriched.
