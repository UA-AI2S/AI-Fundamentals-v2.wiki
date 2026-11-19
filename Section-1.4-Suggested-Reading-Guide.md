## Section 4 — Suggested Reading Guide

**Time:** 40 minutes · Use this section in four moments: when you start the module (5 min), before each chapter quiz (15 min in total), before the activities (5 min) and when you want to go further (15 min).

This guide does not add new content. It tells you what to read, watch and review, in what order, to prepare for the quizzes and activities. The *Start here* resources are already included in the chapter time budgets.

### Part A. Study map (5 minutes, at the start of the module)

| Chapter | What you should be able to explain | *Start here* resource | Quiz focus |
|---|---|---|---|
| 1.1 From Rules to Learning | Why learning from examples replaced hand-written rules; what a foundation model is; why data shapes a model's blind spots | Elements of AI, Chapter 1 | Defining machine learning and foundation models; spotting a shortcut in training data; bias from data |
| 1.2 How a Language Model Writes | Tokens, attention, next-token prediction, pretraining vs. post-training vs. inference; why answers vary; knowledge cutoff | 3Blue1Brown, *Large Language Models explained briefly* | The generation loop; why outputs differ between runs; what a model can and cannot know |
| 1.3 Fluent Is Not the Same as True | What a hallucination is; where errors cluster; why models guess; what search helps and does not fix; how to verify a citation | IBM Technology, *Why Large Language Models Hallucinate* | Choosing the riskiest request; the "exam" explanation; the right way to verify |
| 1.4 Beyond Chat | Multimodal vs. reasoning vs. tool-using vs. agentic systems; why more autonomy needs more oversight | IBM Technology, *What are AI Agents?* | Matching terms to descriptions; when a tool is required; compounding errors |
| 1.5 The Jagged Frontier | Uneven capability; what the consultant study found inside and outside the frontier; who gains most; why to test on your own tasks | Mollick, *Centaurs and Cyborgs on the Jagged Frontier* | The study's findings; recognizing jaggedness; how to test reliability |

### Part B. Quiz-readiness checklist (15 minutes, before each quiz)

Before each quiz, read the chapter's bold terms and the *Self-check notes*, then see whether you can answer "yes" to every line without looking.

**Chapter 1.1**
- ☐ I can state the difference between rule-based AI and machine learning in one sentence each.
- ☐ I can explain why a model trained on photos with a shared background may fail on new backgrounds.
- ☐ I can define *foundation model* and name one benefit and one risk of building many tools on the same model.

**Chapter 1.2**
- ☐ I can describe the loop a language model follows to write a response.
- ☐ I can explain why the same prompt can give different answers.
- ☐ I can say what pretraining, post-training and inference each contribute, and what a *knowledge cutoff* is.

**Chapter 1.3**
- ☐ I can list five situations in which hallucinations are most likely.
- ☐ I can explain the "exam with no credit for blank answers" idea.
- ☐ I can describe three steps for checking a citation, and say why asking the same AI to confirm it is not enough.

**Chapter 1.4**
- ☐ I can distinguish multimodal, reasoning, tool-using and agentic systems.
- ☐ I can explain why an agent that sends, deletes or pays needs human approval.
- ☐ I can name a task that needs a tool and one that does not.

**Chapter 1.5**
- ☐ I can explain the jagged frontier with one example of an easy task AI fails and one hard task it does well.
- ☐ I can summarize the consultant study's two main findings.
- ☐ I can explain why public benchmarks and company announcements are weaker evidence than my own tests.

**Quiz tips.** Read all four choices before answering. If two choices look correct, ask which one the lesson actually states. Use the *Answer and feedback* panel after each attempt: the explanations for wrong choices are often the most useful part.

### Part C. Preparing for the activities (5 minutes)

| Before… | Re-read | Prepare |
|---|---|---|
| **Activity 1: Predict the Failure** | Chapter 1.2 (tokens, sampling), Chapter 1.3 (where errors cluster) and the SEATS table in the Course Guide | Choose your AI tool; open a fresh chat for every task; have a calculator and Google Scholar ready; pick a short passage you are free to share |
| **Activity 2: Map Your Frontier** | Chapter 1.5 (the jagged frontier, centaurs and cyborgs) | List the work you actually do in a typical week; keep it to tasks you know well enough to judge the answer |
| **Field Journal Entry 2** | Your Entry 1 and your Activity 1 reflections | Look for one belief that changed |

### Part D. Go further: choose your path (15 minutes)

Pick **one** path. None is required.

**Applied path (for decision-makers and practitioners)**
1. [Inside the AI Index: 12 Takeaways from the 2026 Report](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report) — Stanford HAI (skim, 8 min)
2. [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic (the opening sections, 7 min)

**Technical path (for those who want the mechanism)**
1. Lee & Trott, [Large language models, explained with a minimum of math and jargon](https://www.understandingai.org/p/large-language-models-explained-with) (the sections on word vectors and the transformer, 10 min)
2. The abstract and Figure 2 of Ouyang et al. (2022), [*Training language models to follow instructions with human feedback*](https://arxiv.org/pdf/2203.02155) (5 min)

**If you have only 15 minutes before a deadline:** reread the *Key takeaways* above, the Part B checklist for the chapter you found hardest, and the SEATS table in the Course Guide.

### Key terms from this module

| Term | Meaning |
|---|---|
| Machine learning | Learning patterns from examples instead of following hand-written rules |
| Neural network / deep learning | A model of connected numerical units; deep learning uses many layers |
| Foundation model | A large model trained on broad data and adaptable to many tasks |
| Token | The unit of text a language model reads and writes |
| Attention / transformer | The mechanism, and the architecture built on it, that lets a model weigh relationships among tokens |
| Pretraining / post-training / inference | Learning from a huge text collection / learning to follow instructions / generating an answer when you use the model |
| Knowledge cutoff / context window | When the model's training data ends / how much text it can consider at once |
| Hallucination | Fluent, plausible output that is false or unsupported |
| Retrieval-augmented generation | Giving a model retrieved documents to base its answer on |
| Multimodal / reasoning model / agent | Works with several data types / spends extra computation on steps / plans and acts using tools |
| Jagged frontier | The uneven boundary between tasks AI does well and tasks it does poorly |
| SEATS check | Source, Evidence, Alternatives, Test, Stakes |

***

Created: 11/04/2026 (C. Lizárraga) <br>
Updated: 11/19/2026 (C. Lizárraga)

---

