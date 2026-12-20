---
marp: true
title: How AI is changing software engineering
author: Sagarika Chakraborty
paginate: true
---

<!-- Slide 1 of 6 -->
# How AI is changing software engineering

Sagarika Chakraborty · Technical Lead Software Engineer
Euron AI training pod · "AI and how AI is changing our world" · 20 December 2026

---

<!-- Slide 2 of 6: what changed -->
# What changed: how I work now

From typing every line to directing the work.

1. **Chat, my thinking partner:** when I'm learning something new, like embeddings or RAG, or a prompt isn't behaving, I talk it through.
2. **API, AI inside my apps:** my code calls the model, so an app can look up the right data first and then answer in plain language.
3. **Coding agent, my teammate:** it reads my project, writes the code and runs the tests. I set the goal and review every change.

---

<!-- Slide 3 of 6: one real example -->
# One real example: my own work

I built three AI plugins with an AI coding agent:

- **Resume-optimiser:** reviews resumes, LinkedIn profiles and READMEs. Guardrail: never invents a number.
- **FluentMind:** rewrites a draft in the writer's own voice. Guardrail: never changes a fact.
- **Indian legal review:** checks author–publisher and film life-rights agreements under Indian law; green, yellow or red report with a verifier, and says when you need an advocate.

All three are on my GitHub.

---

<!-- Slide 4 of 6: one AI tool I have used -->
# One AI tool: Claude Code

A coding agent in my terminal: it reads my whole project, plans the change, edits the files and runs the tests from one instruction in plain English.

- **What it got right:** it built my Indian legal review plugin. On the first full test review, the agreement correctly came out RED and the verifier passed.
- **What it got wrong:** it sometimes added claims I had never given it. I caught this by reading every change, then added guardrails ("never invent a number", "never change a fact") and evals I re-run after every change.
- **How I check it:** read every change, run the code, never trust an answer I haven't tested.

---

<!-- Slide 5 of 6: where the work is moving -->
# Where the work is moving

Fewer routine coding jobs, more forward-deployed engineers.

- **1,000%+ rise** in forward-deployed engineer job postings, Jan–Aug 2026 vs the same months of 2025 (Lightcast data, reported by Fortune, Sept 2026).
- Getting a model is easy now; making it work inside a real business is hard.
- A forward-deployed engineer sits with the customer, connects AI to their data and tools, and owns the result in production.

---

<!-- Slide 6 of 6: risk and my view -->
# My view, and the risks

**My view:** AI won't replace engineers who can think, check and explain. It will replace the habit of typing without thinking.

**Risks to watch:**
- Code that looks right but isn't
- Pasting private or client data into AI tools
- Over-trust: skipping the review

Thank you · Sagarika Chakraborty
