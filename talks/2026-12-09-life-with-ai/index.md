---
title: "Life with AI: the hands-on picture"
lang: en
---

# Life with AI: the hands-on picture

*Robert Feldt, Chalmers University of Technology. Opening talk at the Göteborg watch party for Nobel Week Dialogue, Svenska Mässan, 9 December 2026.*

**[Download the slides (PDF, 15 MB)](feldt_life_with_ai_slides_2026-12-09.pdf)**

This page has the details behind my slides: the prompts to copy, how the studies were done, and where every number comes from.

**Contents**

1. [Five prompts to copy](#five-prompts-to-copy)
2. [Hopes and fears](#hopes-and-fears)
3. [Energy](#energy)
4. [Discovery: AlphaFold](#discovery-alphafold)
5. [Chatbots, agents and recursive self-improvement](#chatbots-agents-and-recursive-self-improvement)
6. [Build for your own frustration](#build-for-your-own-frustration)
7. [Creativity with AI: better, but more alike](#creativity-with-ai-better-but-more-alike)
8. [Learning: doing it for you, or with you?](#learning-doing-it-for-you-or-with-you)
9. [Getting started this Christmas](#getting-started-this-christmas)
10. [Image credits](#image-credits)

---

## Five prompts to copy

Use these to make AI think *with* you rather than *for* you. Paste one in at the start of a chat.

**One hint at a time**

```
Don't give me the answer, even if I ask for it. Give me one hint, then wait for my attempt.
```

**Quiz me**

```
Ask me one question at a time about [topic]. Tell me what I got wrong and why.
```

Even better: paste your own notes on the topic and ask it to quiz you on them. Your notes are yours to share, which a textbook chapter usually isn't, and writing them is part of the learning.

**Find my gaps**

```
I'll explain [topic] to you. Find the gaps in my explanation, but let me fix them myself.
```

**Critique, don't rewrite**

```
Comment on my essay's argument. Don't rewrite a single sentence.
```

**Grill my plan**

```
Ask me hard questions about my project plan, one at a time, until we both know where it's weak.
```

**And one for building** (see [Build for your own frustration](#build-for-your-own-frustration)):

```
I'm annoyed by X. Ask me questions, then build the simplest app that fixes it.
```


### Going deeper: skills for coding agents

A *skill* is a longer set of instructions that a coding agent (Claude Code, Codex, OpenCode, Pi and others) can load and follow. Skills can run a whole working method, not just answer one question. Some worth trying:

- **[nyansera / nuance](../../skills/nyansera/)** (this repository): tests an argument against hidden assumptions, genuinely different perspectives and the strongest counter-argument. Also works as a plain prompt in any chat: [English](../../skills/nyansera/PROMPT_en.md), [Swedish](../../skills/nyansera/PROMPT.md).
- **[teach](https://github.com/mattpocock/skills/tree/main/skills/productivity/teach)** by Matt Pocock: teaches you a topic over many sessions. It starts from *why* you want to learn it, keeps a record of what you have learned, and builds lessons and cheat sheets in a folder on your computer.
- **[grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me)** by Matt Pocock: the AI interviews you about a plan, question by question, until every open decision is settled. A longer version of the "Grill my plan" prompt above.
- **[discernment-nudge](https://github.com/anthropics/skills/tree/main/skills/discernment-nudge)** by Anthropic: after an answer you might act on, the AI adds two or three short questions that help you check the facts, question the reasoning and notice what is missing. A habit worth having whether or not an AI is involved.
- **[skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator)** by Anthropic: helps you write your own skills, test them and improve them. A good place to start once you want to teach an AI to work your way.


[Matt Pocock's skills](https://github.com/mattpocock/skills), [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (its main skill is *poteto-mode*) and [Anthropic's skills](https://github.com/anthropics/skills) are all free and open source. They are written mainly for programmers, but much of them works just as well for other knowledge work: planning a project, learning a subject, writing and checking a report.

These collections are also the best way to learn how to *write* skills: open the files and read them. A skill is plain text, and good ones show how to break a job into steps, what to check, and when to stop and ask. I think writing skills will become one of the most important abilities of the coming years: it is how you teach an AI to work the way you want.

---

## Hopes and fears

On Saturday 5 December 2026, PauseAI Sverige held demonstrations in Stockholm and Malmö, asking to pause the development of the most powerful AI systems. In their own words (Swedish original): *"Vi befarar att en fortsatt kapplöpning kan leda till att vi förlorar kontrollen över system med övermänskliga förmågor."* That translates as: "We fear that a continued race could lead to us losing control over systems with superhuman capabilities." Three weeks earlier, on 14 November, people marched in Paris for an international AI treaty.

On the other side, Sam Altman, CEO of OpenAI, wrote in 2025 that "in the 2030s, intelligence and energy … are going to become wildly abundant".

My point is not that one side is right. It's that you can test a lot of this yourself, and form your own judgement.

So don't take either side's word for it, and don't decide on gut feeling alone. Both the worried and the enthusiastic have reasons to sound certain. Try the tools yourself: see what they do well, where they fail, and how they change the way you think and work. Then read what the research says, and compare it with what you saw. That way your view is your own, built on your own experience, not borrowed from whoever sounded most convincing.

- PauseAI Sverige, [event page for the demonstration on 5 December 2026](https://pauseai.se/evenemang/2026-12-05-demonstration-kontrollera-ai/)
- Sam Altman, ["The Gentle Singularity"](https://blog.samaltman.com/the-gentle-singularity) (2025)

---

## Energy

| Number | What it means | Source |
|---|---|---|
| 0.24 Wh | Energy for the median text question to Google's Gemini (2025) | Google Cloud blog |
| 33× | How much that energy per question fell from May 2024 to May 2025 | Google Cloud blog |
| 100–1000× | How much more energy reasoning models, agents and video can use per task than a simple text question | IEA (2026) |
| ~3% | Data centres' expected share of world electricity in 2030, as their use roughly doubles from 485 to 950 TWh | IEA (2026) |

The IEA also notes that a simple text query now uses less electricity than running a television for the same time. A single question is small. The heavy uses, the ones I recommend in this talk among them, are growing fast. So: use it with intent.

- IEA, [*Key questions on energy and AI*, executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) (2026)
- Google Cloud, ["Measuring the environmental impact of AI inference"](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference) (2025)

---

## Discovery: AlphaFold

The protein on the slide is human myoglobin, which stores oxygen in your muscles. It shows AlphaFold's *predicted* shape, coloured by the model's own confidence (pLDDT). Blue means very high confidence and orange means very low. It is a prediction, not a measurement: experiments still have to check it.

Demis Hassabis and John Jumper shared half of the 2024 Nobel Prize in Chemistry for AlphaFold. David Baker received the other half, for computational protein design.

- The model is [AF-P02144-F1 in the AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/entry/P02144) (EMBL-EBI, CC BY 4.0).
- [The Nobel Prize in Chemistry 2024](https://www.nobelprize.org/prizes/chemistry/2024/summary/)

---

## Chatbots, agents and recursive self-improvement

A **chatbot** takes turns: you ask, it answers, and you do the work in between (copy, paste, try, come back).

A **coding agent** works in a loop, in a folder on your own computer:

1. you give it a goal
2. it plans, writes code, runs and tests it
3. it reads the errors and tries again, until it works
4. it comes back to you for decisions

**Recursive self-improvement** is what happens when that loop works on AI itself: better AI helps build better AI. In February 2026, OpenAI described GPT-5.3-Codex as "our first model that was instrumental in creating itself". Early versions helped debug its own training, manage its deployment and analyse its test results. The idea is old: in 1965 the mathematician I. J. Good wrote that an "ultraintelligent machine could design even better machines".

It is a source of both hope (faster science) and fear (a loop that runs faster than we can steer). Today, people still decide what to train, how to test it and whether to release it.

- OpenAI, ["Introducing GPT-5.3-Codex"](https://openai.com/index/introducing-gpt-5-3-codex/) (February 2026)
- IEEE Spectrum, ["Recursive self-improvement"](https://spectrum.ieee.org/recursive-self-improvement)

---

## Build for your own frustration

I built Handla, a shared shopping list that learns the order I walk through each store, because unsorted lists annoyed me. I can add items by tapping on my phone, or by telling an AI "add what this recipe needs". I wrote the rules for what the AI may do: it may add items, but never remove them unless I ask.

You can do the same, without a server:

1. **Find the annoyance.** A homework schedule, a training log, the band's setlist, who owes whom after the trip, a quiz before the test, which bus you need to run for.
2. **Describe it to an AI.** *"I'm annoyed by X. Ask me questions, then build the simplest app that fixes it."* Claude, ChatGPT and Gemini can all build small web apps right in the chat window.
3. **Use it, and keep changing it.** Whenever something bugs you, ask for a change. It doesn't have to be for anyone else: software just for you is reason enough. When you outgrow the browser, move on to a coding agent.

---

## Creativity with AI: better, but more alike

**The study.** Doshi and Hauser ran an online experiment with 293 writers, each writing a short story of about eight sentences. Writers were randomly put into one of three groups:

- no AI
- could ask an AI (GPT-4) for 1 three-sentence starting idea
- could ask for up to 5 such ideas

Writers also took a short test of their own creativity beforehand (the Divergent Association Task). Then 600 other people rated the stories, without being told which group each story came from.

**What they found.**

- **Each story got more creative.** Compared with no AI, judged novelty rose 5.4% with 1 AI idea and 8.1% with up to 5 ideas.
- **The biggest lift went to the least creative writers:** +6.3% (1 idea) and +10.7% (5 ideas) in novelty. For the most creative writers, AI made little difference.
- **But the stories became more alike.** Measured with text embeddings, stories written with AI ideas were more similar to each other, and to the AI's ideas, than stories written without AI.

The authors' summary: an increase in individual creativity at the risk of losing collective novelty.

The dot clusters on my slide are an illustration of "more alike". They are not the study's data. For the real distributions, see Figure 4 in the paper.

**My rule.** Sketch your own idea first. Then ask for three directions that each break a different convention. You choose: that choice is the creative act.

**Against "more alike".** Newer research points the same way as this rule:

- When the AI asks you questions that make you develop your own idea, instead of rewriting it for you, your idea still gets better, and you keep more variety and more sense that the idea is yours. Rewriting gave the biggest quality boost, but at the cost of both. ([Maier, Schneider & Feuerriegel](https://arxiv.org/abs/2510.23324), two experiments with 486 and 640 participants.)
- Asking the AI first to plan several clearly different directions, and then to develop each one, gives a more varied set of ideas without losing quality. ([Ibrahim, Azad & Baten, "Anchorless Diversification"](https://arxiv.org/abs/2605.30150))
- AI models drift towards the most typical answer, partly because people training them prefer familiar text. A simple counter-move is to ask for several answers *with their probabilities* and to look closely at the unusual ones. In creative writing this gave 1.6–2.1 times more variety. ([Zhang et al., "Verbalized Sampling"](https://arxiv.org/abs/2510.01171), ICML 2026; [code and examples](https://github.com/CHATS-lab/verbalized-sampling))

A prompt to try:

```
Here's my own idea for [my project]: [your idea].
Give me 5 clearly different directions I haven't thought of. For each, guess how likely a typical AI would be to suggest it, so I can see which ones are unusual.
Don't pick a favourite and don't develop them. I'll choose, and build on it myself.
```

- Doshi, A. R., & Hauser, O. P. (2024). [Generative AI enhances individual creativity but reduces the collective diversity of novel content](https://doi.org/10.1126/sciadv.adn5290). *Science Advances* 10, eadn5290. Open access, CC BY 4.0.

---

## Learning: doing it for you, or with you?

**The main study on the slide.** Bastani and colleagues ran a field experiment with nearly 1,000 students at a high school in Turkey, during maths practice sessions. There were three groups:

- **no AI**
- **free ChatGPT-style help** (GPT Base)
- **a tutor version that gave hints instead of answers** (GPT Tutor)

The tutor was asked to give teacher-designed hints instead of giving away answers.

| | While practising, with AI | Exam, with AI taken away |
|---|---|---|
| Free ChatGPT-style help | +48% | −17% |
| Tutor that gives hints | +127% | no significant difference from no AI |

Both percentages are compared with students who had no AI. The free helper made practice look better but learning worse. The hint-giving design largely removed that harm.

- Bastani, H., et al. (2025). [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://doi.org/10.1073/pnas.2422633122). *PNAS*.

**Other studies** find real gains when AI is set up to guide rather than to answer:

- **Sierra Leone, 2026.** A randomised trial with 1,763 junior secondary students in 48 maths classrooms, using Gemini's Guided Learning in teacher-led lessons. It found a significant improvement of +0.26 standard deviations. This is a technical report from Google and has not been peer reviewed, but the trial was preregistered. [LearnLM Team, "Teaching with Gemini"](https://goo.gle/LearnLM-SierraLeone-May26)
- **19 universities, 2026.** A randomised trial with about 7,200 students over three semesters. AI tools designed by the students' own teachers improved results on proctored, in-person exams. This is a preprint. [Li et al., arXiv:2611.19099](https://arxiv.org/abs/2611.19099)
- **Undergraduates, 2026.** Students who used AI as a tutor kept their gains a week later. Students who let AI write for them lost theirs. This is a working paper. [Contractor & Reyes, arXiv:2607.08849](https://arxiv.org/abs/2607.08849)

---

## Getting started this Christmas

- **Start free** in the browser with Claude, ChatGPT or Gemini. Free plans let you build and share small apps, but an app may not remember what you entered between visits: on Claude, for example, storing data in an app starts with the paid Pro plan.
- **When you want more, try a coding agent.** From the companies there are Claude Code, OpenAI Codex and Google Antigravity. There are also open-source agents such as OpenCode and Pi, where you can see how they work and choose which AI model to use. Prices and free tiers change often, so check each product's own pricing page.
- **Check the age limits.** Claude's consumer service is for people aged 18 and over. Other services require a guardian's permission if you are under 18.
- **Build something** small enough to finish and useful enough that you actually use it. It's perfectly fine if it's only for you, or for your grandma. It doesn't need users or an audience to be worth building.

---

## Image credits

- Texas Instruments TI-99/4A: Jzh2074, CC BY-SA 4.0, Wikimedia Commons
- Commodore 128: Evan-Amos; Amiga 500: Bill Bertram, CC BY-SA, Wikimedia Commons
- March for an AI treaty, Paris, 14 November 2026: GrandEscogriffe, CC BY 4.0, Wikimedia Commons
- Sam Altman: TechCrunch, CC BY 2.0, Wikimedia Commons
- Myoglobin: AlphaFold DB model AF-P02144-F1 (EMBL-EBI, CC BY 4.0)
- The "dream" image: AI-generated for one of my talks in 2023
