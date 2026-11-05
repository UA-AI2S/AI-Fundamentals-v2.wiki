# Module 3 — Working with AI


---

## Section 1 — Overview

### Introduction

Modules 1 and 2 asked what AI is and how to judge claims made about it. Module 3 turns to practice: how to work with AI on real tasks. Most professionals now use AI assistants for drafting, summarizing, analysis and coding, and a growing number delegate multi-step work to *agents*, systems that take actions on their behalf. The difference between a good and a poor outcome rarely lies in the tool. It lies in four decisions that you control: which work to hand to AI, how clearly you describe it, how much authority you give it, and how you check what comes back.

This module also confronts a risk that is easy to miss because it feels like progress: when AI does more of the thinking, your own skills can weaken. You will see what the research does and does not show, and you will build habits that keep your expertise strong.

Module 3 is the most hands-on module of the course. You will build two artifacts that you will keep using: a **Personal Eval Set**, a small collection of your own tasks used to test any AI tool, and the first draft of your **Personal AI Use Charter**, which records what you delegate, what you share, what you verify and what you keep human.

This module relies on earlier ideas: the jagged frontier (Chapter 1.5), hallucination and benchmark limits (Modules 1 and 2), and the **SEATS check** and **evidence tiers** (see the Course Guide, section 6).

### Topics covered

1. Ways of working with AI: automation, augmentation and agency; the four competencies of delegation, description, discernment and diligence; the four zones of the course's use charter
2. Saying what you mean: the six-part brief, examples, prompt patterns, and why problems come before prompts
3. Delegating to agents: scope, permissions and checkpoints; prompt injection, excessive agency and the lethal trifecta
4. Testing AI on your own work: evaluation sets, scoring, criteria drift and the limits of AI judges
5. Protecting your expertise: cognitive offloading, the evidence on deskilling, and habits that keep you sharp

### Learning objectives

By the end of this module, you will be able to:

| # | Objective | Bloom's level |
|---|---|---|
| 1 | **Classify** a task into one of four zones (Delegate, Collaborate, Verify first, Keep human) and justify the choice | Analyze |
| 2 | **Write** a six-part brief that states goal, context, audience, constraints, format and definition of done | Apply |
| 3 | **Design** an agent delegation with a bounded scope, minimal permissions and human checkpoints | Apply |
| 4 | **Identify** prompt injection and excessive-agency risks in an agent setup using the lethal-trifecta test | Analyze |
| 5 | **Build and score** a Personal Eval Set of real tasks, and explain the limits of small samples and AI judges | Evaluate |
| 6 | **Evaluate** evidence on cognitive offloading and **plan** habits that protect your own expertise | Evaluate |

### How the 8 hours are spent

| ✓ | Step | Time |
|---|---|---|
| ☐ | **Section 1:** watch the module introduction video (3 min), skim this overview and write **Field Journal Entry 5** | 20 min |
| ☐ | **Section 2:** Chapter 3.1 — Ways of Working with AI | 55 min |
| ☐ | Chapter 3.2 — Saying What You Mean | 55 min |
| ☐ | Chapter 3.3 — Delegating to Agents | 55 min |
| ☐ | Chapter 3.4 — Testing AI on Your Own Work | 55 min |
| ☐ | Chapter 3.5 — Protecting Your Expertise | 55 min |
| ☐ | **Section 3:** Activity 1 (Delegation Drill), Activity 2 (Personal Eval Set v1), SEATS practice, **Field Journal Entry 6**, charter draft | 145 min |
| ☐ | **Section 4:** use the Suggested Reading Guide before the quizzes and activities | 40 min |
| | **Total** | **480 min** |

**How each chapter's 55 minutes are spent.** Introduction and lesson, 15 min · the *Start here* resource, 10 min · five exercises, 22 min · quiz, 8 min. Skim the publication list at the end of each chapter as part of the lesson. Plan study blocks of 20–30 minutes so that you can stop at natural points.

### Field Journal Entry 5 — How I work with AI today (150–250 words)

1. List the last three tasks for which you used an AI tool (or, if you have not used one, three tasks you might). For each, write what you asked, what you did with the answer and whether you checked it.
2. Which task would you now hesitate to hand to AI, and why?
3. What is one thing you do today that you would not want to lose the ability to do without AI?

*Keep this entry. You will compare it with Entry 6 at the end of this module.*

---

## Section 2 — Foundational Concepts

### Chapter 3.1 — Ways of Working with AI

**Time:** 55 min · **Bloom's levels:** Understand → Analyze

#### Introduction

"Should I use AI for this?" is the wrong first question, because it has only two answers. A better question is *how* the work should be shared between you and the tool, and *how much* you should rely on what you get back. This chapter gives you vocabulary for the options and a simple sorting method you will use for the rest of the course.

#### Lesson

**Three modes of working.** The AI Fluency framework developed by Rick Dakan and Joseph Feller (and used in Anthropic's educational materials) distinguishes three ways people interact with AI:

- **Automation:** the AI performs a specific task that you have defined, such as reformatting references or extracting dates from a set of emails.
- **Augmentation:** you and the AI work as thinking partners, going back and forth, for example when drafting a report, exploring options or critiquing an argument.
- **Agency:** you configure the AI to act on its own, over several steps, on your behalf. Chapter 3.3 covers this mode.

The modes differ in how much control you hold at each moment. In automation you specify and then check. In augmentation you stay in the loop continuously. In agency you set boundaries in advance and review afterwards, so the quality of your setup matters more.

**Four competencies.** The same framework names four competencies, known as the 4Ds:

| Competency | Question it answers | Where this course teaches it |
|---|---|---|
| **Delegation** | What should I do myself, and what should AI do? | Chapters 3.1 and 3.3 |
| **Description** | How do I communicate what I need, clearly enough to get it? | Chapter 3.2 |
| **Discernment** | Is what the AI produced accurate, appropriate and useful? | Chapter 3.4, plus the SEATS check |
| **Diligence** | Am I using AI responsibly, and do I take responsibility for the result? | Chapter 3.5 and Module 4 |

Notice that three of the four competencies concern *you*, not the model. Better prompts do not rescue a poor delegation decision, and a good delegation fails if nobody checks the output.

**Why delegation is not obvious: the jagged frontier.** In Chapter 1.5 you met a field experiment with consultants at Boston Consulting Group. For tasks inside AI's capabilities, consultants who used AI completed more tasks, finished faster and produced higher-quality work. For a task deliberately chosen to lie outside the frontier, consultants using AI were less likely to produce correct solutions than those working without it (Dell'Acqua et al., 2026). The authors also observed that successful users adopted different working patterns, which they called "centaur" (a clear division of labor between human and AI) and "cyborg" (continuous, interwoven collaboration). The practical lesson is that the boundary between tasks AI does well and tasks it does badly is hard to see in advance, which is why you will test it on your own work in Chapter 3.4.

**Four zones: a sorting method for this course.** The following four-zone method is this course's own teaching tool, not an established standard. It is a way to turn the 4Ds into a decision. For any task, consider five questions:

1. **Stakes.** What happens if the output is wrong and nobody notices?
2. **Verifiability.** Can I check the result quickly and reliably, or would checking cost as much as doing the work?
3. **My expertise.** Do I know enough to judge the output? (If not, you cannot supervise.)
4. **Confidentiality.** Would using the tool expose personal, client or proprietary information?
5. **Learning.** Is this a skill I am trying to build or maintain?

The answers place the task in one of four zones:

| Zone | Typical profile | Working rule |
|---|---|---|
| **Delegate** | Low stakes, easy to verify, routine | Let AI do it; spot-check results |
| **Collaborate** | Moderate stakes; you can judge quality; benefits from iteration | Work back and forth; you decide |
| **Verify first** | High stakes, but AI can produce a useful draft | Treat output as a lead; check every claim against a source before use |
| **Keep human** | Judgment, accountability, sensitive information, relationships, or a skill you must keep | Do it yourself; AI at most as a reviewer afterwards |

**Worked example.** A project coordinator considers four tasks. (a) Reformatting a bibliography: low stakes, instantly checkable: *Delegate*. (b) Drafting an email to a client about a delayed delivery: moderate stakes, she can judge tone and facts: *Collaborate*. (c) Summarizing a 60-page regulation for a compliance memo: high stakes, but AI can produce a first pass; every cited clause must be checked against the text: *Verify first*. (d) Deciding which team member to put on a performance plan: personal, high-stakes, accountable, and confidential: *Keep human*. The zones are not permanent; they move as you learn how the tool performs on your tasks, and as your own skills change.

**Two cautions.** First, a task's zone depends on *your* expertise. A physician can verify a drafted clinical summary; a layperson cannot, so for the same task the layperson belongs in a more cautious zone. Second, zones describe a decision, not a guarantee. "Delegate" does not mean "never look."

**Sharing information.** Before you place any text in a tool, check your organization's policy and the tool's data terms. A frequently safe default is to remove names and identifiers, but anonymizing is not always enough: a few details can identify a person or a client. When in doubt, the task belongs in *Keep human* until you have an approved tool.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** Name the three modes of working with AI and the four competencies.
2. **Distinguish — Understand.** For each, say which mode it is: (a) asking an assistant to convert a table into CSV; (b) brainstorming interview questions in a back-and-forth chat; (c) setting up a tool to check a shared inbox each morning and file receipts into folders.
3. **Sort — Apply.** Place five of your own recent or upcoming tasks into the four zones. Give one reason for each.
4. **Analyze — Analyze.** Take one task you placed in *Delegate*. Change one answer to the five questions (for example, the stakes rise) and say how its zone changes.
5. **Defend — Evaluate.** A colleague says, "If AI can do it, I should always let it." Write three sentences that respond using the jagged-frontier evidence and the idea that zones depend on your expertise.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Automation, augmentation, agency; delegation, description, discernment, diligence.
- **Exercise 2:** (a) Automation. (b) Augmentation. (c) Agency.
- **Exercise 3:** A strong answer uses all five questions, not only stakes, and places at least one task in *Keep human*.
- **Exercise 4:** For example, a newsletter draft (Delegate) becomes a regulatory notice (Verify first) once errors carry legal consequences.
- **Exercise 5:** The experiment found worse performance with AI on a task outside the frontier; the frontier is hard to see in advance; and you can only supervise what you can judge.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Dakan & Feller, AI Fluency framework — the free introductory course from Anthropic (search "Anthropic AI Fluency Framework & Foundations") | Online course materials · read the framework overview, about 10 min | Source of the three modes and the 4Ds |
| Optional | Dell'Acqua et al., "Navigating the jagged technological frontier" — read the abstract and the first results section | Peer-reviewed · 10 min | The evidence behind the jagged frontier |
| Optional | Your organization's AI-use or data policy | Internal · 10 min | Sets the limits on what you may share |
| Advanced | Bastani et al. (2025), *PNAS* — introduction and Figure 1 | Peer-reviewed | The learning cost of unrestricted access (Chapter 3.5) |

#### Quiz 3.1 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** In the AI Fluency framework, which pair names two of the four competencies?
- A. Prompting and fine-tuning
- B. Training and inference
- C. Speed and scale
- D. Delegation and discernment

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Prompting is part of description, and fine-tuning is a technical activity, not a competency in the framework.
- **B — Incorrect.** These describe stages in how models work (Module 1), not user competencies.
- **C — Incorrect.** Speed and scale are properties of tools, not of the person using them.
- **D — Correct.** The four competencies are delegation, description, discernment and diligence.

</details>

**Q2. (Understand)** A researcher sets up a tool to monitor several journals each week, tag new papers by topic and email a list. Which mode is this?
- A. Automation, because the tool never uses a language model
- B. Agency, because the AI acts over several steps on her behalf within boundaries she set
- C. Augmentation, because she reads the list
- D. None; it is not AI

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Automation means performing a defined task on request; this setup acts repeatedly and across steps.
- **B — Correct.** She configured the system to act on her behalf, which is agency; her setup and review matter most.
- **C — Incorrect.** Augmentation implies back-and-forth thinking together; reading output afterwards does not make it so.
- **D — Incorrect.** The mode describes how the human and AI share work, not whether the system is new.

</details>

**Q3. (Understand)** In the Boston Consulting Group experiment, what happened on the task deliberately chosen to lie outside AI's frontier?
- A. Consultants using AI were less likely to produce correct solutions than those working without it
- B. Consultants using AI performed the same as those without it
- C. Consultants using AI performed better but more slowly
- D. All consultants failed

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** On that task, AI users were less likely to produce correct solutions, which shows that unexamined reliance can hurt.
- **B — Incorrect.** There was a difference, and it favored working without AI on that task.
- **C — Incorrect.** The reported effect on correctness was negative, not positive.
- **D — Incorrect.** Many consultants did solve the task; the difference was in the rate of correct solutions.

</details>

**Q4. (Apply)** An analyst must send a figure to a regulator. The AI can draft the calculation, but an error could trigger a fine. Which zone fits best?
- A. Delegate, because the AI is usually accurate
- B. Keep human, because AI can never help with calculations
- C. Verify first, because the draft is useful but every number must be checked against sources before use
- D. Collaborate, because the stakes are moderate

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** "Usually accurate" is not enough when errors have legal consequences.
- **B — Incorrect.** The draft can save time; the point is not to rely on it without checking.
- **C — Correct.** High stakes plus a useful draft is the profile of *Verify first*.
- **D — Incorrect.** A fine for an error means the stakes are high, not moderate.

</details>

**Q5. (Analyze)** Why might the same task belong in different zones for two people?
- A. Because zones are assigned by the software vendor
- B. Because your expertise determines whether you can judge the output, and so how much you can safely rely on it
- C. Because one person has a faster computer
- D. Because AI behaves differently depending on who is typing

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Zones are a decision you make; vendors do not assign them.
- **B — Correct.** If you cannot judge a draft, you cannot supervise it, so the same task needs more caution.
- **C — Incorrect.** Hardware has no bearing on the zone.
- **D — Incorrect.** The model's behavior depends on the input, not on who types it; the difference lies in the person's ability to evaluate the output.

</details>

#### Highly cited publications mentioned in this lesson

- Dakan, R., & Feller, J. *AI Fluency framework* (the 4D framework; educational materials published with Anthropic). Not a peer-reviewed publication.
- Dell'Acqua, F., et al. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of artificial intelligence on knowledge worker productivity and quality. *Organization Science.* https://doi.org/10.1287/orsc.2025.21838

---

### Chapter 3.2 — Saying What You Mean

**Time:** 55 min · **Bloom's levels:** Understand → Apply

#### Introduction

When an AI answer disappoints, the cause is often the request. A colleague who is handed "write something about our results" would ask who it is for, how long it should be and what you want it to do. An AI assistant usually does not ask; it guesses. This chapter teaches you to write briefs that remove the guesswork, and to recognize when the real problem is that you have not yet decided what you want.

#### Lesson

**Problems before prompts.** Many weak results come from an unclear problem, not an unclear prompt. Before typing, write two sentences: *What decision or product will this output feed?* and *How will I know it is good?* If you cannot answer, the work is thinking, and AI is more useful as a partner in that thinking (ask it to question you) than as a producer of text.

**The six-part brief.** A reliable brief answers six questions. The structure is a teaching device that gathers advice common to many prompting guides; it is not a standard.

| Part | Question | Example |
|---|---|---|
| **Goal** | What do I want done, and why? | "Draft a one-page update that helps my director decide whether to extend the pilot." |
| **Context** | What does the AI need to know that it cannot guess? | "The pilot ran for 8 weeks in two clinics; attendance rose; costs are not yet analyzed." |
| **Audience** | Who will read or use this? | "A director with no statistics background." |
| **Constraints** | What must be included, avoided or kept within limits? | "No more than 300 words; do not claim causation; do not invent figures." |
| **Format** | What shape should the output take? | "Three short paragraphs and a bulleted list of open questions." |
| **Definition of done** | What would make this good enough? | "Every number comes from the notes I pasted; open questions are flagged." |

*Definition of done* is the part most often missing, and it is the bridge to Chapter 3.4, because it is exactly what you will later test.

**Weak and strong, side by side.** *Weak:* "Summarize this report." *Stronger:* "Summarize the attached report for a hospital board member who has five minutes. Give the three findings that affect budget decisions, each in one sentence, then list any claims in the report that the data does not clearly support. Quote the report's own wording for numbers. If something is unclear, say so rather than guessing."

**Show, do not only tell.** Giving one to three examples of the output you want is called *few-shot prompting*. Brown et al. (2020) showed that large language models can pick up a task from a few examples placed in the prompt, without any retraining, and that this ability grows with model size. Examples work well for style, structure or classification labels. Two warnings: examples can be copied too literally, so vary them; and they can leak confidential data if you use real cases.

**Small changes can matter a lot.** Sclar et al. (2023) tested how much a model's accuracy changes when the *format* of a prompt changes while its meaning stays the same (for example, spacing, separators or capitalization). They report differences of up to 76 accuracy points for one open model, and found that the sensitivity persisted when models got larger or when more examples were given. The consequence is not that you must hunt for a magic phrase, but that **a single try is weak evidence**: if a result matters, test the same task with two or three differently worded briefs before you conclude that the tool cannot do it, or that it can.

**Why people struggle.** Zamfirescu-Pereira et al. (2023) observed non-experts designing prompts for a language-model chatbot. Participants tended to try a prompt, see a failure, and change it by hunch, without a systematic plan, and they often assumed the model would behave like a human recipient (for example, expecting it to infer unstated instructions or to react to a rule they had given once). The lesson is to **change one thing at a time and keep notes**: which version of the brief, what changed, what happened.

**Prompt patterns.** White et al. (2023) catalogued 16 reusable prompt patterns, in the style of software design patterns. Two are especially useful to professionals:

- **Flipped Interaction.** Ask the AI to question *you* until it has enough to do the task: "Before you draft anything, ask me up to five questions about what you need to know. Ask one at a time."
- **Question Refinement.** Ask the AI to suggest a better version of your question: "Suggest a clearer, more specific version of my question, and explain what you changed."

Both help when you are not yet sure what you want, and both address the problem-before-prompt issue directly.

**Iterating with judgment.** A first answer is a draft. Useful follow-ups include asking the AI to list its assumptions, to separate what came from your pasted material from what it added, to argue the opposite view, and to flag what it is least sure of. Remember Module 1: a model's statement of confidence is not evidence, and it can state a false claim fluently. Asking for assumptions helps you review; it does not verify.

**Handling sensitive material.** Include only what the task requires. Replace identifiers with neutral labels (for example, "Client A") and remember that anonymizing may not fully protect identity. Follow your organization's policy.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** List the six parts of a brief.
2. **Diagnose — Analyze.** For the prompt "Make this better," say which of the six parts are missing and what the AI will have to guess.
3. **Rewrite — Apply.** Pick a real task from your work. Write a six-part brief for it (about 100 words).
4. **Pattern — Apply.** Write a Flipped Interaction prompt for a task you find hard to specify, and list the three questions you hope the AI will ask.
5. **Evaluate — Evaluate.** You tried one prompt, got a poor answer, and concluded "AI cannot do this." Using the Sclar et al. and Zamfirescu-Pereira et al. findings, explain why that conclusion is premature and what you would do next.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Goal, context, audience, constraints, format, definition of done.
- **Exercise 2:** All six are missing; the AI must guess what "better" means, for whom, how long, what to keep and when it is done.
- **Exercise 3:** A strong brief includes a testable definition of done (for example, "every number matches my notes").
- **Exercise 4:** Expect questions on audience, purpose and constraints; if the AI does not ask them, add them to the brief.
- **Exercise 5:** One try is weak evidence because wording and format effects can be large; make one change at a time, keep notes, and test two or three versions before concluding.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | MIT Sloan Teaching & Learning Technologies, "Effective Prompts for AI: The Essentials" (mitsloanedtech.mit.edu/ai/basics/effective-prompts/) | University guide (institutional tier) · 2023 · about 10 min | A readable overview of context, specificity and iteration; compare it with the six-part brief |
| Optional | Your AI provider's own prompting guide (for example, from Anthropic, OpenAI, Google or Microsoft) | Company documentation (press tier) · 15 min | Tool-specific tips; treat as advice, not evidence |
| Optional | White et al., "A Prompt Pattern Catalog to Enhance Prompt Engineering with ChatGPT" (arXiv:2302.11382) — skim the pattern list | Preprint · 10 min | The 16-pattern catalog |
| Advanced | Sclar et al., "Quantifying Language Models' Sensitivity to Spurious Features in Prompt Design" (arXiv:2310.11324) | Preprint; published at ICLR 2024 | Evidence on prompt-format sensitivity |

#### Quiz 3.2 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** Which part of a brief states what would make the output good enough?
- A. Audience
- B. Format
- C. Context
- D. Definition of done

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Audience says who will use the output.
- **B — Incorrect.** Format describes the shape of the output, not whether it is good.
- **C — Incorrect.** Context supplies background the AI cannot guess.
- **D — Correct.** The definition of done is the success test, and it is what you will use to evaluate the output.

</details>

**Q2. (Understand)** What does the finding by Sclar et al. imply for how you test an AI tool?
- A. Prompt wording never matters
- B. You should always use the longest possible prompt
- C. A single poorly worded attempt may mislead you, so test a few variations before drawing a conclusion
- D. Only experts can write prompts

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** The study found large effects from wording and format changes that left the meaning unchanged.
- **B — Incorrect.** Length is not the point; clarity and testing are.
- **C — Correct.** Because formatting alone can shift accuracy a great deal, one try is weak evidence either way.
- **D — Incorrect.** The lesson concerns method (varying and recording), not credentials.

</details>

**Q3. (Understand)** What is few-shot prompting?
- A. Retraining the model on a few examples
- B. Asking the same question a few times
- C. Giving a few examples of the desired output inside the prompt
- D. Limiting the model to a few words

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Few-shot prompting does not change the model's weights; the examples are part of the input.
- **B — Incorrect.** Repeating a question is a different practice.
- **C — Correct.** The examples show the model the task or style without retraining.
- **D — Incorrect.** "Shot" refers to examples, not word limits.

</details>

**Q4. (Apply)** You are not sure what you want from a long report review. Which technique from the lesson fits best?
- A. Flipped Interaction: ask the AI to question you until it has what it needs
- B. Paste more text and hope
- C. Ask the same question in capital letters
- D. Remove the audience and format so the AI has more freedom

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Flipped Interaction helps you clarify the problem before the AI produces anything.
- **B — Incorrect.** More text without a clear purpose adds noise.
- **C — Incorrect.** Capitalization is a surface change and does not solve missing information.
- **D — Incorrect.** Removing constraints increases guessing.

</details>

**Q5. (Evaluate)** A colleague tells you, "I asked the AI to list its assumptions, so I know its answer is correct." What is the best response?
- A. Correct; listing assumptions verifies a claim
- B. Incorrect; assumptions cannot be listed
- C. Correct only for long answers
- D. Incorrect; listing assumptions helps you review the output, but it does not verify the claims, which still need checking against sources

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** A model can list assumptions fluently and still be wrong.
- **B — Incorrect.** Asking for assumptions is a useful review prompt.
- **C — Incorrect.** Length is irrelevant to whether a claim is true.
- **D — Correct.** Assumptions help you decide what to check; verification means comparing claims with reliable sources.

</details>

#### Highly cited publications mentioned in this lesson

- Brown, T. B., et al. (2020). Language models are few-shot learners. *Advances in Neural Information Processing Systems, 33.* arXiv:2005.14165
- Sclar, M., Choi, Y., Tsvetkov, Y., & Suhr, A. (2023). Quantifying language models' sensitivity to spurious features in prompt design, or: How I learned to start worrying about prompt formatting. arXiv:2310.11324 (published at *ICLR 2024*).
- Zamfirescu-Pereira, J. D., Wong, R. Y., Hartmann, B., & Yang, Q. (2023). Why Johnny can't prompt: How non-AI experts try (and fail) to design LLM prompts. *Proceedings of CHI '23.* https://doi.org/10.1145/3544548.3581388
- White, J., et al. (2023). A prompt pattern catalog to enhance prompt engineering with ChatGPT. arXiv:2302.11382

---

### Chapter 3.3 — Delegating to Agents

**Time:** 55 min · **Bloom's levels:** Understand → Apply → Analyze

#### Introduction

A chatbot gives you text. An *agent* acts: it can read your email, search the web, run code, edit files or send messages, and it can do several of these in sequence without asking you at each step. That makes agents powerful and risky in a way that chat is not. This chapter teaches you how to give an agent a job safely, using ideas from security and from ordinary management: define the scope, grant the least access that works, and place checkpoints where mistakes would be costly.

#### Lesson

**What an agent is.** In this course, an **agent** is a system in which a language model repeatedly decides on an action, uses a *tool* (a search, a file editor, a calendar, a payment interface), observes the result and decides what to do next, until it judges the task finished or is stopped. The model is the same kind you met in Module 1, with the same weaknesses: it can misread instructions, state falsehoods confidently and be led astray. The difference is that its errors can now become *actions*.

**Three design decisions.**

1. **Scope: what is the job, exactly?** Write the task as you would for a new colleague: the goal, the boundaries (what is *not* part of the job), what to do when stuck, and how to report. Vague scopes invite wandering. "Keep my inbox tidy" is vague; "Each morning, label emails from these five senders, draft but do not send replies, and list anything that mentions a deadline" is workable.
2. **Permissions: what can it touch?** Apply the **principle of least privilege**: give the agent only the access and tools the task requires. Prefer *read-only* access to read-write access; *draft* to *send*; a *copy* of a folder to the original; a spending limit of zero until you have reason to raise it.
3. **Checkpoints: where must a human approve?** Place approval steps before actions that are **irreversible** (sending, deleting, paying, publishing), **external** (affecting other people) or **costly**. Keep a log so you can see what the agent did and why.

A useful test is: *If this agent made the worst plausible mistake, how would I find out, and what could I undo?*

**Prompt injection.** Language models read instructions and data as one stream of text; they cannot reliably tell which words are your commands and which are merely content they have fetched. **Prompt injection** is an attack in which text planted in that content tells the model to do something else. The term was popularized by the developer Simon Willison. Greshake et al. (2023) described *indirect* prompt injection, in which the attacker never talks to the model at all: malicious instructions are hidden in a web page, email or document that an application retrieves, and the model may follow them. They demonstrated attacks against real-world LLM-integrated applications and showed how such instructions could, for instance, lead to data theft or manipulation of what a user sees. No complete defense is known; the responsible response is to limit what a compromised agent could do.

**Excessive agency.** The Open Worldwide Application Security Project (OWASP) publishes a widely used list of risks for applications built on language models. In its 2025 edition, prompt injection is listed first (LLM01), and **excessive agency** appears as LLM06: giving a model-based system more functionality, permissions or autonomy than its task needs, so that unexpected or manipulated outputs can cause damage. These map directly onto the three design decisions above: excessive functionality is a scope problem, excessive permissions a least-privilege problem, and excessive autonomy a checkpoint problem.

**The lethal trifecta.** Willison (2025) offers a quick test for agent setups. Danger is greatest when a single agent combines all three of:

1. **Access to private data** (your email, files, customer records);
2. **Exposure to untrusted content** (web pages, incoming email, shared documents, anything an outsider could write); and
3. **The ability to communicate externally** (send email, make web requests, post messages).

With all three, an attacker's hidden instruction in untrusted content can tell the agent to find your private data and send it out. The remedy is to **remove at least one leg** of the trifecta for each task: an agent that reads untrusted web pages should not also hold your private files and a way to send them away.

**A delegation checklist.** Before running any agent task:

- ☐ Can I state the goal, the boundaries and "done" in four sentences?
- ☐ Is access limited to what the task needs, and read-only where possible?
- ☐ Does the setup avoid combining private data, untrusted content and external communication?
- ☐ Which actions require my approval, and will I see them *before* they happen?
- ☐ Is there a log, and a way to stop or undo?
- ☐ Am I allowed to use this tool with this information, under my organization's policy?
- ☐ What is my plan for reviewing the results? (The oversight log in Activity 1 records this.)

**Start small.** Trust an agent the way you would trust a new employee: begin with narrow, reversible tasks, review the work closely, and widen scope only after you have evidence from your own testing (Chapter 3.4).

**Accountability.** Delegating an action does not delegate responsibility. If an agent sends a wrong message under your name, you answer for it. This is the competency called *diligence*.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** State the three parts of the lethal trifecta.
2. **Explain — Understand.** In your own words, explain why a web page can "give instructions" to an AI agent that reads it.
3. **Apply — Apply.** Rewrite the scope "Manage my calendar" as a safe, bounded job. Include one boundary, one permission limit and one checkpoint.
4. **Analyze — Analyze.** An agent can read your company's customer files, browse supplier websites and email suppliers. Which legs of the trifecta are present, and how would you redesign the setup so that one is removed?
5. **Evaluate — Evaluate.** Your team wants an agent that automatically pays invoices it finds in a shared inbox. Identify two risks using the OWASP ideas and propose two controls.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Private data, untrusted content, external communication.
- **Exercise 2:** The model processes instructions and fetched content as text in one stream and cannot reliably separate your commands from text on a page, so text placed on a page may be followed.
- **Exercise 3:** For example: "Each Friday, list next week's meetings that lack an agenda and draft (not send) reminder emails. Do not accept, decline or move meetings. Read-only calendar access. I approve every draft."
- **Exercise 4:** All three are present. Remove one: for example, split into two agents, one that browses suppliers without access to customer files, and one that emails from approved templates with no web browsing.
- **Exercise 5:** Risks: excessive agency (it can pay) and prompt injection through a fraudulent or manipulated invoice. Controls: require human approval for payments, set a payment limit, verify the sender against a vendor list, keep a log.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Simon Willison, "The lethal trifecta for AI agents" (simonwillison.net, June 2025) | Expert blog post (press tier) · about 10 min | The clearest short account of the trifecta |
| Optional | OWASP, Top 10 for LLM Applications 2025 (genai.owasp.org) — read the entries for LLM01 and LLM06 | Community security standard (institutional tier) · 15 min | Names the risks professionals use |
| Optional | Your organization's policy on connecting AI tools to email, files or systems | Internal · 10 min | Defines what you may connect |
| Advanced | Greshake et al., "Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection" (arXiv:2302.12173) | Peer-reviewed workshop paper | The first systematic account of indirect prompt injection |

#### Quiz 3.3 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What is the principle of least privilege?
- A. Give an agent whatever access it asks for
- B. Give the agent only the access and tools its task requires
- C. Let agents work only at night
- D. Use the least expensive model

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Granting broad access increases what a mistake or attack can do.
- **B — Correct.** Minimal permissions limit the damage from errors and manipulation.
- **C — Incorrect.** Timing is unrelated to privilege.
- **D — Incorrect.** Cost of the model is not a security principle.

</details>

**Q2. (Understand)** What is indirect prompt injection?
- A. Typing a rude message to a chatbot
- B. Training a model on poisoned data
- C. A user who forgets to include context
- D. Hidden instructions in content the AI retrieves (a web page, email or document) that the model may follow as if they were yours

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** That describes a user's behavior, not an attack through retrieved content.
- **B — Incorrect.** Data poisoning affects training; injection occurs when the model reads content at run time.
- **C — Incorrect.** Missing context is a prompting problem, not an attack.
- **D — Correct.** The attacker places instructions in content that the agent will read; the attacker never speaks to the model directly.

</details>

**Q3. (Understand)** Which combination makes the "lethal trifecta"?
- A. A fast model, a large context window and a low price
- B. A chatbot, a search engine and a calculator
- C. Access to private data, exposure to untrusted content and the ability to communicate externally
- D. Read-only access, a log and human approval

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** These are product features, not a security pattern.
- **B — Incorrect.** Tools alone do not create the risk; the combination of data, untrusted input and an exit route does.
- **C — Correct.** With all three, an attacker can instruct the agent to leak private data.
- **D — Incorrect.** These are safeguards, the opposite of the trifecta.

</details>

**Q4. (Apply)** Which redesign most directly reduces risk for an agent that reads web pages, holds your private files and can send email?
- A. Make the instructions longer
- B. Remove one of the three: for example, separate browsing from file access, or require approval before anything is sent
- C. Ask the agent to promise to be careful
- D. Give it more tools so it can check itself

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Longer instructions do not stop injected text from being followed.
- **B — Correct.** Breaking one leg of the trifecta, or placing a human approval before sending, removes the path for data theft.
- **C — Incorrect.** A model's assurances are not a control.
- **D — Incorrect.** Extra tools usually widen the attack surface.

</details>

**Q5. (Analyze)** A manager says, "The agent sent the wrong figures to the client, so it is the software's fault." Which response best fits the lesson?
- A. Agreed; accountability lies with the vendor
- B. Agreed, because the model was trained by someone else
- C. The agent is a legal person
- D. Delegating an action does not delegate responsibility: the manager chose the scope, permissions and checkpoints, and answers for the outcome

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Vendors have obligations, but the person who deploys the agent remains responsible for how it is used.
- **B — Incorrect.** Who trained the model does not change who set the delegation.
- **C — Incorrect.** An agent is software and has no legal responsibility.
- **D — Correct.** Diligence means owning the result, which is why scope and checkpoints matter.

</details>

#### Highly cited publications mentioned in this lesson

- Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., & Fritz, M. (2023). Not what you've signed up for: Compromising real-world LLM-integrated applications with indirect prompt injection. *Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security (AISec '23).* arXiv:2302.12173
- OWASP Gen AI Security Project. (2025). *OWASP Top 10 for LLM Applications 2025* (LLM01: Prompt Injection; LLM06: Excessive Agency). https://genai.owasp.org/llm-top-10/
- Willison, S. (2025). The lethal trifecta for AI agents: Private data, untrusted content, and external communication. *simonwillison.net* (blog post, June 2025; not peer-reviewed).

# Module 3 — Working with AI (Part 2 of 2)

> **File:** Part 2 of 2 — Section 2, Chapters 3.4–3.5, Section 3 (Apply and Reflect) and Section 4 (Suggested Reading Guide). Part 1 (`Module_3_Working_with_AI.md`) contains Section 1 and Chapters 3.1–3.3.
> **Time:** about 8 hours (480 minutes) for the whole module · **Guiding question:** How do I divide work between myself and AI, instruct it clearly, supervise it safely, test it on my own tasks and keep my own expertise strong?

---

### Chapter 3.4 — Testing AI on Your Own Work

**Time:** 55 min · **Bloom's levels:** Understand → Apply → Evaluate

#### Introduction

Public benchmarks tell you how a model performs on someone else's questions. They do not tell you whether it will help with *your* reports, *your* data or *your* clients. Modules 1 and 2 explained why benchmark scores can mislead; this chapter shows the practical alternative: a small, personal test set that you design, score and re-run whenever tools or models change.

#### Lesson

**Why test locally.** Three facts make testing on your own work worthwhile. First, performance is uneven (the jagged frontier, Chapter 1.5), so a general score does not predict your result. Second, models and products change often, so last quarter's impression may be out of date. Third, your standards are specific: what counts as "good enough" in your field is rarely captured by a public benchmark.

**A Personal Eval Set.** An evaluation set (or *eval set*) is a small collection of tasks with a way of judging the outputs. For personal use, build it like this:

1. **Collect 6–10 real tasks** from your work, covering the range: easy routine cases, typical cases and at least two hard or unusual ones (for example, a messy input, an ambiguous request or a case where the correct answer is "I cannot tell from this").
2. **Write a reference for each**: the correct answer, or a short list of what a good answer must contain and must avoid. Do this *before* you see the AI's output.
3. **Score each output on a simple scale:** 0 = unusable or wrong; 1 = useful with edits or partly correct; 2 = good enough to use after a normal check.
4. **Record the context:** tool and version (if shown), date, the exact prompt, and who scored.
5. **Re-run and compare** when you change the prompt, the tool or the model.

Remove or mask any confidential content before you share the set with anyone, and keep it out of tools that may retain it.

**Criteria drift: your standards change as you look.** Shankar et al. (2024) studied people who were building evaluators for language-model outputs. They found that people's criteria for "good" were not fixed in advance: seeing outputs made them notice new problems and revise what they wanted. The authors call this *criteria drift*. Practically, this means your first rubric will be incomplete, and **it is normal to revise it** after a first round of scoring. The discipline is to note what changed and why, and then re-score earlier items against the revised rubric, so that comparisons stay fair.

**What a small sample can and cannot tell you.** With ten tasks, a result such as "8 of 10 were fine" is a useful signal, not a measurement. As a rough illustration (an exact binomial 95% confidence interval), 8 good results out of 10 tasks is statistically compatible with a true success rate anywhere from about 44% to 97%. A small eval set is therefore best used to **find failure types, compare two versions where one is clearly better, and decide where to be cautious**, not to publish a percentage. It is also a sample of *your tasks*: if your work changes, the set should change.

**Can AI score AI?** Evaluating many outputs by hand is slow, so people use a language model as a "judge." Zheng et al. (2023) examined this practice using the MT-Bench question set and Chatbot Arena votes. They reported that a strong model's judgments agreed with human preferences more than 80% of the time, about the level at which humans agree with each other, and also documented systematic biases:

- **Position bias:** favoring an answer because of the order in which it is shown;
- **Verbosity bias:** favoring longer answers;
- **Self-enhancement bias:** a model favoring answers like its own; and
- limited ability to grade reasoning and math.

For your own use, treat an AI judge as a **triage tool**, not a referee. Ask it to apply your rubric, randomize the order of answers, and **spot-check a sample against your own scoring**. Do not let a judge replace your reading of the cases that matter.

**Reading results.** Sort failures by type: *wrong facts, invented sources, ignored constraints, wrong tone, missed edge case, refused unnecessarily*. The type tells you what to do. If it is missing context, improve the brief (Chapter 3.2). If it is fabricated detail, move the task to *Verify first* (Chapter 3.1). If it fails on hard cases only, narrow the tool's role. If it fails on easy cases, change the tool or do the task yourself.

**Re-testing.** Add a date and tool name to each run, and re-run after a major model update or when you adopt a new tool. In Modules 4 and 5 you will return to your eval set to check for bias and to assemble your capstone.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** List the five steps for building a Personal Eval Set.
2. **Explain — Understand.** In two sentences, explain what criteria drift is and why it affects how you should write your rubric.
3. **Create — Apply.** Choose one task from your work and write its reference: a short list of what a good answer must contain and must avoid.
4. **Compute — Analyze.** An assistant produces good results on 9 of 10 of your tasks. Write two sentences on what this does and does not let you conclude.
5. **Judge — Evaluate.** You ask an AI judge to compare two answers, and it always prefers the one shown first. Name the bias, and describe two steps you would take to reduce its effect.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Collect tasks; write references before seeing outputs; score; record context; re-run and compare.
- **Exercise 2:** People refine their criteria as they see outputs, so the first rubric will be incomplete; revise it, record the change and re-score earlier items.
- **Exercise 3:** A strong reference states testable features (for example, "includes the deadline; cites no source not in the input").
- **Exercise 4:** It is a promising signal on those ten tasks, not a measured rate; the true rate could be well below 90%, and it says nothing about tasks you did not include.
- **Exercise 5:** Position bias. Randomize or swap the order and run both orders; spot-check judgments against your own.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (arXiv:2306.05685) — read the abstract and the section on biases | Peer-reviewed (NeurIPS 2023) · 10 min | The foundation for both the promise and the limits of AI judges |
| Optional | Shankar et al., "Who Validates the Validators?" (arXiv:2404.12272) — abstract and introduction | Peer-reviewed (UIST '24) · 10 min | Source of criteria drift |
| Optional | A short guide to writing evals from your AI provider's documentation | Company documentation (press tier) · 10 min | Practical templates; treat as advice, not evidence |
| Advanced | Hamel Husain, "Your AI Product Needs Evals" (hamel.dev) | Practitioner essay · 15 min | A working engineer's view on looking at data and building evals |

#### Quiz 3.4 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** When should you write the reference answer for an eval task?
- A. After seeing the AI's output, so you can match it
- B. Before seeing the AI's output
- C. Never; judge by feel
- D. Only for the hardest tasks

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Writing the reference afterwards lets the output shape your standard, which biases the score.
- **B — Correct.** A reference set in advance gives you a fair standard.
- **C — Incorrect.** Without a reference, scoring is inconsistent and cannot be repeated.
- **D — Incorrect.** Every task needs a standard, easy ones included.

</details>

**Q2. (Understand)** What does "criteria drift" mean?
- A. Models gradually forget their training
- B. People's own criteria for good output change as they review outputs
- C. Scores vary randomly between users
- D. Benchmarks become outdated

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** That is not what the term refers to.
- **B — Correct.** Seeing outputs leads people to notice new problems and revise what they want.
- **C — Incorrect.** Criteria drift concerns the evaluator's standards, not random variation.
- **D — Incorrect.** Outdated benchmarks are a different problem.

</details>

**Q3. (Apply)** Your first scoring round reveals a problem you had not thought to check (the AI keeps adding unrequested recommendations). What should you do?
- A. Ignore it, since it was not in the rubric
- B. Delete the tasks where it happened
- C. Add the criterion, note why, and re-score earlier items against the revised rubric
- D. Switch to a different tool without recording anything

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Ignoring a real problem makes the evaluation less useful.
- **B — Incorrect.** Removing failing cases inflates the results.
- **C — Correct.** Revising the rubric is expected; re-scoring keeps comparisons fair.
- **D — Incorrect.** Without a record, you cannot learn from the change.

</details>

**Q4. (Analyze)** A tool scores 9 of 10 on your eval set. Which conclusion is best supported?
- A. It is 90% accurate on all your work
- B. It performed well on these ten tasks; the plausible range for its true rate is wide, and it may fail on kinds of tasks you did not include
- C. It never makes mistakes
- D. The result is meaningless

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Ten tasks cannot establish a rate for all your work.
- **B — Correct.** The result is a signal for those tasks, with uncertainty and limited coverage.
- **C — Incorrect.** One failure already shows that mistakes occur.
- **D — Incorrect.** A small test is still informative, within its limits.

</details>

**Q5. (Evaluate)** Which practice best reduces the biases of an AI judge?
- A. Use only the longest answers
- B. Let the judge choose the order every time
- C. Use the same model that wrote the answers, so it understands them
- D. Randomize answer order, give the judge your rubric, and spot-check its decisions against your own scoring

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Judges may favor longer answers (verbosity bias), so this adds bias.
- **B — Incorrect.** A fixed order allows position bias to affect results.
- **C — Incorrect.** A model may favor answers like its own (self-enhancement bias).
- **D — Correct.** These steps address position bias and keep a human check in the loop.

</details>

#### Highly cited publications mentioned in this lesson

- Zheng, L., et al. (2023). Judging LLM-as-a-judge with MT-Bench and Chatbot Arena. *Advances in Neural Information Processing Systems, 36* (Datasets and Benchmarks). arXiv:2306.05685
- Shankar, S., Zamfirescu-Pereira, J. D., Hartmann, B., Parameswaran, A., & Arawjo, I. (2024). Who validates the validators? Aligning LLM-assisted evaluation of LLM outputs with human preferences. *Proceedings of UIST '24.* arXiv:2404.12272

---

### Chapter 3.5 — Protecting Your Expertise

**Time:** 55 min · **Bloom's levels:** Understand → Analyze → Evaluate

#### Introduction

AI that makes tasks easier raises an uncomfortable question: what happens to your own ability when the tool does the hard part? This chapter examines what research actually shows. The evidence is real but uneven, and much of it is early. The aim is not alarm, and not complacency, but a set of habits that let you gain the benefits without giving up the skills you may need most when the tool is wrong or unavailable.

#### Lesson

**Cognitive offloading.** People have always used external aids, such as notes, calculators and maps, to reduce mental effort. Risko and Gilbert (2016) call this *cognitive offloading*: the use of physical action to alter the information-processing requirements of a task. Offloading can be helpful, since it frees attention for other work. The same review points out that it also has costs: what you offload you may remember or practice less, and decisions about *when* to offload depend on beliefs about your own abilities that may be mistaken. The question is therefore not whether to offload, but **what to offload and what to keep**.

**What the evidence shows.** Three studies illustrate different strengths of evidence, and each has limits.

- **A controlled study in education.** Bastani et al. (2025) ran a field experiment with nearly a thousand high-school mathematics students in Turkey. Students who had unrestricted access to a general-purpose AI assistant did much better on practice problems, but when the assistant was removed, they performed worse than students who had never had it. A version of the tool designed as a tutor, with safeguards such as hints in place of full solutions, largely avoided the loss. *Strength:* randomized design. *Limits:* one subject, one age group, a limited time span.
- **An observational study in medicine.** Budzyń et al. (2025) examined colonoscopies at four endoscopy centers in Poland that had introduced AI-assisted polyp detection. Among experienced endoscopists, the adenoma detection rate in procedures done *without* AI fell from 28.4% before AI exposure to 22.4% afterwards, a drop of 6 percentage points. *Strength:* real clinical practice. *Limits:* it was an observational study, so other changes over time could contribute, and it does not show that AI-assisted colonoscopy is worse overall. The finding is a warning signal, not a settled proof of deskilling. Other studies have examined AI assistance during procedures and found benefits when the tool is in use; whether skill erodes without it remains an open research question.
- **A self-report survey.** Lee et al. (2025) surveyed 319 knowledge workers who shared 936 first-hand examples of using generative AI at work. Workers who had more confidence in the AI reported using less critical thinking; those with more confidence in their own abilities reported more. The workers described critical thinking shifting from doing the task to verifying, integrating and overseeing the AI's output. *Strength:* breadth across occupations. *Limits:* self-reported, with no measure of actual performance.

Reading these together using the evidence tiers: they point in the same direction, but the evidence is early, varies in rigor and does not yet show how large or lasting any skill loss is. That is a sound reason for habits that are cheap to adopt now, not a reason to panic.

**Why it happens.** The mechanisms are plausible. Practice builds skill, and practice is what offloading removes. Fluent AI answers also invite acceptance without checking (Module 1: fluency is not accuracy), and having an answer in front of you can make it harder to generate your own. Dell'Acqua et al. (2026) saw the cost of unexamined reliance: on a task outside AI's strengths, consultants who used AI were less likely to be correct.

**Habits that protect expertise.** Choose the ones that fit your field.

1. **Attempt first.** On tasks in the skills you want to keep, make your own attempt (even a rough outline or estimate) before asking the AI. Then compare.
2. **Ask for hints, not answers.** When learning, ask for questions, hints or feedback on your work instead of a full solution. The tutor version in the Bastani study worked in this way.
3. **Explain it back.** Before using an AI-produced analysis or draft, explain in your own words why it is right. If you cannot, you are not supervising it (Chapter 3.1).
4. **Verify actively.** Check at least a sample of claims against sources, and make your checks specific: numbers, names, citations and the logic of key steps.
5. **Keep a no-AI practice block.** Regularly do part of your core work unaided, for example a weekly analysis or first draft, and notice what is harder than it used to be.
6. **Track your skills.** Keep a short list of the five skills your role most depends on. Every month, mark each as *practiced unaided*, *practiced with AI* or *not practiced*. Anything repeatedly in the third group deserves attention.
7. **Use AI to extend, not replace.** Ask for counterarguments, edge cases or critique of your own work, which keeps your reasoning active.

**Beyond individuals.** For teams and educators, the same principle applies to training: new staff who never practice the basics cannot supervise the tools that do them. Module 4 returns to this at organizational and social scale.

**A caution about this chapter's evidence.** The studies above are recent and few. Treat the numbers as illustrations of what is *possible*, and watch for new work, including studies that find no loss or find gains in skill when tools are designed for learning.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** Define cognitive offloading and give one helpful and one risky example from your life.
2. **Summarize — Understand.** In two sentences each, state the main finding and one limit of (a) the Bastani et al. study and (b) the Budzyń et al. study.
3. **Compare — Analyze.** Rank the three studies in the lesson by strength of evidence for the claim "AI use causes skill loss." Explain your ranking.
4. **Plan — Apply.** Choose one habit from the list and write a specific plan: when, for which task, and how you will know it is working.
5. **Evaluate — Evaluate.** A manager says, "Skills don't matter now that we have AI." Using this chapter and the BCG experiment, write a four-sentence reply.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Using physical action or external tools to reduce the mental demands of a task; examples vary (a calendar for appointments is helpful; relying on a navigation app so that you never learn your city may be a risk).
- **Exercise 2:** (a) Unrestricted access helped practice but harmed later unaided performance; a tutor-style design avoided most of the harm; limit: one subject and a limited time span. (b) Detection rates without AI were lower after AI exposure (28.4% to 22.4%); limit: observational, so it cannot prove cause.
- **Exercise 3:** Bastani (randomized experiment) is strongest for causal claims; Budzyń (observational, real practice) is suggestive; Lee et al. (self-report) is weakest for showing actual skill loss.
- **Exercise 4:** A good plan is specific, short and testable (for example, "Every Monday I draft the weekly summary unaided, then compare it with the AI's draft").
- **Exercise 5:** A strong reply notes that the BCG experiment showed AI users doing worse on a task outside the frontier, that you need skill to judge outputs, and that evidence on deskilling is early but suggestive.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Bastani et al., "Generative AI without guardrails can harm learning," *PNAS* (2025) — abstract and Figure 1 | Peer-reviewed · 10 min | Controlled evidence with a tutor-design comparison |
| Optional | Lee et al., CHI '25 — abstract and findings | Peer-reviewed conference paper · 10 min | Knowledge workers' own account of critical thinking with AI |
| Optional | Budzyń et al., *The Lancet Gastroenterology & Hepatology* (2025) — abstract | Peer-reviewed · 5 min | A clinical warning signal and its limits |
| Advanced | Risko & Gilbert, "Cognitive Offloading," *Trends in Cognitive Sciences* (2016) | Peer-reviewed review · 20 min | The theoretical framework for deciding what to offload |

#### Quiz 3.5 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What is cognitive offloading?
- A. Forgetting information on purpose
- B. Using external tools or actions to reduce the mental demands of a task
- C. Training an AI model
- D. Working without any tools

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Offloading is about using aids, not forgetting.
- **B — Correct.** Notes, calculators and AI assistants are all examples.
- **C — Incorrect.** This is about human cognition, not model training.
- **D — Incorrect.** It is the opposite: relying on tools.

</details>

**Q2. (Understand)** In the Bastani et al. study, what happened when students lost access to an unrestricted AI assistant?
- A. They performed better than students who never had it
- B. They performed the same as everyone
- C. They performed worse than students who never had access
- D. They refused to take the test

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Practice performance was higher with the tool, but unaided performance later was lower.
- **B — Incorrect.** There was a difference between the groups.
- **C — Correct.** Without the tool, students who had used it unrestrictedly performed worse; the tutor-style version largely avoided this.
- **D — Incorrect.** Nothing in the study reports this.

</details>

**Q3. (Analyze)** Why is the Budzyń et al. result described as a warning signal and not as proof of deskilling?
- A. It was a randomized trial with a large sample
- B. It concerns an unrelated field
- C. It was observational, so other changes over time could contribute to the drop, and it does not show AI-assisted procedures are worse overall
- D. It found no change in detection rates

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** The study was observational, not a randomized trial.
- **B — Incorrect.** It addresses a clinical skill directly.
- **C — Correct.** Observational designs cannot rule out other explanations; the finding concerns unaided performance only.
- **D — Incorrect.** It reported a drop from 28.4% to 22.4%.

</details>

**Q4. (Apply)** Which action best follows the "attempt first" habit?
- A. Ask the AI to write the full analysis, then edit
- B. Make a rough estimate or outline yourself, then ask the AI, and compare the two
- C. Skip the task
- D. Ask the AI to explain why you should not do the work

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** This skips your own attempt, so the practice is lost.
- **B — Correct.** Your own attempt keeps the skill active and gives you a basis to judge the AI's output.
- **C — Incorrect.** Skipping the task defeats the purpose.
- **D — Incorrect.** This does not build or keep skill.

</details>

**Q5. (Evaluate)** Which statement about the evidence on AI and skill loss is most accurate?
- A. It is conclusive that AI always weakens skills
- B. It is conclusive that AI never affects skills
- C. It is irrelevant to professionals
- D. It is early and uneven: several studies suggest risks, particularly when tools replace practice, but effects, sizes and durations are not yet well established

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The studies do not establish an always-true claim.
- **B — Incorrect.** Several studies report harms under some conditions.
- **C — Incorrect.** Professionals face the choice of what to offload.
- **D — Correct.** The evidence varies in design and strength, which supports low-cost protective habits rather than a firm verdict.

</details>

#### Highly cited publications mentioned in this lesson

- Risko, E. F., & Gilbert, S. J. (2016). Cognitive offloading. *Trends in Cognitive Sciences, 20*(9), 676–688. https://doi.org/10.1016/j.tics.2016.07.002
- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences.*
- Budzyń, K., et al. (2025). Endoscopist deskilling risk after exposure to artificial intelligence in colonoscopy: A multicentre, observational study. *The Lancet Gastroenterology & Hepatology.*
- Lee, H.-P., et al. (2025). The impact of generative AI on critical thinking: Self-reported reductions in cognitive effort and confidence effects from a survey of knowledge workers. *Proceedings of CHI '25.* https://doi.org/10.1145/3706598.3713778
- Dell'Acqua, F., et al. (2026). Navigating the jagged technological frontier. *Organization Science.* https://doi.org/10.1287/orsc.2025.21838

---

## Section 3 — Apply and Reflect

**Time:** 145 minutes · Activity 1 (55 min) · Activity 2 (50 min) · SEATS practice (10 min) · cautions (3 min) · Field Journal Entry 6 (10 min) · charter draft (12 min) · key takeaways (5 min)

### Activity 1: The Delegation Drill (55 minutes)

You will practice the full cycle of delegation on a **low-stakes** task: sort, brief, run, check and reflect. Choose a task you actually do (for example, preparing a meeting summary, organizing notes, drafting a short explainer or comparing options), using only information you are allowed to share with the tool.

**Steps**

1. **Sort (5 min).** Apply the five questions of Chapter 3.1. Record the zone. Choose a task in *Delegate* or *Collaborate*; do not use a *Keep human* task.
2. **Predict (3 min).** Before running, write what you expect to be wrong or missing.
3. **Brief (10 min).** Write a six-part brief (Chapter 3.2).
4. **Run (10 min).** Run the brief. Then run a second version that changes one element and compare them.
5. **Check (15 min).** Check the output against your definition of done. Verify at least five specific claims, numbers or names against a source or your own knowledge.
6. **Own attempt (optional, 5 min).** For one part, do your own version without the tool and compare.
7. **Reflect (7 min).** Complete the oversight log below.

**Oversight log**

| Item | Your notes |
|---|---|
| Task and zone | |
| The brief (paste) | |
| What I predicted would go wrong | |
| Version 1 result vs version 2 result | |
| Claims checked (at least 5): source and result | |
| Errors, omissions or invented details found | |
| What I changed before using it | |
| Time with AI vs my estimate of time without | |
| Would I delegate this again? Under what conditions? | |
| **If this were an agent:** what scope, permission limit and checkpoint would I set? | |

**Completion criteria:** all rows completed; at least five verified claims; one comparison between two versions; a statement of the tool used and the information shared (with identifiers removed).

### Activity 2: Personal Eval Set v1 (50 minutes)

Build the first version of your Personal Eval Set and score one tool on it.

**Steps**

1. **Collect (10 min).** Choose 6 real tasks from your work or study, including at least two hard or unusual cases. Remove confidential details.
2. **Reference (10 min).** For each task, write what a good answer must contain and must avoid, *before* running anything.
3. **Run (10 min).** Run each task with one tool, using a consistent brief format. Save the outputs.
4. **Score (10 min).** Score each output 0, 1 or 2. Note the failure type for any score below 2.
5. **Revise and re-score (5 min).** If you noticed a new criterion (criteria drift), add it, write why, and re-score affected items.
6. **Summarize (5 min).** Write a 100-word summary: where the tool helped, where it failed, and what you would do differently.

| # | Task (short description) | Difficulty | Reference: must contain / must avoid | Score (0–2) | Failure type | Notes |
|---|---|---|---|---|---|---|
| 1 | | easy | | | | |
| 2 | | typical | | | | |
| 3 | | typical | | | | |
| 4 | | typical | | | | |
| 5 | | hard | | | | |
| 6 | | hard | | | | |

**Also record:** tool and version (if shown), date, brief format, scorer, and any changes to the rubric.

**Completion criteria:** six tasks with references written before running; scores and failure types for each; one rubric revision, or a sentence explaining why none was needed; the summary. Keep this table: you will re-run it in Modules 4 and 5.

### Critical thinking in practice: SEATS (10 minutes)

In working with AI, the **Test** step is where you act: you check the output rather than trust it. Before using any AI-generated content in consequential work, ask: *What exactly have I checked, and what have I not?*

**Worked example.** An AI assistant summarizes a contract and says: *"The vendor is liable for all delays."*

| Step | Question | Applied to this claim |
|---|---|---|
| **Source** | Where does it come from? | A model's summary of text you pasted; it may have missed or altered the clause |
| **Evidence** | How strong is the support? | Unknown until you see the clause itself |
| **Alternatives** | What else could explain it? | The contract may limit liability, define exceptions or cap damages |
| **Test** | Can I check it? | Open the liability clause and read it; ask the AI to quote the exact wording and verify the quote in the document |
| **Stakes** | What if it is wrong? | High if you rely on it in negotiation |

**Conclusion:** treat the summary as a lead; do not rely on it until you have read the clause.

**Your turn.** Choose one claim from your Delegation Drill output and write the five-row SEATS table in your oversight notes. State in one sentence what you would still need before relying on it.

### Before you move on: practical cautions

- **Best practice:** Write the definition of done before you run a task, and check against it.
- **Common pitfall:** Judging a tool on a single try. Wording and format can change results a great deal (Chapter 3.2).
- **Limitation:** A small eval set gives signals about failure types, not reliable rates.
- **Assumption to check:** "If the AI sounds sure, it is right." Fluency and confidence are not evidence.
- **Caution on agents:** Never give an agent more access than the task needs. Do not combine private data, untrusted content and external communication.

**Takeaway:** You are responsible for what you delegate; test before you trust.

### Personal AI Use Charter — first draft (12 minutes)

Using your zones, delegation log and eval results, draft the first version of your charter. It will be revised in Modules 4 and 5. Write one or two sentences for each:

| Zone | Draft entry |
|---|---|
| **Delegate:** tasks I let AI do (with spot-checks) | |
| **Collaborate:** tasks where I work with AI and decide | |
| **Verify first:** tasks where I use AI output only after checking | |
| **Keep human:** tasks and skills I will not hand over | |
| **Information rule:** what I will and will not put into AI tools | |
| **One protective habit** from Chapter 3.5 | |

### Field Journal Entry 6 — What I learned about working with AI (150–250 words)

1. Compare this entry with Entry 5. What has changed in how you decide whether to use AI?
2. What did your oversight log or eval set reveal that surprised you?
3. Which skill do you most want to protect, and what will you do about it this month?
4. What is one thing you will do differently next week?

### Key takeaways

- Choose how to work with AI: **automation, augmentation or agency**. Delegation, description, discernment and diligence are skills of the *person*.
- Sort tasks by **stakes, verifiability, your expertise, confidentiality and learning**. The same task may sit in different zones for different people.
- A good brief states **goal, context, audience, constraints, format and definition of done**. One attempt is weak evidence, so vary and record.
- With agents, define **scope, permissions and checkpoints**. Avoid the **lethal trifecta**: private data, untrusted content and external communication.
- **Test on your own tasks.** Expect criteria to drift, treat small samples as signals, and spot-check AI judges.
- Evidence on **skill loss** is early but suggestive. Build habits: attempt first, ask for hints, explain back, verify, practice unaided.

### What you submit to open Module 4

| Requirement | Detail |
|---|---|
| Chapter quizzes | Pass all five (80% or higher; retakes allowed) |
| Activities | Submit Activity 1 (oversight log) and Activity 2 (Personal Eval Set v1) |
| Charter | Submit the first draft of your Personal AI Use Charter |
| Field Journal | Submit Entries 5 and 6 |

---

