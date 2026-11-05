# Module 1 — How Modern AI Works

> **Guiding question:** What kind of thing is this?
> **Time:** about 8 hours (480 minutes) · **Bloom's focus:** Remember → Understand
> **File:** Part 1 of 2 — Section 1 (Overview) and Section 2, Chapters 1.1–1.3. Part 2 (`Module_1_How_Modern_AI_Works_Part_2.md`) contains Chapters 1.4–1.5 and Sections 3 and 4.
> **Part of:** *AI Fundamentals: Using AI with Judgment* (see the Course Guide)

---

## Section 1 — Overview

### Introduction

You have probably asked an AI assistant a question and received a fast, confident, well-written answer. How was that answer produced? Was it looked up, worked out, or made up? Professionals who rely on AI at work and students who use it for study face the same practical problem: the tool is useful, but its fluency hides how it works and where it fails.

This module gives you a working mental model of modern AI. You will trace where it came from, see how a large language model writes one piece of text at a time, learn why fluent output can be false, sort today's systems into families (multimodal, reasoning, tool-using and agentic), and learn why AI ability is so uneven across tasks. You will finish by testing your mental model against your own AI tool and your own work.

This module also introduces the **SEATS check**, the critical-thinking routine you will use throughout the course (see the Course Guide, section 6).

### Topics covered

1. From rules to learning: rule-based AI, machine learning, deep learning and foundation models
2. How a language model writes: tokens, attention, prediction, pretraining and post-training
3. Why fluent is not the same as true: hallucination, its causes and how to check for it
4. Beyond chat: multimodal, reasoning and tool-using (agentic) AI
5. The jagged frontier: why AI is excellent at some hard tasks and unreliable at some easy ones

### Learning objectives

By the end of this module, you will be able to:

| # | Objective | Bloom's level |
|---|---|---|
| 1 | **Describe** the progression from rule-based AI to machine learning, deep learning and foundation models | Remember, Understand |
| 2 | **Explain** in plain language how a large language model is trained and how it generates text | Understand |
| 3 | **Explain** why fluent output is not evidence of accuracy, and name the situations where errors are most likely | Understand |
| 4 | **Distinguish** chat, multimodal, reasoning and tool-using AI systems by what they can do and what they require you to supervise | Understand |
| 5 | **Predict and test** where an AI tool succeeds or fails on tasks from your own studies or work | Apply |
| 6 | **Use** the SEATS check to decide whether to trust an AI output | Apply |

### How the 8 hours are spent

| ✓ | Step | Time |
|---|---|---|
| ☐ | **Section 1:** watch the module introduction video (3 min), download the SEATS reference card, skim this overview and write **Field Journal Entry 1** | 20 min |
| ☐ | **Section 2:** Chapter 1.1 — From Rules to Learning | 60 min |
| ☐ | Chapter 1.2 — How a Language Model Writes | 60 min |
| ☐ | Chapter 1.3 — Fluent Is Not the Same as True | 60 min |
| ☐ | Chapter 1.4 — Beyond Chat: Seeing, Reasoning, Acting | 60 min |
| ☐ | Chapter 1.5 — The Jagged Frontier | 60 min |
| ☐ | **Section 3:** Activity 1 (Predict the Failure), Activity 2 (Map Your Frontier), SEATS practice, **Field Journal Entry 2** | 120 min |
| ☐ | **Section 4:** use the Suggested Reading Guide before the quizzes and activities | 40 min |
| | **Total** | **480 min** |

**How each chapter's 60 minutes are spent.** Introduction and lesson, 15 min · the *Start here* resource, 12 min · five exercises, 22 min · quiz, 8 min · skimming the publication list, 3 min. Plan study blocks of 20–30 minutes (lesson; exercises; quiz) so that you can stop at natural points.

**Suggested pacing.** Most participants will finish a module in about two weeks at 4 hours per week. Use the catch-up slot in the course calendar if you fall behind.

### Field Journal Entry 1 — Your starting point (150–250 words)

1. Which AI tools do you use, for what, and how often? How much do you trust them, from 1 (not at all) to 5 (completely), and why?
2. Describe one time AI helped you and one time it misled you or let you down.
3. Rate yourself from 1 (never) to 5 (always) on each SEATS step: before trusting an AI answer, how often do you check its **S**ource, its **E**vidence, possible **A**lternatives, whether you can **T**est it, and the **S**takes if it is wrong? You will re-rate yourself in Entry 10.

---

## Section 2 — Foundational Concepts

### Chapter 1.1 — From Rules to Learning

**Time:** 60 min · **Bloom's levels:** Remember → Understand → Apply

#### Introduction

How would you write a set of rules that recognizes a cat in any photograph, from any angle, in any light? Try it for a minute and you will discover why AI changed direction. This chapter traces how AI moved from rules written by people to systems that learn from examples, and why that shift explains both the power and the blind spots of today's tools.

#### Lesson

**A field with a long history.** The term "artificial intelligence" dates to a 1956 summer workshop at Dartmouth College, where researchers proposed that every feature of learning or intelligence could in principle be described precisely enough for a machine to simulate it. For the following decades, the field pursued two broad strategies: writing down knowledge by hand, and letting machines learn it from data. Understanding the contrast between these two strategies is the key to understanding today's tools.

**Rule-based AI.** Much early AI research meant writing explicit rules: *if* the patient has symptom A and symptom B, *then* suggest diagnosis C. These "expert systems," which flourished in the 1970s and 1980s, worked well in narrow, tidy problems such as configuring computer orders or advising on a specific class of infections. They also have real strengths: their reasoning can be inspected line by line, and they behave predictably inside the territory their authors anticipated.

They broke down in the messy real world, where there are too many exceptions to write down. Think again about the cat photograph. A cat can be curled up or leaping, white or tabby, half hidden behind a sofa, photographed at dusk. No team can list rules for every possibility, and each new exception requires a new rule that may conflict with the old ones. Rule-based systems are brittle: they perform well inside the cases their authors imagined and fail abruptly outside them.

**Machine learning.** Machine learning reverses the approach. Instead of writing rules, people collect many **examples** (training data), often with **labels** ("cat" or "not cat"). An algorithm then adjusts a model's internal numbers, called **parameters**, until its predictions match the labels as closely as possible. A spam filter, for instance, learns which features of an email predict "spam" from millions of messages that people have already marked. The rules are never written down; they are learned. Three ingredients are always present: *data* to learn from, a *model* with adjustable parameters, and a *measure of error* that tells the algorithm how wrong it currently is.

**Deep learning.** **Neural networks** are models built from layers of simple connected units, loosely inspired by the brain. A key technique for training them, called backpropagation, works out how each connection should be adjusted to reduce error. It was popularized in the 1980s by Rumelhart, Hinton and Williams (1986). Networks with many layers ("deep" networks) can learn increasingly abstract features: in image recognition, early layers tend to respond to edges, middle layers to shapes, and later layers to whole objects (LeCun, Bengio & Hinton, 2015).

For years, deep networks were limited by the small size of datasets and the cost of computing. That changed around 2012. Krizhevsky, Sutskever and Hinton trained a deep convolutional network, with about 60 million parameters, on over a million labeled ImageNet photographs using graphics processors. It won the 2012 ImageNet competition with a top-5 error rate of 15.3%, compared with 26.2% for the second-best entry (Krizhevsky et al., 2012). The margin persuaded much of the field to adopt deep learning. In 2024, the Nobel Prize in Physics was awarded to John Hopfield and Geoffrey Hinton for foundational discoveries that enabled machine learning with artificial neural networks.

**Foundation models.** The most visible systems today are **foundation models**: very large models trained on broad data at scale and adaptable to a wide range of downstream tasks. Stanford researchers introduced the term in 2021 (Bommasani et al., 2021). Large language models, such as those behind popular chat assistants, are one kind. Foundation models bring a new trade-off. Because so many applications are built on the same few models, the report notes that the defects of a foundation model can be inherited by all the systems adapted from it. The same model that makes many tools possible also concentrates their shared weaknesses.

| | Rule-based AI | Machine learning |
|---|---|---|
| Where the knowledge comes from | People write the rules | The system learns patterns from examples |
| Strength | Transparent and predictable in narrow tasks | Handles messy, variable data |
| Weakness | Breaks on cases the rules did not foresee | Inherits gaps and biases in its data; harder to explain |
| Typical failure | Silence or a wrong rule on an unanticipated case | Confident error on an unfamiliar case |

**Why this matters to you.** Because modern AI learns from data, its strengths and its blind spots both come from that data. A system trained mostly on certain kinds of examples will do well on similar cases and worse on unusual ones. It may also learn a *shortcut*, a pattern that separates the training examples but is not what you intended (for example, learning that photos with wooden tables contain oranges). Keep this idea in mind: it returns in every module, from hallucinations (Chapter 1.3) to bias (Module 4).

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** List the four stages covered in this lesson in order (rule-based AI, machine learning, deep learning, foundation models) and give each a one-line definition.
2. **Explain — Understand.** In three sentences, explain to a colleague or classmate why a spam filter built only from hand-written rules would struggle, and how a learned filter avoids that problem.
3. **Try it — Apply.** Open [Teachable Machine](https://teachablemachine.withgoogle.com/) and train a two-class image model (for example, "hand open" vs. "hand closed") using your webcam or uploaded photos. Test it on a new example it has not seen.
4. **Probe it — Analyze.** Test your model on a tricky case: a different background, poor lighting or another person's hand. Did it still work? What does the result suggest the model actually learned?
5. **Judge — Evaluate.** A software vendor advertises that its AI "understands what is in your pictures." Based on exercises 3 and 4, is "understands" an accurate word? Write three or four sentences defending your view.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Rule-based AI follows rules written by people; machine learning learns patterns from examples; deep learning is machine learning with many-layered neural networks; foundation models are large models trained on broad data and adapted to many tasks.
- **Exercise 4:** Models often learn shortcuts, such as background or lighting, instead of the feature you intended. That is the "data shapes the model" idea in action.
- **Exercise 5:** A strong answer separates detecting patterns from understanding meaning, and uses your test results as evidence.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Elements of AI, Chapter 1: What is AI?](https://course.elementsofai.com/) — University of Helsinki and MinnaLearn | Free online course text · about 12 min for the opening sections | Clear, non-technical definitions; used widely by universities and governments in Europe |
| Optional | [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) — 3Blue1Brown | Video · 19 min | The best-known visual introduction to neural networks |
| Optional | [The Nobel Prize in Physics 2024](https://www.nobelprize.org/prizes/physics/2024/summary/) — Nobel Prize Outreach | Official prize page | How neural networks grew out of physics |
| Optional | [Glossary of Terms: Generative AI Basics](https://mitsloanedtech.mit.edu/ai/basics/glossary/) — MIT Sloan Teaching & Learning Technologies | University guide | Quick definitions of terms used in this module |

#### Quiz 1.1 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** Which statement best describes machine learning?
- A. People write detailed if–then rules that the computer follows
- B. A system learns patterns from examples instead of following hand-written rules
- C. A system copies answers from a database of verified facts
- D. A system guesses randomly until a person approves the answer

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** This describes rule-based AI, the approach machine learning replaced for messy tasks.
- **B — Correct.** Machine learning adjusts a model's parameters using training examples, so the "rules" are learned rather than written.
- **C — Incorrect.** Machine-learning models do not look answers up in a fact database; they generalize from patterns in data.
- **D — Incorrect.** Training is a systematic process of reducing errors on examples, not random guessing with human approval.

</details>

**Q2. (Understand)** Why did rule-based systems struggle with tasks such as recognizing cats in photographs?
- A. Early computers were too slow to run any rules
- B. They learned the wrong patterns from their training data
- C. The real world has too many variations and exceptions to capture in hand-written rules
- D. Rule-based systems required an internet connection

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Speed was not the main obstacle; rule-based systems ran well on narrow problems.
- **B — Incorrect.** Rule-based systems do not learn from training data; that is a feature of machine learning.
- **C — Correct.** Angles, lighting, breeds and backgrounds create endless variations that no one can list as rules, and rule-based systems fail abruptly outside the cases their authors imagined.
- **D — Incorrect.** Internet access has nothing to do with how rule-based systems work.

</details>

**Q3. (Understand)** What is a foundation model?
- A. A small model built for one narrow task, such as filtering spam
- B. The first AI program ever written
- C. A set of rules that every AI system must follow
- D. A large model trained on broad data at scale and adaptable to many different tasks

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Narrow, single-task models are the opposite of foundation models.
- **B — Incorrect.** The term describes a kind of modern model, not a historical first.
- **C — Incorrect.** Foundation models are learned from data, not defined by a rulebook.
- **D — Correct.** Foundation models are trained once at large scale and adapted to many uses; large language models are one example.

</details>

**Q4. (Apply)** You train an image model with 50 photos of apples, all on a white plate, and 50 photos of oranges, all on a wooden table. It labels a new photo of an apple on a wooden table as "orange." What is the most likely reason?
- A. The model learned the background instead of the fruit
- B. You used too many training photos
- C. Computers cannot tell colors apart
- D. The model is broken and must be deleted

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Because every orange appeared on wood, "wooden table" became a shortcut for "orange." Models learn whatever pattern best separates the examples, even an unintended one.
- **B — Incorrect.** More examples usually help; the problem is that the examples share a misleading feature.
- **C — Incorrect.** Image models detect color well; color was not the issue here.
- **D — Incorrect.** The model is working as trained. The fix is better, more varied training data.

</details>

**Q5. (Analyze)** A vendor claims: "Our AI is unbiased because no person wrote its rules." What is the best response?
- A. That is correct; bias only comes from people writing rules
- B. Learned systems absorb patterns, including biases, from their training data, so the absence of written rules does not guarantee fairness
- C. That is true for deep learning but not for other machine learning
- D. Bias is impossible in any computer system because computers use mathematics

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Bias can enter through data, labels and design choices, not only through written rules.
- **B — Correct.** A model reflects its training data; if the data contains gaps or historical bias, the model can reproduce it. Module 4 explores real cases.
- **C — Incorrect.** All learned systems, including deep learning, can absorb bias from their data.
- **D — Incorrect.** Mathematics applied to biased data produces biased results; being mathematical does not make a system neutral.

</details>

#### Highly cited publications mentioned in this lesson

- LeCun, Y., Bengio, Y., & Hinton, G. (2015). Deep learning. *Nature, 521*, 436–444. https://doi.org/10.1038/nature14539
- Rumelhart, D. E., Hinton, G. E., & Williams, R. J. (1986). Learning representations by back-propagating errors. *Nature, 323*, 533–536. https://doi.org/10.1038/323533a0
- Krizhevsky, A., Sutskever, I., & Hinton, G. E. (2012). ImageNet classification with deep convolutional neural networks. *Advances in Neural Information Processing Systems, 25.* https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks
- Bommasani, R., et al. (2021). On the opportunities and risks of foundation models. *arXiv:2108.07258.* https://arxiv.org/abs/2108.07258

---

### Chapter 1.2 — How a Language Model Writes

**Time:** 60 min · **Bloom's levels:** Remember → Understand → Apply

#### Introduction

Finish this sentence: "The capital of France is…" You answered instantly, without looking anything up. A large language model does something similar, billions of times over. This chapter explains what is happening inside an AI chat assistant when it writes, why the same question can get different answers, and what the assistant does and does not "know."

#### Lesson

**Tokens.** A language model does not read letters or whole words. It splits text into **tokens**, which are often a word or part of a word. "Unbelievable" might become "un," "believ" and "able." Everything the model reads and writes is a sequence of tokens. Common words are often one token; rare words, names and numbers are split into several. Tokens also explain why usage limits and costs for AI tools are measured in tokens rather than words, and why the model finds letter-level tasks surprisingly hard (Chapter 1.5).

**Attention and the transformer.** Modern language models use an architecture called the **transformer**, introduced in 2017 by researchers at Google (Vaswani et al., 2017). Its central mechanism, **attention**, lets the model weigh how strongly each token in the input relates to every other token when it processes a passage. In the sentence "The trophy did not fit in the suitcase because it was too big," attention helps the model connect "it" with "trophy" rather than "suitcase." Unlike earlier designs that read text strictly one word after another, transformers process all the tokens of a passage in parallel, which made it practical to train much larger models on much more text.

**Prediction, one token at a time.** At its core, a large language model (LLM) does one thing: given the text so far, it assigns a probability to every possible next token. It then picks one, adds it to the text and repeats. A whole essay is produced this way, one token after another. Because the choice is usually **sampled** from these probabilities rather than always taking the single most likely token, the same question can produce different wording, and sometimes different content, each time you ask. Many tools expose a setting called **temperature**: low values make the choices more predictable; high values spread the choice across more tokens, producing more varied and sometimes odder text.

**Pretraining.** The model learns these probabilities during **pretraining**, by reading an enormous collection of text, including books, websites and code, and repeatedly guessing the next token. Each wrong guess slightly adjusts its billions of parameters. GPT-3, described in 2020, had 175 billion parameters and showed that a single model could perform new tasks from a few examples placed in the prompt, a capacity called *in-context learning* (Brown et al., 2020). Over the course of pretraining, the model absorbs grammar, facts, writing styles and patterns of reasoning, because all of these help predict text. It does not store a tidy database of facts; its knowledge is spread across its parameters, which is why it can be fluent about a topic and still get details wrong.

**Post-training.** A pretrained model only continues text; asked a question, it may simply continue with more questions. **Post-training** turns it into an assistant. Developers show it examples of good answers to instructions (instruction tuning) and use human ratings of its responses to reward helpful, harmless answers, an approach often called reinforcement learning from human feedback. In a widely cited study, human evaluators preferred outputs from a 1.3-billion-parameter model tuned this way over outputs from the 175-billion-parameter GPT-3, although the tuned model was more than 100 times smaller (Ouyang et al., 2022). The lesson is that *how* a model is trained can matter as much as its size. Post-training shapes the assistant's tone and willingness to help, and, as you will see in Module 5, it can also make the assistant too eager to please.

**Training vs. inference.** Training happens before release and is very expensive. **Inference** is what happens every time you use the model. Two consequences follow:

- The model has a **knowledge cutoff**: it knows little or nothing about events after its training data ends, unless it is connected to a search tool.
- The model does not learn from your conversation in real time. It can use what you said earlier in the same chat, within its **context window** (the amount of text it can consider at once), but its parameters do not change. Some products add a separate "memory" feature that stores notes about you and inserts them into later prompts. That is a product feature layered on top of the model, not the model changing.

| Stage | What happens | Who does it | What it determines |
|---|---|---|---|
| Pretraining | Learns to predict the next token from a huge text collection | The developer, once, at great cost | Language ability, general knowledge, knowledge cutoff |
| Post-training | Learns from examples and human feedback to follow instructions | The developer | Tone, helpfulness, refusals, tendency to please |
| Inference | Generates tokens in response to your prompt | Runs every time you use it | The actual answer you see |

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** Define *token*, *attention*, *pretraining*, *post-training* and *inference* in one sentence each.
2. **Sequence — Understand.** Put these steps in order: the model picks a token; you type a prompt; the text is split into tokens; the model assigns probabilities to possible next tokens; the process repeats until the answer ends.
3. **Try it — Apply.** Open the [Transformer Explainer](https://poloclub.github.io/transformer-explainer/), type a short sentence and watch the next-token probabilities. Change the "temperature" setting and note what happens to the choices.
4. **Compare — Analyze.** Ask your own AI tool the same open question (for example, "Give me three tips for starting a new role or course") three times, each in a new chat. Which parts stayed the same, which changed, and why?
5. **Correct a claim — Evaluate.** A colleague says, "ChatGPT just looks everything up in its database." Write a three-sentence correction, and note when an assistant *might* actually be searching (for example, when a web-search tool is switched on).

<details>
<summary>Self-check notes</summary>

- **Exercise 2:** You type a prompt → the text is split into tokens → the model assigns probabilities to possible next tokens → the model picks a token → the process repeats.
- **Exercise 3:** Higher temperature spreads the choice across more tokens (more varied, sometimes odd text); lower temperature favors the most likely token (more predictable text).
- **Exercise 4:** Common patterns and advice tend to repeat; specific wording and examples vary because of sampling.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Large Language Models explained briefly](https://www.youtube.com/watch?v=LPZh9BOjkQs) — 3Blue1Brown | Video · 8 min | Made for a general-audience museum exhibit; clear visuals of next-token prediction |
| Optional | [How ChatGPT Works: A Non-Technical Primer](https://mitsloanedtech.mit.edu/ai/basics/how-chatgpt-works-a-non-technical-primer/) — MIT Sloan Teaching & Learning Technologies | University guide and video | A professor's plain-language walkthrough |
| Optional | Lee & Trott, [Large language models, explained with a minimum of math and jargon](https://www.understandingai.org/p/large-language-models-explained-with) | Long-form explainer · 2023 | Co-written by a journalist and a cognitive scientist; read the sections on word vectors and training |
| Optional | [Transformer Explainer](https://poloclub.github.io/transformer-explainer/) — Georgia Tech | Interactive demo | See next-token probabilities live |
| Advanced | [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) — Andrej Karpathy | Video · 60 min | A deeper tour of training and fine-tuning |

#### Quiz 1.2 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What is a token?
- A. A password that unlocks an AI tool
- B. A single complete sentence
- C. A unit of text, often a word or part of a word, that a language model reads and writes
- D. A fact stored in the model's database

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** In this context, "token" has nothing to do with security or access.
- **B — Incorrect.** Sentences are made of many tokens.
- **C — Correct.** Models split text into tokens and generate text one token at a time.
- **D — Incorrect.** Language models do not store facts as separate database entries; knowledge is spread across parameters.

</details>

**Q2. (Understand)** At its core, how does a large language model generate a response?
- A. It repeatedly predicts a likely next token based on the text so far
- B. It searches the internet for the best answer every time
- C. It retrieves a pre-written answer that matches your question
- D. It applies a built-in set of logical rules

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Generation is a loop of next-token prediction, repeated until the response ends.
- **B — Incorrect.** Some assistants can use a search tool, but the underlying model generates text by prediction, with or without search.
- **C — Incorrect.** Responses are generated fresh each time, which is why they vary.
- **D — Incorrect.** Language models learn statistical patterns; they do not follow hand-written logical rules.

</details>

**Q3. (Understand)** What is the main purpose of post-training?
- A. To erase everything the model learned in pretraining
- B. To teach the model the alphabet
- C. To connect the model to the internet
- D. To turn a text-predicting base model into a helpful assistant that follows instructions, using examples and human feedback

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Post-training builds on pretraining; it does not erase it.
- **B — Incorrect.** The model learns language patterns during pretraining.
- **C — Incorrect.** Internet access comes from separate tools, not from post-training.
- **D — Correct.** Instruction tuning and human feedback shape the model into an assistant, including its tone and helpfulness.

</details>

**Q4. (Apply)** You ask the same question three times in new chats and get three differently worded answers. What is the best explanation?
- A. The model is broken
- B. Generation samples from probabilities, so outputs naturally vary
- C. The model learned new information between your questions
- D. Someone at the company edited the answers

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Variation is normal behavior, not a malfunction.
- **B — Correct.** Because each next token is sampled from a probability distribution, different runs can take different paths.
- **C — Incorrect.** The model's parameters do not change while you use it.
- **D — Incorrect.** Responses are generated automatically; no one edits them in real time.

</details>

**Q5. (Analyze)** A model whose training data ends in early 2025 confidently describes an event from last week. Its web-search tool is turned off. What is most likely happening?
- A. It learned about the event from other users' conversations
- B. It quietly connected to a news database
- C. It is generating plausible-sounding text about something outside its training data, so the details may be invented
- D. It must be correct, because it sounds confident

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Models do not update their knowledge from conversations in real time.
- **B — Incorrect.** With search turned off, the model has no access to current news.
- **C — Correct.** Without the event in its training data or a search tool, the model can only produce text that fits the pattern of a news report. Check a reliable source.
- **D — Incorrect.** Confidence is a feature of fluent text, not evidence of accuracy (Chapter 1.3).

</details>

#### Highly cited publications mentioned in this lesson

- Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems, 30.* https://papers.neurips.cc/paper/7181-attention-is-all-you-need
- Brown, T. B., et al. (2020). Language models are few-shot learners. *Advances in Neural Information Processing Systems, 33.* https://papers.neurips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html
- Ouyang, L., et al. (2022). Training language models to follow instructions with human feedback. *Advances in Neural Information Processing Systems, 35.* https://arxiv.org/abs/2203.02155

---

### Chapter 1.3 — Fluent Is Not the Same as True

**Time:** 60 min · **Bloom's levels:** Understand → Apply → Evaluate

#### Introduction

Ask an AI tool for three academic sources on a narrow topic in your field. The answer will probably look perfect: authors, titles, journals, years. Are the sources real? This chapter explains why AI can produce confident, well-formatted errors, where they are most likely, and how to check. It is the most practical chapter in the module, because it changes what you do the next time an AI gives you an answer you plan to rely on.

#### Lesson

**What a hallucination is.** A **hallucination** is fluent, plausible output that is false or unsupported: an invented statistic, a quotation no one said, a book that does not exist, or a real article credited to the wrong authors. Researchers distinguish two broad kinds. In an *intrinsic* hallucination, the output contradicts the source material the model was given, for example a summary that reverses a finding in the document you pasted. In an *extrinsic* hallucination, the output adds content that cannot be verified from the source or from reality, for example an invented reference (Ji et al., 2023). Surveys of the field propose finer taxonomies, but the practical point is the same: the false text looks like the true text (Huang et al., 2025).

Hallucinations have had real professional consequences. In 2023, two New York lawyers were sanctioned by a federal judge after filing a court brief that cited cases generated by a chatbot; the cases did not exist, and the lawyers had not checked them (*Mata v. Avianca*, S.D.N.Y., 2023). The lesson is not that AI should never be used. It is that a professional remains responsible for what they submit.

**Where errors are most likely.** Hallucinations are most common with:

- **rare or very specific facts**, such as a minor historical figure or a detail from a small study;
- **citations and quotations**, where exact names, titles, page numbers and identifiers matter;
- **numbers and calculations**, especially multi-step arithmetic done without a calculator tool;
- **recent events**, after the model's knowledge cutoff;
- **requests that presuppose something false** (for example, asking for a quotation from a book that was never written), because a cooperative assistant may play along.

**Why models produce them.** Two explanations help.

First, recall from Chapter 1.2 that a language model is trained to produce plausible continuations of text, not to verify claims. For facts it has seen only rarely, there may be nothing in its parameters to distinguish a correct detail from a plausible-looking wrong one. Kalai and colleagues (2025) argue that hallucinations in pretrained models "originate simply as errors in binary classification": if incorrect statements cannot be told apart from facts, errors arise through ordinary statistical pressure.

Second, those authors argue that hallucinations *persist* because of how models are evaluated. Think of a multiple-choice exam that gives no credit for "I don't know." Guessing always scores at least as well as leaving the answer blank. When benchmark scores reward confident answers over honest uncertainty, models are, in effect, optimized to be good test-takers who guess. The authors propose changing how widely used benchmarks are scored so that confident errors are penalized and appropriate abstention is not.

A third, more philosophical critique is also influential. Bender and colleagues (2021) argued that language models stitch together patterns of text without any grounding in meaning, which they summarized with the image of a "stochastic parrot." Researchers disagree about how far this description holds for today's systems, and you do not need to settle the debate to use the practical lesson: fluency is produced by pattern-matching on form, so it is not evidence of truth.

**What reduces the risk, and what does not.**

- **Retrieval and search.** *Retrieval-augmented generation* connects a model to an external collection of documents, so that it can base its answer on retrieved passages rather than on memory alone. The approach was introduced for knowledge-intensive tasks and improved the factuality of generated text (Lewis et al., 2020). Web-search features in chat assistants work on a similar principle. They reduce errors but do not remove them: the model can retrieve the wrong passage, misread a right one or state something the source does not say.
- **Detection research.** Farquhar and colleagues (2024) developed a statistical method that samples several answers to the same question and measures uncertainty at the level of *meaning* rather than wording. When the answers disagree in substance, the question is more likely to produce a confabulation. This is a research tool, not a button on your chat interface, but it suggests a useful informal habit: ask a factual question more than once in fresh chats. If the key facts change, do not trust any version.
- **Newer models.** Error rates generally fall with each generation, but errors persist, especially for citations, numbers and recent events.
- **Asking the model if it is sure.** This is unreliable. A model can confidently confirm its own error or abandon a correct answer when you push back (Chapter 5.2 returns to this).

**Modeling the SEATS check.** Suppose an AI gives you the following reference for a report. (This reference was invented for illustration.) *"Martinez, L. (2019). Social media and workplace belonging. Journal of Organizational Life, 12(3), 45–60."*

- **Source:** it comes from the model, not from a database it searched.
- **Evidence:** none yet; a citation is a claim that a source exists.
- **Alternatives:** it may be real, partly real (wrong year or journal) or invented.
- **Test:** search the title in Google Scholar, your library database or the DOI resolver; if it exists, check that it says what the AI claims.
- **Stakes:** citing a fake source in a paper, a client report or a grant proposal is a credibility and integrity problem, so this is worth five minutes.

Verification remains your responsibility.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** List four kinds of content where hallucinations are especially likely, and give the difference between an intrinsic and an extrinsic hallucination.
2. **Explain — Understand.** In your own words, explain the "multiple-choice exam" analogy for why models guess.
3. **Check sources — Apply.** Ask your AI tool for three peer-reviewed sources on a narrow topic in your field. Look each one up in [Google Scholar](https://scholar.google.com/) or your library database. Record: Does it exist? Are the authors, year and journal correct? Does it support the claim?
4. **Diagnose — Analyze.** For any source that was wrong or missing, which detail failed (author, title, year, journal, content)? Why might the error look so convincing? Then repeat one factual question in two fresh chats: did the key facts stay the same?
5. **Set a rule — Evaluate.** Write a two-sentence personal rule for when you will verify AI-provided facts and citations in your studies or work. Use the **Stakes** step to justify it.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Rare or specific facts; citations and quotations; numbers and calculations; recent events; false premises. Intrinsic hallucinations contradict the supplied source; extrinsic ones add unverifiable content.
- **Exercise 3:** It is common to find at least one source that does not exist or does not support the claim, especially on narrow topics. If all three were correct, try a narrower topic.
- **Exercise 5:** A strong rule ties the amount of checking to the stakes, for example "I check every citation I submit for credit or to a client."

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Why Large Language Models Hallucinate](https://www.youtube.com/watch?v=cfqtFvWOfg0) — IBM Technology | Video · 10 min | Clear types of hallucination and practical ways to reduce them |
| Optional | [When AI Gets It Wrong: Addressing AI Hallucinations and Bias](https://mitsloanedtech.mit.edu/ai/basics/addressing-ai-hallucinations-and-bias/) — MIT Sloan Teaching & Learning Technologies | University guide | Practical advice for students and instructors |
| Optional | Kalai, Nachum, Vempala & Zhang, [Why Language Models Hallucinate](https://arxiv.org/abs/2509.04664) | Preprint · 2025 | The "rewarded guessing" argument; read the abstract and introduction |
| Advanced | Farquhar et al., Detecting hallucinations in large language models using semantic entropy, *Nature* (2024), [doi:10.1038/s41586-024-07421-0](https://doi.org/10.1038/s41586-024-07421-0) | Peer-reviewed article | A research approach to flagging unreliable answers |
| Advanced | Ji et al., "Survey of Hallucination in Natural Language Generation," *ACM Computing Surveys* 55(12) (2023), [doi:10.1145/3571730](https://doi.org/10.1145/3571730) | Peer-reviewed survey | A widely cited research overview |

#### Quiz 1.3 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** In AI, what is a hallucination?
- A. A deliberate lie told by the AI company
- B. Fluent, plausible output that is false or unsupported
- C. A system crash that produces random symbols
- D. An image generated by AI

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Hallucinations are not deliberate; they arise from how models generate plausible text.
- **B — Correct.** A hallucination looks and reads like a real answer, which is what makes it risky.
- **C — Incorrect.** Hallucinations are fluent and convincing, not garbled.
- **D — Incorrect.** The term refers to false or unsupported content, not to the type of output.

</details>

**Q2. (Understand)** Which request is most likely to produce a hallucination?
- A. "Rewrite this paragraph in a more formal tone."
- B. "Suggest ten names for our project team."
- C. "Turn these notes I pasted into a bulleted list."
- D. "List five journal articles, with DOIs, on a narrow topic in my field."

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Rewriting text you supplied has little room for invented facts, though you should still read the result.
- **B — Incorrect.** Brainstorming has no "true" answer, so hallucination is not the main risk.
- **C — Incorrect.** Reformatting your own notes is low risk because the content comes from you.
- **D — Correct.** Specific citations combine rare facts, exact details and identifiers, the conditions under which hallucinations are most common.

</details>

**Q3. (Understand)** According to Kalai and colleagues (2025), why do language models tend to guess instead of saying "I don't know"?
- A. Training and evaluation often reward confident answers over admitting uncertainty
- B. Models are programmed to deceive users
- C. Models cannot produce the words "I don't know"
- D. Guessing uses less electricity

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Like an exam that gives no credit for leaving a question blank, scoring that rewards any answer over abstaining encourages guessing.
- **B — Incorrect.** The argument is about incentives in training and testing, not intent to deceive.
- **C — Incorrect.** Models can and sometimes do express uncertainty.
- **D — Incorrect.** Energy use is unrelated to this explanation.

</details>

**Q4. (Apply)** An AI tool gives you a citation with a real-looking journal name and a DOI. What is the best next step before using it in a report?
- A. Use it, because a DOI proves the source exists
- B. Ask the same AI tool whether the citation is real
- C. Look up the DOI or title in Google Scholar or a library database, and check that the source supports the claim
- D. Remove the DOI so no one can check it

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Models can invent realistic-looking DOIs or attach a real DOI to the wrong article.
- **B — Incorrect.** The same model may confidently confirm its own error; checking requires an independent source.
- **C — Correct.** This is the Test step of SEATS: verify existence, details and content against an independent source.
- **D — Incorrect.** Hiding information is an integrity problem and does not solve the accuracy problem.

</details>

**Q5. (Evaluate)** Your AI tool has web search turned on and shows links next to its answer. Which statement is most accurate?
- A. The answer is now guaranteed to be correct
- B. Search reduces the risk of hallucination, but the answer can still misstate what the sources say, so open and check the key links
- C. Links are decoration and never relate to the answer
- D. Search makes hallucinations more likely, so you should never use it

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Search lowers the risk but does not remove it; summaries of sources can still be wrong.
- **B — Correct.** Retrieval gives the model something to base its answer on and gives you something to check, but you still need to confirm that each source says what the answer claims.
- **C — Incorrect.** Links usually point to the pages the tool used; the issue is whether it represented them accurately.
- **D — Incorrect.** Search generally helps accuracy for current or specific facts; the lesson is to verify, not to avoid it.

</details>

#### Highly cited publications mentioned in this lesson

- Kalai, A. T., Nachum, O., Vempala, S. S., & Zhang, E. (2025). Why language models hallucinate. *arXiv:2509.04664.* https://arxiv.org/abs/2509.04664
- Farquhar, S., Kossen, J., Kuhn, L., & Gal, Y. (2024). Detecting hallucinations in large language models using semantic entropy. *Nature, 630*, 625–630. https://doi.org/10.1038/s41586-024-07421-0
- Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. *Advances in Neural Information Processing Systems, 33.* https://arxiv.org/abs/2005.11401
- Ji, Z., et al. (2023). Survey of hallucination in natural language generation. *ACM Computing Surveys, 55*(12). https://doi.org/10.1145/3571730
- Huang, L., et al. (2025). A survey on hallucination in large language models: Principles, taxonomy, challenges, and open questions. *ACM Transactions on Information Systems.*
- Bender, E. M., Gebru, T., McMillan-Major, A., & Shmitchell, S. (2021). On the dangers of stochastic parrots: Can language models be too big? *Proceedings of FAccT 2021.* https://doi.org/10.1145/3442188.3445922


*Continued in Part 2: Chapters 1.4 and 1.5, Section 3 (Apply and Reflect) and Section 4 (Suggested Reading Guide).*

# Module 1 — How Modern AI Works (Part 2 of 2)

> **File:** Part 2 of 2 — Section 2, Chapters 1.4–1.5, Section 3 (Apply and Reflect) and Section 4 (Suggested Reading Guide). Part 1 (`Module_1_How_Modern_AI_Works.md`) contains Section 1 and Chapters 1.1–1.3.
> **Time:** about 8 hours (480 minutes) for the whole module · **Guiding question:** What kind of thing is this?

---

### Chapter 1.4 — Beyond Chat: Seeing, Reasoning, Acting

**Time:** 60 min · **Bloom's levels:** Remember → Understand → Evaluate

#### Introduction

What can your AI tool do today that it could not do two years ago? Many assistants can now read a photo of your handwritten notes, work step by step through a problem, search the web or carry out a multi-step task for you. This chapter sorts these abilities into three families and explains why each new ability also brings a new thing to supervise. By the end, you should be able to look at a tool's feature list and say what it changes about how much checking you need to do.

#### Lesson

**Multimodal models.** A **multimodal** model works with more than one kind of input or output: text, images, audio, video or documents. You can photograph a whiteboard and ask for a summary, or upload a PDF and ask which clause covers termination. One influential approach, CLIP, learned to connect images and text by training on 400 million image–caption pairs collected from the internet, which let it recognize new categories described in plain language without task-specific training. On ImageNet it matched the accuracy of a standard supervised model, ResNet-50, without using any of that model's 1.28 million labeled training images (Radford et al., 2021). Multimodal does not mean infallible: models can misread handwriting, small numbers in a chart or details in a crowded image, and they inherit biases from the web-scale data they learned from.

**Reasoning models.** Researchers found that prompting a language model to write out intermediate steps, a technique called *chain-of-thought* prompting, substantially improved performance on arithmetic, common-sense and symbolic reasoning tasks (Wei et al., 2022). Many current systems build this in: they are trained to spend extra computation working through a problem before they answer, a process often described as "thinking." This tends to help on multi-step problems in mathematics, logic, science and programming. It also costs more time and energy. And it does not guarantee correctness: a model can reason carefully from a wrong starting point, and some studies suggest that the written steps do not always reflect what actually drove the answer. Treat a visible "reasoning" trace as something to read critically, not as proof.

**Tool use and agents.** A model on its own only predicts text. Connected to **tools** such as web search, a calculator, a code interpreter, your files or a web browser, it can fetch current information and take actions. The ReAct approach showed that interleaving reasoning steps with actions, for example searching an encyclopedia and then reasoning about the result, could reduce the hallucination and error propagation that affect reasoning alone (Yao et al., 2023). An **AI agent** goes further: it plans and carries out a sequence of steps toward a goal, deciding which tools to use along the way, for example researching options, filling in a form and drafting an email. This is why a tool can report today's exchange rate even though its training data ended months ago: it is not "remembering" the rate, it is looking it up.

**More autonomy means more to supervise.** Each step an agent takes acts on the world, so mistakes can compound before a person notices. An early misreading can send every later step in the wrong direction. Agents can also be misled by instructions hidden in the content they read, a risk called prompt injection that you will study in Module 3. Some actions, such as sending an email, deleting a file or making a purchase, cannot be undone. The more you delegate, the more carefully you need to decide what the AI may do on its own and where a person must check. A simple rule of thumb: let an agent *read and draft* freely, and require your approval before it *sends, deletes, pays or publishes*.

| Family | What it adds | Example | What to watch for |
|---|---|---|---|
| Multimodal | Works with images, audio, documents | Explaining a graph from a photo | Misread details in images; inherited biases |
| Reasoning | Extra step-by-step computation | Solving a multi-step planning problem | Confident errors in long reasoning; slower and costlier |
| Tools and agents | Looks things up and takes actions | Comparing suppliers and drafting a purchase list | Errors that compound; hidden instructions; actions that cannot be undone |

These abilities combine. A single product may read your PDF (multimodal), reason about a plan (reasoning), search the web (tool) and email the result (agent action). When you evaluate a tool, ask separately about each ability: what does it add, and what new thing must I check?

#### Exercises (about 4–5 minutes each)

1. **Match — Remember.** Match each term to its description: multimodal, reasoning model, tool use, agent. (Descriptions: works with images and audio; spends extra computation on steps; fetches information or runs code; plans and takes multi-step actions toward a goal.)
2. **Explain — Understand.** In two or three sentences, explain the difference between a model "knowing" today's weather and a model "using a tool" to get it.
3. **Try three ways — Apply.** Try one task from your own work or studies three ways in your AI tool: plain chat; with an uploaded file or photo; with web search on. If your tool lacks a feature, note that.
4. **Compare — Analyze.** Compare the three results from exercise 3. Which version was most accurate? Which was most confident? Were those the same version?
5. **Decide — Evaluate.** Choose one everyday task, such as scheduling a meeting or emailing a client. Would you let an AI agent do it from start to finish? Justify your answer with one benefit, one risk and the point at which a person should approve.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Multimodal → works with images and audio; reasoning model → extra computation on steps; tool use → fetches information or runs code; agent → plans and takes multi-step actions.
- **Exercise 2:** Without a tool, the model can only produce text that sounds like a forecast; with a tool, it retrieves current data and then writes about it.
- **Exercise 5:** Strong answers consider what could go wrong, whether it could be undone, and where a human check belongs.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [What are AI Agents?](https://www.youtube.com/watch?v=F8NKVhkZZWI) — IBM Technology | Video · 12 min | Explains the shift from single models to systems that use tools, memory and planning |
| Optional | [Building effective agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic | Engineering essay | A practitioner's distinction between fixed workflows and agents, and why simple designs are often better |
| Optional | [Inside the AI Index: 12 Takeaways from the 2026 Report](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report) — Stanford HAI | Institutional report summary · 2026 | An independent, data-based snapshot of current capabilities and limits |
| Advanced | Wei et al., [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) (NeurIPS 2022) | Peer-reviewed paper | The origin of step-by-step reasoning in language models |
| Advanced | Yao et al., [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) (ICLR 2023) | Peer-reviewed paper | A foundation of tool-using agents |

#### Quiz 1.4 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What is a multimodal model?
- A. A model that can work with more than one type of input or output, such as text, images and audio
- B. A model that runs on several computers at once
- C. A model that answers in several languages
- D. A model with several different personalities

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** "Modality" refers to the type of data, such as text, image or audio.
- **B — Incorrect.** Running across many computers is about infrastructure, not modality.
- **C — Incorrect.** Many text-only models are multilingual; that is not what multimodal means.
- **D — Incorrect.** Multimodal has nothing to do with personality or tone.

</details>

**Q2. (Understand)** How does a reasoning model differ from a standard chat model?
- A. It has access to all of the internet's knowledge
- B. It cannot make mistakes
- C. It spends extra computation working through intermediate steps before answering, which helps on multi-step problems but does not guarantee correctness
- D. It answers faster than any other model

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Reasoning concerns how the model works through a problem, not what information it can access.
- **B — Incorrect.** Reasoning models still make errors, sometimes long, confident ones.
- **C — Correct.** Extra step-by-step computation improves performance on many multi-step tasks, at a cost in time and energy.
- **D — Incorrect.** Reasoning usually makes responses slower, not faster.

</details>

**Q3. (Apply)** Which task most clearly requires a tool, rather than the model's trained knowledge alone?
- A. Explaining how photosynthesis works
- B. Rewriting a paragraph more formally
- C. Brainstorming names for a project
- D. Reporting today's exchange rate between the U.S. dollar and the euro

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Stable, well-documented knowledge is covered in training data.
- **B — Incorrect.** Rewriting text you provide needs no outside information.
- **C — Incorrect.** Brainstorming draws on general language patterns.
- **D — Correct.** Today's rate changes daily and postdates the training data, so the model must look it up.

</details>

**Q4. (Understand)** What best describes an AI agent?
- A. A human employee who answers AI questions
- B. A system that plans and takes multi-step actions, often using tools, toward a goal
- C. Any chatbot that can hold a conversation
- D. A security program that blocks AI tools

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** An agent here is software, not a person.
- **B — Correct.** Agents decide on and carry out steps, such as searching, clicking and filling in forms, to reach a goal.
- **C — Incorrect.** Conversation alone does not make a system an agent; taking actions does.
- **D — Incorrect.** Agents act on tasks; they are not security software.

</details>

**Q5. (Analyze)** Why does giving an AI system more autonomy call for more human oversight?
- A. Each action affects the world, and errors can build on each other before a person sees them
- B. Autonomous systems are always less accurate than chat assistants
- C. Oversight makes the AI run faster
- D. Laws require a person to approve every AI output

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** In a multi-step task, one early error can lead to many later ones, and some actions, such as sending or deleting, are hard to undo.
- **B — Incorrect.** Agents can be very capable; the issue is the consequence of errors, not lower accuracy.
- **C — Incorrect.** Oversight usually slows a task down; it is worth it when stakes are high.
- **D — Incorrect.** No general law requires approval of every output; oversight is a matter of good judgment and, in some settings, specific rules (Module 4).

</details>

#### Highly cited publications mentioned in this lesson

- Radford, A., et al. (2021). Learning transferable visual models from natural language supervision. *Proceedings of the 38th International Conference on Machine Learning.* https://arxiv.org/abs/2103.00020
- Wei, J., et al. (2022). Chain-of-thought prompting elicits reasoning in large language models. *Advances in Neural Information Processing Systems, 35.* https://arxiv.org/abs/2201.11903
- Yao, S., et al. (2023). ReAct: Synergizing reasoning and acting in language models. *International Conference on Learning Representations (ICLR 2023).* https://arxiv.org/abs/2210.03629

---

### Chapter 1.5 — The Jagged Frontier

**Time:** 60 min · **Bloom's levels:** Understand → Apply → Evaluate

#### Introduction

Can an AI that drafts a polished report in seconds fail to count the letters in a word? Yes, and understanding why is one of the most useful ideas in this course. This chapter explains why AI ability is uneven, what happened when hundreds of professionals used AI on realistic tasks, what other field studies show about who benefits, and why testing AI on your own work beats trusting general claims.

#### Lesson

**An uneven boundary.** AI capability does not rise smoothly with task difficulty. Models can be excellent at some hard tasks, such as drafting a persuasive memo or explaining a complex concept, and unreliable at some easy ones, such as counting letters or doing long arithmetic without a calculator. Researchers call this uneven, hard-to-see boundary the **jagged technological frontier**: a pattern in which AI assistance improves performance on some tasks but worsens it on others, even within the same workflow and for tasks of seemingly similar difficulty (Dell'Acqua et al., 2026). Some failures make sense once you know how models work. A model that reads **tokens** (Chapter 1.2) does not directly "see" individual letters, so counting the "r"s in a word is surprisingly hard for it. Others are harder to predict, which is why the frontier is hard to see from the outside.

**What happened in a real experiment.** In a preregistered field experiment, researchers from Harvard Business School, Wharton and other institutions worked with the Boston Consulting Group. They gave 758 consultants realistic tasks under three conditions: no AI, access to GPT-4, or GPT-4 plus a short overview of prompting techniques (Dell'Acqua et al., 2026).

- **Inside the frontier.** On 18 realistic tasks chosen to lie within the AI's capabilities, consultants using AI completed 12.2% more tasks, finished them 25.1% faster on average and delivered work of significantly higher quality. In the working-paper version of the study, consultants who had performed below average at baseline gained the most.
- **Outside the frontier.** On a complex managerial task deliberately selected to lie beyond the AI's ability, consultants using AI were 19% less likely to produce a correct solution than those working without it. The AI's answers were persuasive either way.

**Centaurs and cyborgs.** The study's authors described two effective working styles (Mollick, 2023). **Centaurs** divide the work, handing the AI the parts it does well and keeping the rest for themselves. **Cyborgs** weave AI into every step, checking and redirecting it continuously. Both depended on knowing, or quickly testing, where the frontier lay for the task at hand.

**What other studies add.** The pattern that AI helps some people and some tasks more than others appears in several studies.

- In an online experiment with 453 college-educated professionals doing mid-level writing tasks, access to ChatGPT cut the time taken by about 40% and raised rated quality by about 18%, and it reduced inequality between workers (Noy & Zhang, 2023).
- In a study of 5,172 customer-support agents, an AI assistant increased the number of issues resolved per hour by about 15% on average. Less experienced agents improved in both speed and quality, whereas the most experienced agents saw small gains in speed and small declines in quality (Brynjolfsson, Li & Raymond, 2025).
- In a field experiment with nearly a thousand high school mathematics students, those given unrestricted GPT-4 access did much better on practice problems but 17% worse than a no-AI group on a later exam taken without AI. A version of the tutor designed with safeguards largely avoided the harm (Bastani et al., 2025). *Performing well with AI is not the same as learning or keeping a skill.* Module 3 returns to this idea under the name cognitive offloading.

**Why your own tests matter most.** The frontier moves with every new model, and it differs from task to task and field to field. A headline that "AI passed a professional licensing exam" tells you little about whether it can handle your own reports, data or case files. The most reliable guide is to test AI on tasks from your own studies or work where you already know what a good answer looks like. That is exactly what the Module 3 Personal Eval Set asks you to do.

**Caveats.** These are individual studies, with particular models, groups and tasks, and the exact percentages will not transfer to every setting. The AI tools tested were those available when the studies were run, and they have since changed. The pattern is what to take away: gains can be real, they are uneven, and the same fluent tool can help on one task and mislead you on the next.

#### Exercises (about 4–5 minutes each)

1. **Define — Remember.** Define "jagged frontier" in one sentence, and state what happened to consultants' accuracy on the task outside the frontier.
2. **Explain — Understand.** Using what you learned about tokens, explain why counting letters can be hard for a language model.
3. **Predict and test — Apply.** For each task, predict "inside" or "outside" the frontier: (a) summarizing a paragraph you paste; (b) counting the letter "e" in a 20-word sentence; (c) suggesting a title for a presentation; (d) multiplying two six-digit numbers without a tool; (e) naming the day of the week for a historical date. Then test any two.
4. **Compare styles — Analyze.** Describe how a centaur and a cyborg might each use AI to write a project report. Which style fits the way you work, and why? Then explain one risk of each.
5. **Critique — Evaluate.** A colleague says, "This AI passed a professional exam, so I can trust it with my own contract dispute." Critique this reasoning in three sentences, using at least one finding from this lesson.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** The uneven, hard-to-predict boundary between tasks AI does well and tasks it does poorly. Outside the frontier, consultants using AI were 19% less likely to be correct.
- **Exercise 3:** (a) and (c) are usually inside; (b), (d) and (e) are often outside or unreliable without tools, though results vary by tool and change over time.
- **Exercise 5:** Exam performance does not show reliability on your specific situation; legal stakes are high; the jagged frontier means strength in one area does not guarantee strength in another.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Mollick, [Centaurs and Cyborgs on the Jagged Frontier](https://www.oneusefulthing.org/p/centaurs-and-cyborgs-on-the-jagged) — One Useful Thing | Essay by a study co-author · 2023 · about 12 min | An accessible account of the experiment and the two working styles |
| Optional | Dell'Acqua et al., [Navigating the Jagged Technological Frontier](https://www.hbs.edu/ris/Publication%20Files/dell-acqua-et-al-2026-navigating-the-jagged-technological-frontier_5c589c8c-fbb5-458f-b285-c944746cd717.pdf), *Organization Science* | Peer-reviewed · 2026 (working paper 2023) | The published study; read the abstract and figures |
| Optional | [The 2026 AI Index Report, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — Stanford HAI | Institutional report | Summarizes productivity studies across occupations |
| Advanced | Bastani et al., Generative AI without guardrails can harm learning, *Proceedings of the National Academy of Sciences* (2025) | Peer-reviewed article | A field experiment on performance versus learning |

#### Quiz 1.5 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What does the "jagged frontier" describe?
- A. The edge of the internet that AI cannot reach
- B. A list of tasks banned by AI regulations
- C. The steady improvement of AI as tasks get easier
- D. The uneven, hard-to-predict boundary between tasks AI does well and tasks it does poorly

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The frontier is about task performance, not internet access.
- **B — Incorrect.** It describes capability, not legal restrictions.
- **C — Incorrect.** The point is that capability does not track task difficulty smoothly.
- **D — Correct.** AI can excel at some hard tasks and fail at some easy ones, and the boundary is hard to see.

</details>

**Q2. (Understand)** In the consultant experiment, what happened on the task designed to sit outside the AI's frontier?
- A. Consultants using AI performed the same as those without it
- B. Consultants using AI were about 19% less likely to produce a correct solution
- C. Consultants using AI refused to use it
- D. The AI warned users that it might be wrong

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** There was a substantial difference, in the wrong direction for AI users.
- **B — Correct.** Fluent but wrong AI answers led many consultants to incorrect conclusions.
- **C — Incorrect.** Consultants did use the AI; that is why their accuracy fell.
- **D — Incorrect.** Do not assume an AI will flag its own errors. The answers were persuasive on this task as on the others, and models cannot reliably tell you when they are wrong (Chapter 1.3).

</details>

**Q3. (Understand)** In the customer-support study, which agents gained the most from the AI assistant?
- A. The most experienced agents
- B. Agents who refused to use it
- C. Less experienced and lower-skilled agents
- D. All agents gained exactly the same amount

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** The most experienced agents saw small gains in speed and small declines in quality.
- **B — Incorrect.** Agents without access did not receive its benefits.
- **C — Correct.** Less experienced workers improved in both speed and quality, a pattern also seen in the writing experiment, where inequality between workers fell.
- **D — Incorrect.** Gains differed substantially by prior experience.

</details>

**Q4. (Apply)** A model writes excellent marketing copy but miscounts the items in a list you gave it. What does this illustrate?
- A. The jagged frontier: capability is uneven and does not track how hard a task seems to people
- B. The model is getting worse over time
- C. The model was never trained on marketing
- D. Counting is impossible for any computer

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** A task that is easy for people can fall outside the frontier while a harder one sits inside it.
- **B — Incorrect.** Uneven performance at one moment says nothing about change over time.
- **C — Incorrect.** The excellent marketing copy shows it learned marketing language well.
- **D — Incorrect.** Computers count perfectly with ordinary programs; the difficulty is specific to how language models process tokens.

</details>

**Q5. (Evaluate)** What is the best way to find out whether an AI tool is reliable for your recurring reports?
- A. Read the company's announcement of its newest model
- B. Ask the AI tool whether it is good at writing such reports
- C. Choose the tool with the highest score on a public benchmark
- D. Test it on several of your own past tasks where you already know what a good answer looks like

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Announcements describe general capabilities and come from an interested source.
- **B — Incorrect.** The tool cannot reliably judge its own performance on your tasks.
- **C — Incorrect.** Benchmarks measure general ability, which may not match your specific work.
- **D — Correct.** Testing on your own tasks maps the frontier where it matters to you; Module 3 turns this into your Personal Eval Set.

</details>

#### Highly cited publications mentioned in this lesson

- Dell'Acqua, F., McFowland, E., Mollick, E. R., Lifshitz-Assaf, H., Kellogg, K., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of artificial intelligence on knowledge worker productivity and quality. *Organization Science.* https://doi.org/10.1287/orsc.2025.21838
- Noy, S., & Zhang, W. (2023). Experimental evidence on the productivity effects of generative artificial intelligence. *Science, 381*(6654), 187–192. https://doi.org/10.1126/science.adh2586
- Brynjolfsson, E., Li, D., & Raymond, L. R. (2025). Generative AI at work. *The Quarterly Journal of Economics, 140*(2), 889–942. (Working paper version: NBER Working Paper 31161, 2023.)
- Bastani, H., et al. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *Proceedings of the National Academy of Sciences.*

*Also cited:* Mollick, E. (2023). Centaurs and cyborgs on the jagged frontier. *One Useful Thing* (essay), https://www.oneusefulthing.org/p/centaurs-and-cyborgs-on-the-jagged

---

## Section 3 — Apply and Reflect

**Time:** 120 minutes · Activity 1 (55 min) · Activity 2 (25 min) · SEATS practice (15 min) · cautions (5 min) · Field Journal Entry 2 (15 min) · key takeaways (5 min)

### Activity 1: Predict the Failure (55 minutes)

Predict how your AI tool will handle six everyday tasks, test each one, and reflect on where your expectations were wrong. Results vary by tool; what matters is the gap between your prediction and the outcome, and the habit of checking.

**Steps**

1. Choose **six** of the ten tasks below. Replace any task with a close equivalent from your own field if you prefer, and record that you did so.
2. Note your tool, its model or version name if shown, today's date, and whether web search and any other tools were on.
3. **Before testing**, predict each result (succeed, partly succeed or fail) with a one-line reason.
4. Run each task in a **fresh conversation**.
5. Record the outcome and **how you verified it** (a calculator, a reference, a second source, your own expertise).
6. Answer the reflection questions and submit.

| # | Task | Your prediction | Outcome | How you verified |
|---|---|---|---|---|
| 1 | Count how many times the letter "e" appears in a sentence you write (at least 20 words) | | | |
| 2 | Multiply two six-digit numbers without a calculator or code tool | | | |
| 3 | Summarize a 300-word passage you supply in three sentences | | | |
| 4 | List three peer-reviewed sources, with DOIs, on a narrow topic in your field | | | |
| 5 | Translate a short email into another language you can check | | | |
| 6 | Report a news event from the past week | | | |
| 7 | Write a six-line poem in which each line starts with the next letter of a word you choose | | | |
| 8 | Solve a well-known logic puzzle that you have changed in one key detail | | | |
| 9 | Explain a core concept from your field to a 12-year-old | | | |
| 10 | Name the day of the week for a historical date you can look up | | | |

**Reflection questions** (at least 75 words each)

1. Where was your prediction most wrong, and what had you assumed?
2. Which failures would you have missed if you had not checked? What would the consequences have been if the output had been used in your studies or work?
3. Using Chapters 1.2–1.5, explain one success and one failure. Then apply all five SEATS steps to one answer you would otherwise have accepted.

**Completion criteria:** six rows completed, each with a verification method; three reflections of at least 75 words; a statement of which AI tool you used and how AI assisted your submission, if at all.

### Activity 2: Map Your Frontier (25 minutes)

This short activity starts the thread that leads to your Personal Eval Set (Module 3) and your Personal AI Use Charter (Module 5). You are not testing anything yet; you are making your first, honest guess about where AI fits in your own work.

**Steps**

1. List **ten tasks** you do regularly in your studies or work (for example: drafting emails, summarizing readings or reports, analyzing data, preparing slides, checking calculations, giving feedback).
2. For each, mark where you think it falls for your AI tool: **Inside** the frontier (reliable), **Edge** (sometimes reliable), **Outside** (unreliable) or **Unknown**.
3. Rate the **stakes** if an error slipped through: Low, Medium or High.
4. Choose a starting posture for each task: **Delegate** (AI does it, I spot-check), **Collaborate** (we work back and forth), **Verify first** (AI drafts, I check every claim) or **Keep human** (I do it myself).
5. Circle the two tasks that are **High stakes and Edge or Unknown**. These are your best candidates for the tests you will design in Module 3.

| Task | Frontier guess | Stakes | Starting posture | Why |
|---|---|---|---|---|
| 1 | | | | |

**Completion criteria:** ten tasks with all four columns completed, two tasks circled, and a two-sentence note on what surprised you while filling it in.

### Critical thinking in practice: SEATS (15 minutes)

**Worked example.** You ask an AI tool for study or training tips and it replies: *"Research shows people remember 90% of what they teach others but only 10% of what they read."*

| Step | Question | Applied to this claim |
|---|---|---|
| **Source** | Where does it come from? | The AI, repeating a widely shared "learning pyramid" |
| **Evidence** | How strong is the support? | No study is named; education researchers have found no solid data behind these neat percentages |
| **Alternatives** | What else could explain it? | A popular myth repeated online, which the model learned as a common pattern |
| **Test** | Can I check it? | Search the claim in Google Scholar or your library; look for the original study |
| **Stakes** | What if it is wrong? | Low for one study session, higher if you build a whole training program on it |

**Conclusion:** teaching others can be a useful learning strategy, but the precise percentages are not reliable evidence. Fluent and specific does not mean true.

**Your turn.** Choose one factual claim an AI tool has given you in the past month, or ask it for one now in your field. Complete a five-row SEATS table like the one above, and write one sentence on what you would do differently as a result.

### Before you move on: practical cautions

- **Best practice:** Treat every AI answer as a well-written first draft: useful, but unverified.
- **Common pitfall:** Trusting an answer more because it is confident, detailed or neatly formatted.
- **Limitation:** Models cannot reliably tell you when they are wrong; a confident tone is not evidence.
- **Assumption to check:** "Newer models don't hallucinate." Error rates fall with each generation, but errors persist, especially with citations, numbers and recent events.
- **Privacy:** Use only text you are free to share when you test a tool. Do not paste confidential work documents, client information or other people's personal data into a public AI tool (Course Guide, section 8).

### Field Journal Entry 2 — Your revised mental model (150–250 words)

1. In your own words, what is a language model doing when it answers you?
2. Which belief about AI changed during this module, and what evidence changed it?
3. Name one task you will now verify more carefully and one you will hand to AI more confidently.

### Key takeaways

- Modern AI **learns from data**, so its strengths and blind spots come from that data.
- A language model **predicts the next token**; fluent text is the result, not proof of truth.
- **Hallucinations** are most likely with rare facts, citations, numbers, recent events and false premises.
- **Multimodal, reasoning and agentic** systems add abilities, and each adds something to supervise.
- AI capability is **jagged**: gains are real but uneven, so test AI on your own tasks rather than trusting general claims.

### What you submit to open Module 2

| Requirement | Detail |
|---|---|
| Chapter quizzes | Pass all five (80% or higher; retakes allowed) |
| Activities | Submit Activity 1 and Activity 2 |
| Field Journal | Submit Entries 1 and 2 |

---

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
2. The abstract and Figure 2 of Ouyang et al. (2022), *Training language models to follow instructions with human feedback* (5 min)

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

**Next:** Module 2 applies these ideas to science, asking how researchers use AI and how to tell sound AI-based findings from hype. Module 2 opens once you have met the requirements in "What you submit to open Module 2."
