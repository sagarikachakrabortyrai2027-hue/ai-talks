# AI Talks

Presentations I give on AI, by Sagarika Chakraborty, Technical Lead Software Engineer.

## How AI is changing software engineering

**Euron AI training · Pod discussion "AI and how AI is changing our world" · 20 December 2026**

**Topic in one line:** How AI is changing my own field, software engineering, from typing every line of code to directing and checking an AI coding agent.

**Slides (6 slides):**
- Slide deck in the repository: [slides.md](https://github.com/sagarikachakrabortyrai2027-hue/ai-talks/blob/main/slides.md) (Marp format; each `---` starts a new slide)
- Designed PDF version: https://github.com/sagarikachakrabortyrai2027-hue/ai-talks/blob/main/How-AI-is-changing-software-engineering.pdf

Both links open without signing in. The full text of every slide is below, so the talk can be read even where the PDF does not open.

---

### Slide 1 · Title
**How AI is changing software engineering**
Sagarika Chakraborty · Technical Lead Software Engineer · Euron AI training pod · 20 December 2026

### Slide 2 · What changed: how I work now
From typing every line to directing the work, through the three systems from class:

1. **Chat, my thinking partner.** When I'm learning something new, like embeddings or RAG, or a prompt isn't behaving, I talk it through.
2. **API, AI inside my apps.** My code calls the model, so an app can look up the right data first and then answer in plain language.
3. **Coding agent, my teammate.** It reads my project, writes the code and runs the tests. I set the goal and review every change.

### Slide 3 · One real example: my own work
I built three AI plugins with an AI coding agent:

- **Resume-optimiser:** reviews resumes, LinkedIn profiles and READMEs. Guardrail: it never invents a number.
- **FluentMind:** rewrites a draft in the writer's own voice. Guardrail: it never changes a fact.
- **Indian legal review:** checks author–publisher and film life-rights agreements under Indian law, gives a green, yellow or red report with a verifier, and says when you need an advocate.

AI got things wrong too: it sometimes added claims I never gave it. So every plugin has guardrails, and evals I re-run after every change. All three are on my GitHub.

### Slide 4 · One AI tool I use: Claude Code
A coding agent in my terminal. It reads my whole project, plans the change, edits the files and runs the tests, all from one instruction in plain English. I use it for new features, bug fixes across many files, writing tests, and packaging plugins and skills.

**What it got right:** it built my Indian legal review plugin. On the first full test review the agreement came out RED, which was correct, and the plugin's verifier passed.

**What it got wrong:** while writing the plugins, it sometimes added claims I had never given it. I caught this by reading every change, and I stopped it happening again by adding guardrails ("never invent a number", "never change a fact") and evals that I re-run after every change.

**How I check it:** read every change before I accept it, run the code, and never trust an answer I haven't tested.

### Slide 5 · Where the work is moving
Fewer routine coding jobs, more forward-deployed engineers: a **1,000%+ rise** in forward-deployed engineer job postings, January to August 2026, compared with the same months of 2025 (source: Lightcast job-postings data, reported by Fortune, September 2026).

Why: getting a model is easy now, but making it work inside a real business is hard. Pilots break after the demo, on messy data, old systems and workflows nobody wrote down. A forward-deployed engineer closes that gap: sits with the customer, connects AI to their data and tools, and owns the result in production.

### Slide 6 · My view, and the risks
**My view:** AI won't replace engineers who can think, check and explain. It will replace the habit of typing without thinking. Teams are hiring fewer people for routine coding; the work is moving to designing, guarding and checking AI.

**Skills that matter more now:** describing a problem clearly · reviewing and testing AI's code · understanding the system end to end.

**Risks to watch:**
- Code that looks right but isn't
- Pasting private or client data into AI tools
- Over-trust: skipping the review

---

## Preparation

- **Timed practice:** I practised the full talk once with a 3-minute timer. Time taken: 3 minutes.
- **Pod role:** I checked my role in Live sessions. My role for the 20 December pod meet: **Moderator**. I also presented this talk.
