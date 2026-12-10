---

## Section 2 — Foundational Concepts

### Chapter 2.1 — AI as a Research Instrument

**Time:** 60 min · **Bloom's levels:** Remember → Understand → Evaluate

#### Introduction

Telescopes and microscopes changed what scientists could see. AI is often described as a new kind of instrument. What does it let researchers see, and what might it hide? This chapter introduces the main roles AI plays in research, the 2024 Nobel Prizes that recognized AI-related work, an influential warning about "illusions of understanding," and the evidence tiers you will use to judge claims about all of it.

#### Lesson

**Four roles AI plays in research.** Reviews of the field describe AI helping scientists generate hypotheses, design experiments, collect and interpret large datasets, and find patterns that would be hard to find otherwise (Wang et al., 2023). For this course, those uses can be sorted into four roles.

| Role | What AI does | Example |
|---|---|---|
| **Prediction** | Estimates an outcome from data | Predicting a protein's 3D shape from its amino-acid sequence (Chapter 2.2) |
| **Pattern discovery** | Finds structure in large or messy data | Detecting faint ink on scans of ancient scrolls (Chapter 2.3) |
| **Simulation** | Stands in for slow or costly models or experiments | Fast weather forecasts (Chapter 2.4) |
| **Synthesis** | Searches, summarizes and connects research literature | Summarizing hundreds of papers on a question |

The roles carry different risks. A *prediction* can be checked against reality, at least in principle. A *simulation* is only as good as the model it imitates. *Pattern discovery* can find patterns that are artifacts of the data. *Synthesis* inherits the hallucination risks you studied in Chapter 1.3: a literature summary can sound authoritative and still invent or misstate a source.

**Recognition at the highest level.** In 2024, two Nobel Prizes recognized AI-related work. The Nobel Prize in Physics went to John Hopfield and Geoffrey Hinton for foundational discoveries that enabled machine learning with artificial neural networks. The Nobel Prize in Chemistry was divided: one half to David Baker "for computational protein design," the other half to Demis Hassabis and John Jumper "for protein structure prediction." The prizes show that AI methods have become part of the foundations of science, but a prize honors a result that has stood the test of time; it does not certify every later claim that uses the same label.

**Uneven here too.** The jagged frontier from Module 1 applies to science. The Stanford AI Index 2026 reports that frontier models now exceed an expert human baseline on a demanding graduate-level science question benchmark, and outperform human chemists on average on a chemistry benchmark. Yet the best systems score below 20% on a benchmark that asks them to replicate the results of astrophysics papers. Answering expert-level questions about science is not the same as doing science.

**Illusions of understanding.** Lisa Messeri, an anthropologist, and M. J. Crockett, a psychologist, analyzed how scientists imagine using AI and warned in *Nature* that AI tools can exploit our cognitive limitations (Messeri & Crockett, 2024). Three illusions are worth remembering:

- **Illusion of explanatory depth.** A model produces an accurate prediction, and researchers feel they understand the phenomenon better than they do. Prediction and explanation are different achievements.
- **Illusion of exploratory breadth.** Researchers believe they are exploring all possible questions or hypotheses when they are only exploring those the available AI tools can handle.
- **Illusion of objectivity.** Researchers treat an AI result as free of human viewpoint, when it reflects choices built into the data and the model.

The authors warn that these illusions can lead to scientific **monocultures**, in which some methods, questions and viewpoints come to dominate and alternatives fade, making science less innovative and more vulnerable to error. Their summary is that we may produce more but understand less. Philosophers of science make a related point: a model that predicts well can still leave scientists without an understanding of why it works (Krenn et al., 2022).

**A claim ladder.** To keep these ideas practical, this course uses a simple ladder for AI-based scientific claims. Each rung requires more than the one below it.

| Rung | The claim | What would support it |
|---|---|---|
| 1. **Predicts** | The model gives accurate outputs on its test data | Independent test data that the model has never seen (Chapter 2.5) |
| 2. **Replicates** | Other teams get the same result with new data | Open code and data; repeated testing |
| 3. **Validated** | The prediction holds when checked by experiment or in real use | Laboratory confirmation; studies with real patients or real users |
| 4. **Explains** | We understand why it works and when it will fail | Mechanism, tests of failure cases, expert interpretation |

Most headlines describe rung 1 as if it were rung 3 or 4. Learning to ask "which rung?" is one of the most useful habits in this module.

**Evidence tiers.** Not all sources about AI in science deserve equal weight. This course uses four tiers:

1. [**Peer-reviewed**](https://en.wikipedia.org/wiki/Peer_review) journal or conference papers: strongest, but not a guarantee (Chapter 2.5).
2. [**Preprints and working papers:**](https://en.wikipedia.org/wiki/Preprint) current and often valuable, but not yet reviewed.
3. [**Institutional reports**](https://en.wikipedia.org/wiki/Report) from universities, governments or international agencies: usually careful; check who funded them.
4. [**Press, blogs and company announcements:**](https://en.wikipedia.org/wiki/News_media) useful for orientation; always trace back to the original.

Tiers help you decide where to start, not what to conclude. A strong paper can be wrong, and a company blog can describe something real. The tier tells you how much checking has already been done by others, and how much is left for you.

#### Exercises (about 4–5 minutes each)

1. **List — Remember.** Name the four roles AI plays in research and give one example of each from the lesson.
2. **Explain — Understand.** In two sentences, explain how AI is like a telescope, and one way it is not.
3. **Find and classify — Apply.** Search for one example of AI used in research in your field (try your library database or a university news site). Classify it by role: prediction, pattern discovery, simulation or synthesis, and place the claim on the claim ladder.
4. **Tier the sources — Analyze.** Assign an evidence tier to each: (a) an arXiv paper posted last week; (b) an article in *Nature*; (c) a company blog announcing a new model; (d) a report by the International Energy Agency. Explain one of your choices.
5. **Weigh a risk — Evaluate.** Which of Messeri and Crockett's three illusions seems most risky for your field? Justify your choice in three sentences, naming a concrete research or work practice.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Prediction (protein shapes), pattern discovery (scroll ink), simulation (weather), synthesis (literature summaries).
- **Exercise 4:** (a) preprint; (b) peer-reviewed; (c) press or company post; (d) institutional report.
- **Exercise 5:** Strong answers connect the illusion to a concrete practice in your field, for example relying on one popular tool for all analyses.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [The 2026 AI Index Report, Science chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report) — Stanford HAI | Institutional report (web summary) · about 12 min | Shows both the rapid growth of AI in science and its weak spots |
| Optional | [The Nobel Prize in Physics 2024](https://www.nobelprize.org/prizes/physics/2024/summary/) and [in Chemistry 2024](https://www.nobelprize.org/prizes/chemistry/2024/summary/) — Nobel Prize Outreach | Official prize pages | Authoritative statements of what each prize recognized |
| Optional | Wang et al., [Scientific discovery in the age of artificial intelligence](https://www.nature.com/articles/s41586-023-06221-2), *Nature* (2023) | Peer-reviewed review | A broad survey of how AI is used across the research process |
| Advanced | Messeri & Crockett, "Artificial intelligence and illusions of understanding in scientific research," *Nature* 627, 49–58 (2024), [doi:10.1038/s41586-024-07146-0](https://doi.org/10.1038/s41586-024-07146-0) | Peer-reviewed perspective | The full argument |
| Advanced | Krenn et al., [On scientific understanding with artificial intelligence](https://www.nature.com/articles/s42254-022-00518-3), *Nature Reviews Physics* (2022) | Peer-reviewed perspective | A philosophical look at prediction versus understanding |

#### Quiz 2.1 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** Which of the following is NOT one of the four research roles for AI described in this chapter?
- A. Prediction
- B. Pattern discovery
- C. Replacing peer review entirely
- D. Synthesis of the research literature

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Prediction is one of the four roles, as in protein-structure prediction.
- **B — Incorrect.** Pattern discovery is one of the four roles, as in finding ink on scroll scans.
- **C — Correct.** AI does not replace peer review; human expert review remains essential.
- **D — Incorrect.** Synthesis, such as searching and summarizing papers, is one of the four roles.

</details>

**Q2. (Remember)** A paper posted on arXiv last week, not yet reviewed by a journal, belongs in which evidence tier?
- A. Preprint or working paper
- B. Peer-reviewed
- C. Institutional report
- D. Press, blog or company post

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Preprints are shared publicly before peer review; they can be valuable but have not yet been checked by reviewers.
- **B — Incorrect.** Peer review happens after a journal or conference accepts the paper.
- **C — Incorrect.** Institutional reports come from organizations such as agencies or universities, not individual preprint postings.
- **D — Incorrect.** A preprint is a research paper, not a news article or company announcement.

</details>

**Q3. (Understand)** What did the 2024 Nobel Prizes in Physics and Chemistry have in common?
- A. Both were awarded to AI systems rather than people
- B. Both recognized work on climate models
- C. Both were awarded to the same three scientists
- D. Both recognized AI-related work: neural networks in physics, and protein design and structure prediction in chemistry

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Nobel Prizes are awarded to people; here, to the researchers behind the work.
- **B — Incorrect.** Neither prize was for climate modeling.
- **C — Incorrect.** Different scientists received each prize: Hopfield and Hinton in physics; Baker, Hassabis and Jumper in chemistry.
- **D — Correct.** Both prizes highlighted how AI-related methods are reshaping science.

</details>

**Q4. (Understand)** Messeri and Crockett describe an "illusion of explanatory depth." What does it mean?
- A. AI cannot explain anything at all
- B. Researchers may believe they understand a phenomenon better than they do because an AI model produced a convincing result
- C. Explanations written by AI are always too long
- D. Only deep learning models can explain science

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** The concern is overconfidence, not a total inability to explain.
- **B — Correct.** A working prediction can feel like understanding, even when the researcher does not know why it works.
- **C — Incorrect.** The illusion concerns understanding, not length.
- **D — Incorrect.** The illusion applies to how people interpret any AI result.

</details>

**Q5. (Apply)** A news story says an AI model "predicts" a condition with high accuracy on its own test data. No outside team has repeated the result, and no experiment or real-world use has confirmed it. Where does the claim sit on the claim ladder?
- A. Rung 4: it explains why the condition occurs
- B. Rung 3: it has been validated by experiment or real use
- C. Rung 1: it predicts on its test data, and higher rungs remain unsupported
- D. Above rung 4, because high accuracy proves understanding

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Explaining requires mechanism and tests of failure cases, which the story does not describe.
- **B — Incorrect.** No experiment or real-world use has confirmed the result.
- **C — Correct.** The model gives accurate outputs on its test data; replication, validation and explanation have not yet been shown.
- **D — Incorrect.** Accuracy on a test set is not understanding, which is the point of the illusion of explanatory depth.

</details>

#### Highly cited publications mentioned in this lesson

- Messeri, L., & Crockett, M. J. (2024). Artificial intelligence and illusions of understanding in scientific research. *Nature, 627*, 49–58. https://doi.org/10.1038/s41586-024-07146-0
- Wang, H., et al. (2023). [Scientific discovery in the age of artificial intelligence](https://www.nature.com/articles/s41586-023-06221-2). *Nature, 620.*
- Krenn, M., et al. (2022). [On scientific understanding with artificial intelligence](https://www.nature.com/articles/s42254-022-00518-3). *Nature Reviews Physics, 4.*

*Also cited:* Nobel Prize Outreach (2024), The Nobel Prize in Physics 2024 and The Nobel Prize in Chemistry 2024, https://www.nobelprize.org; Stanford HAI (2026), *The AI Index 2026 Annual Report*, https://hai.stanford.edu/ai-index/2026-ai-index-report

---

### Chapter 2.2 — Health and Life Sciences

**Time:** 60 min · **Bloom's levels:** Remember → Understand → Evaluate

#### Introduction

For about 50 years, working out the shape of a single protein could take months or years of laboratory work. Then an AI system predicted the shapes of hundreds of millions of them. This chapter explains what happened, why it matters for medicine, and why "AI predicted" is not the same as "scientists confirmed." It then turns to clinical AI, where the gap between impressive test results and proven patient benefit is wider and the stakes are higher.

#### Lesson

[**Why protein shape matters.**](https://en.wikipedia.org/wiki/Protein_structure) Proteins do most of the work in living cells: they carry oxygen, fight infections and build tissue. A protein is a chain of amino acids that folds into a specific three-dimensional shape, and the shape determines what it does, much as the shape of a key determines which lock it opens. For decades, scientists have known that the sequence of amino acids largely determines the shape, but predicting the shape from the sequence remained one of biology's hardest problems. Experimental methods, such as X-ray crystallography, are accurate but slow and expensive: determining a single structure can take months to years of painstaking effort (Jumper et al., 2021).

[**AlphaFold.**](https://en.wikipedia.org/wiki/AlphaFold) In 2020, [Google DeepMind's](https://en.wikipedia.org/wiki/Google_DeepMind) AlphaFold2 entered CASP14, a blind competition in which predictors are judged against structures that experiments have measured but not yet published. The system predicted protein structures with accuracy competitive with experimental structures in a majority of cases and greatly outperformed other methods (Jumper et al., 2021). AlphaFold learned from databases of structures that scientists had measured over decades. This work was recognized by half of the 2024 Nobel Prize in Chemistry, shared by Demis Hassabis and John Jumper; the other half went to David Baker for computational protein design.

**From a method to a public resource.** DeepMind and the European Bioinformatics Institute released predicted structures in a free database. The release began with the human proteome and other model organisms (Tunyasuvunakool et al., 2021) and grew from roughly 300,000 structures in 2021 to more than 214 million by late 2023 (Varadi et al., 2024). Scientists who had never done structural biology could now look up a predicted shape in seconds. A later version, AlphaFold 3, extends predictions to complexes of proteins with DNA, RNA, small molecules and other partners (Abramson et al., 2024).

**Predictions are hypotheses.** AlphaFold reports a **confidence score** for each part of a protein. The human-proteome study shows how uneven confidence can be: before AlphaFold, only 17% of residues in human protein sequences were covered by an experimentally determined structure. The AlphaFold predictions covered 98.5% of human proteins, and 58% of residues received a confident prediction, of which 36% of all residues had very high confidence (Tunyasuvunakool et al., 2021). In other words, a large share of the human proteome was still predicted with low confidence, in regions that may be flexible, disordered or simply wrong. High-confidence regions are often very accurate and tell scientists where to look. They still need experimental validation before anyone builds a drug on them. On the claim ladder, the AlphaFold method sits high: it was tested blind and has since been checked against many experiments. An individual prediction, especially in a low-confidence region, is still a hypothesis until it is tested.

**AI in medicine: promise ahead of evidence.** AI is also used to read medical images, flag patients at risk and draft clinical notes. A landmark study trained a deep convolutional network on 129,450 clinical images covering 2,032 diseases and found that it matched 21 board-certified dermatologists at classifying skin lesions on biopsy-proven images (Esteva et al., 2017). Reviews describe real potential for faster image interpretation and less clerical work, and also real limits: bias, privacy and security concerns, and a lack of transparency (Topol, 2019). The question is whether a good result on a test set becomes benefit for patients.

The Stanford AI Index 2026 reports that the evidence is thin. In a review of more than 500 clinical AI studies, nearly half relied on exam-style questions rather than real patient data, and only about 5% used real clinical data. The same report notes that ambient tools that draft clinical notes were widely adopted in 2025, with physicians in some health systems reporting up to 83% less time spent writing notes. A separate clinical-AI review from Stanford and Harvard researchers (the *State of Clinical AI*, 2026) reports that clinicians sometimes followed incorrect AI recommendations even when the errors were detectable. So the picture is mixed: useful tools, uneven evidence, and a human-factors risk (over-reliance) that is not captured by accuracy figures.

**What to ask about any medical AI claim.** Was it tested on real patients, and on patients like the ones who will use it? Was it tested prospectively, in ordinary clinics, rather than only on a curated dataset? Did patients or clinicians do better with it than without it? Models trained on data from some hospitals or groups may work less well for others, a theme that returns in Module 4.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** What did AlphaFold predict, and roughly how many predictions are in the public database?
2. **Explain — Understand.** Using the lock-and-key idea, explain in two sentences why a protein's shape matters.
3. **Explore — Apply.** Search the [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/) for a protein you have heard of (for example, insulin or hemoglobin). Note how the structure is colored by confidence.
4. **Interpret — Analyze.** In the structure you found, which regions have low confidence? Why does that matter for a scientist who wants to design a drug that binds to that protein?
5. **Judge a headline — Evaluate.** A headline reads: "AI Cures Disease by Solving Protein Folding." Using this chapter, write three sentences on what is accurate and what is overstated, and place the claim on the claim ladder.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** The three-dimensional structures of proteins; more than 200 million predictions (214 million as of 2023).
- **Exercise 4:** Low-confidence regions are uncertain; designing a drug around them without experiments could waste time and money.
- **Exercise 5:** Accurate: AlphaFold transformed structure prediction and was validated blind. Overstated: prediction is not a cure; drugs require experiments and clinical trials.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [The Nobel Prize in Chemistry 2024 — Popular information](https://www.nobelprize.org/prizes/chemistry/2024/popular-information/) — Royal Swedish Academy of Sciences | Official explainer · about 12 min | Authoritative, accessible account of both halves of the prize |
| Optional | [AlphaFold Protein Structure Database](https://alphafold.ebi.ac.uk/) — EMBL-EBI and Google DeepMind | Free public database | Explore predicted structures and their confidence scores |
| Optional | [AlphaFold — The Most Useful Thing AI Has Ever Done](https://www.youtube.com/watch?v=P_fHJIYENdI) — Veritasium | Video · 25 min | Widely viewed explainer of AlphaFold and protein design |
| Advanced | Jumper et al., "Highly accurate protein structure prediction with AlphaFold," *Nature* 596, 583–589 (2021), [doi:10.1038/s41586-021-03819-2](https://doi.org/10.1038/s41586-021-03819-2) | Peer-reviewed | The landmark paper; read the abstract and Figure 1 |
| Advanced | Topol, "High-performance medicine: the convergence of human and artificial intelligence," *Nature Medicine* 25, 44–56 (2019), [doi:10.1038/s41591-018-0300-7](https://doi.org/10.1038/s41591-018-0300-7) | Peer-reviewed review | A highly cited overview of AI in clinical medicine |

#### Quiz 2.2 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What problem did AlphaFold address?
- A. Sequencing the human genome
- B. Predicting a protein's three-dimensional shape from its amino-acid sequence
- C. Designing new vaccines automatically
- D. Diagnosing diseases from X-ray images

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** The human genome was sequenced earlier, by other methods.
- **B — Correct.** AlphaFold predicts protein structures from sequences, a problem that had challenged biologists for more than 50 years.
- **C — Incorrect.** Structures can help vaccine research, but AlphaFold does not design vaccines on its own.
- **D — Incorrect.** Medical image diagnosis is a different application of AI.

</details>

**Q2. (Understand)** Why does a protein's shape matter?
- A. Shape determines the protein's color under a microscope
- B. Proteins with any shape behave identically
- C. Shape matters only for proteins found in plants
- D. Shape determines function, much as a key's shape determines which lock it opens

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Function, not color, is the reason shape matters.
- **B — Incorrect.** Different shapes lead to different functions.
- **C — Incorrect.** Shape matters for proteins in all living things, including humans.
- **D — Correct.** How a protein folds determines what it can bind to and do, which is why structures help drug discovery.

</details>

**Q3. (Understand)** Why are AlphaFold's predictions described as hypotheses?
- A. They are often accurate but still need experimental confirmation, especially in low-confidence regions
- B. They are always wrong
- C. They have never been compared with experiments
- D. They are written by students rather than scientists

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Predictions guide research efficiently, but experiments confirm them before high-stakes use.
- **B — Incorrect.** Many predictions are highly accurate; the point is that accuracy varies and must be checked.
- **C — Incorrect.** AlphaFold was tested against experimentally determined structures in the CASP competition.
- **D — Incorrect.** Authorship has nothing to do with why predictions are hypotheses.

</details>

**Q4. (Apply)** A structure in the AlphaFold database shows one region with very low confidence. What should a researcher conclude?
- A. The low-confidence region is definitely disordered and can be ignored
- B. The whole prediction is useless
- C. That region is uncertain and should not be relied on without further evidence
- D. Confidence scores are decorative and can be ignored

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Low confidence can mean flexibility or a poor prediction; it does not prove either.
- **B — Incorrect.** High-confidence regions can still be very useful.
- **C — Correct.** Confidence scores tell researchers which parts of a prediction to trust and which to test.
- **D — Incorrect.** Confidence scores are one of the most important parts of the output.

</details>

**Q5. (Analyze)** The AI Index 2026 reports that, in a review of more than 500 clinical AI studies, only about 5% used real clinical data. What is the most reasonable conclusion?
- A. Clinical AI has been proven safe for all patients
- B. Strong test results often come from exam-style or simulated data, so real-world benefit to patients is much less established
- C. Real patient data is never needed to evaluate medical tools
- D. AI should never be used in medicine

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Limited real-patient testing means safety and benefit are not yet established.
- **B — Correct.** Evidence from tests and simulations is a starting point; patient outcomes are what ultimately matter.
- **C — Incorrect.** Real-world evaluation is essential for any medical tool.
- **D — Incorrect.** The finding calls for better evidence, not a ban.

</details>

#### Highly cited publications mentioned in this lesson

- Jumper, J., et al. (2021). Highly accurate protein structure prediction with AlphaFold. *Nature, 596*, 583–589. https://doi.org/10.1038/s41586-021-03819-2
- Tunyasuvunakool, K., et al. (2021). [Highly accurate protein structure prediction for the human proteome](https://www.nature.com/articles/s41586-021-03828-1). *Nature, 596.*
- Varadi, M., et al. (2024). [AlphaFold Protein Structure Database in 2024: Providing structure coverage for over 214 million protein sequences](https://pmc.ncbi.nlm.nih.gov/articles/PMC10767828/). *Nucleic Acids Research, 52*(D1), D368–D375. https://doi.org/10.1093/nar/gkad1011
- Abramson, J., et al. (2024). [Accurate structure prediction of biomolecular interactions with AlphaFold 3](https://www.nature.com/articles/s41586-024-07487-w). *Nature, 630.*
- Esteva, A., et al. (2017). [Dermatologist-level classification of skin cancer with deep neural networks](https://www.nature.com/articles/nature21056). *Nature, 542.*
- Topol, E. J. (2019). [High-performance medicine: The convergence of human and artificial intelligence](https://www.nature.com/articles/s41591-018-0300-7). *Nature Medicine, 25*, 44–56. https://doi.org/10.1038/s41591-018-0300-7

*Also cited:* [Stanford HAI (2026), *The AI Index 2026 Annual Report*](https://hai.stanford.edu/ai-index/2026-ai-index-report) ([Medicine chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/medicine)); Brodeur, P., Goh, E., Rodman, A., & Chen, J. H. (2026), [*The State of Clinical AI*](https://pmc.ncbi.nlm.nih.gov/articles/PMC13629876/), ARISE network (as summarized by Stanford Medicine, January 2026).

---

### Chapter 2.3 — Society and the Humanities

**Time:** 60 min · **Bloom's levels:** Understand → Analyze → Evaluate

#### Introduction

Can an AI read a book that no one has been able to open for nearly 2,000 years? Can it answer a survey on your behalf? This chapter looks at two very different uses of AI outside the natural sciences: recovering ancient texts, and simulating the people that social scientists study. One shows AI extending what scholars can do; the other shows where it cannot stand in for the people a study is about.

#### Lesson

**Reading the [Herculaneum scrolls](https://en.wikipedia.org/wiki/Herculaneum_papyri).** When Mount Vesuvius erupted in 79 AD, it buried a library of papyrus scrolls in the Roman town of Herculaneum and carbonized them. The scrolls are so fragile that unrolling them destroys them. In March 2023, the **Vesuvius Challenge**, an open global competition launched by Nat Friedman, Daniel Gross and the computer scientist Brent Seales, offered prizes for reading them without opening them. Contestants combined high-resolution X-ray scans, software that virtually "unrolls" the scrolls (a step called *segmentation*), and machine-learning models trained to detect the faint traces of carbon ink (*ink detection*).

In October 2023, Luke Farritor won the First Letters Prize for detecting a Greek word meaning "purple." The Grand Prize, announced on 5 February 2024, required four passages of 140 characters each with at least 85% of characters recoverable. It went to a team of three students, Youssef Nader, Luke Farritor and Julian Schilliger, whose submission recovered more than 2,000 characters across 15 columns of text, an estimated 5% of the scroll. Papyrologists, the specialists in ancient texts, assessed the submissions; the passages discuss music, food and how to enjoy life's pleasures. In June 2026, the project announced that an entire scroll, PHerc. 1667, had been virtually unwrapped and read end to end without being opened, and offered a $1 million prize for the next full reading.

**People remain essential.** Machine learning found the ink, but papyrologists read, checked and interpreted the passages. The challenge was an open competition with a clear, checkable target (specific passages, with expert judging), and its results were reviewed by independent experts. AI extended what scholars could see; it did not replace their expertise. Note also that the readings are fragmentary where the papyrus is damaged: the claim is "read with gaps," not "fully recovered."

**"Silicon samples" in social science.** Surveys are expensive and slow, so researchers have tested whether language models can stand in for human respondents, an idea called **silicon samples**. An influential 2023 study (Argyle et al.) conditioned the GPT-3 model on thousands of sociodemographic backstories drawn from real survey participants. The authors found that the model's biases are "fine-grained and demographically correlated," so that, with proper conditioning, it could emulate response patterns from many subgroups. They called this property *algorithmic fidelity* and argued that such models could become a tool for studying humans and society.

A careful follow-up (Bisbee et al., 2024) tested the idea against a real benchmark. The authors prompted ChatGPT (version 3.5 Turbo) to adopt personas based on real respondents in the 2016 and 2020 American National Election Studies, and asked questions that mirrored the survey's feeling-thermometer items about social and political groups. They found:

- **Averages looked similar, but the details did not.** At the coarsest level, synthetic opinions resembled human ones, but there was far less variation in the synthetic responses than in the real surveys.
- **Different conclusions.** When they ran a typical analysis (regressing responses on demographic attributes), 48% of the coefficients from the synthetic data were statistically significantly different from those estimated using the real survey data.
- **Instability.** Results changed with small differences in prompt wording and with the model, and they changed over a three-month period.

The authors concluded that the findings raise serious concerns about the quality, reliability and reproducibility of synthetic survey data. A 2025 commentary generalizes the worry: if researchers rely on "AI surrogates" in place of human participants, they risk narrowing who and what gets studied and creating illusions of generalizability, believing that findings apply more widely than they do (Crockett et al., 2025).

**The lesson.** AI can extend research methods, as with the scrolls, but it cannot replace the people a study is about. When a model "answers for" a group, it reproduces patterns in its training data, including stereotypes, rather than the views of real individuals. The same logic applies at work: an AI-simulated "customer" can help you draft better survey questions, but it cannot tell you what your actual customers think.

| | Scroll reading | Silicon samples |
|---|---|---|
| What AI does | Detects a faint signal in physical data | Produces text that imitates people |
| What checks it | Expert papyrologists; a clear target | Comparison with a real survey |
| Result | Real new knowledge, with gaps | Plausible but unstable stand-ins |
| Role of people | Interpreters and judges | Their views are what the study is about |

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** What three technologies did the Vesuvius Challenge combine to read the scrolls?
2. **Explain — Understand.** In two sentences, explain why papyrologists were still essential after the machine-learning models found the ink.
3. **Try it — Apply.** Ask your AI tool to answer the survey question "How do you feel about working from home?" as two very different personas, for example a 24-year-old new graduate in a small apartment and a 52-year-old manager with two school-age children. Record both answers.
4. **Compare — Analyze.** Compare the two answers from exercise 3 with how real people you know vary in their opinions. Do the AI answers sound like individuals or like stereotypes? What is missing?
5. **Decide — Evaluate.** Your team wants to save time by using AI "respondents" instead of surveying staff or customers about a new service. Write a three-sentence recommendation, using evidence from this chapter. When, if ever, would AI personas be useful?

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** High-resolution X-ray scanning, virtual unrolling (segmentation) software, and machine-learning ink detection.
- **Exercise 4:** AI personas often sound generic or stereotyped and lack the surprising, mixed views of real people.
- **Exercise 5:** A strong answer cites low variation, prompt sensitivity and the fact that the goal is to learn what *your* people think. A modest use is drafting or pre-testing survey questions, never replacing the survey.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Vesuvius Challenge 2023 Grand Prize awarded: we can read the first scroll!](https://scrollprize.org/grandprize) — Vesuvius Challenge | Project announcement with images · about 10 min | First-hand account of how machine learning and expert review worked together |
| Optional | [An entire Herculaneum scroll has been read for the first time](https://scrollprize.org/firstscroll) — Vesuvius Challenge | Project announcement · 2026 | The 2026 milestone |
| Optional | Bisbee et al., "Synthetic Replacements for Human Survey Data? The Perils of Large Language Models," *Political Analysis* 32(4), 401–416 (2024), [doi:10.1017/pan.2024.5](https://doi.org/10.1017/pan.2024.5) | Peer-reviewed | A careful test of AI "survey respondents"; read the abstract and conclusion |
| Advanced | Argyle et al., "Out of One, Many: Using Language Models to Simulate Human Samples," *Political Analysis* 31(3), 337–351 (2023), [doi:10.1017/pan.2023.2](https://doi.org/10.1017/pan.2023.2) | Peer-reviewed | The more optimistic study that introduced "silicon samples" |
| Advanced | Crockett et al., [AI surrogates and illusions of generalizability in cognitive science](https://www.sciencedirect.com/science/article/pii/S1364661325002517), *Trends in Cognitive Sciences* (2025) | Peer-reviewed commentary | A short argument about the risks of replacing human participants |

#### Quiz 2.3 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What made the Herculaneum scrolls so hard to read?
- A. They were carbonized by the eruption of Vesuvius and are too fragile to unroll
- B. They were written in an unknown language
- C. They were stored in a private collection that scholars could not access
- D. They were written in invisible ink on purpose

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** The eruption carbonized the scrolls; physically unrolling them destroys them, so scholars needed a non-invasive approach.
- **B — Incorrect.** The text is ancient Greek, a well-studied language.
- **C — Incorrect.** Access was not the main barrier; physical fragility was.
- **D — Incorrect.** The ink was ordinary carbon ink that is hard to distinguish from carbonized papyrus in scans.

</details>

**Q2. (Understand)** What role did human experts play in the Vesuvius Challenge?
- A. None; the AI read and translated the text on its own
- B. They only provided funding
- C. Papyrologists assessed, read and interpreted the text revealed by the models
- D. They wrote the text that the AI then found

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** The models detected ink; they did not read or interpret Greek philosophy.
- **B — Incorrect.** Scholars were central to the scientific work, not just funders.
- **C — Correct.** Expert review turned detected ink into verified readings.
- **D — Incorrect.** The text is ancient; no one wrote it for the challenge.

</details>

**Q3. (Understand)** What are "silicon samples"?
- A. Rock samples collected for computer-chip manufacturing
- B. Language-model responses used in place of answers from real human survey respondents
- C. A type of statistical sampling taught in introductory courses
- D. Data stored on silicon-based hard drives

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** The term is a metaphor for AI-generated respondents, not geology.
- **B — Correct.** Researchers prompt models with demographic profiles and treat the answers as if they came from people.
- **C — Incorrect.** It is not a standard sampling method; it is a recent and contested idea.
- **D — Incorrect.** The term refers to simulated respondents, not storage hardware.

</details>

**Q4. (Analyze)** Bisbee and colleagues compared model-generated survey answers with a real national election study. Which finding best explains why the model answers were not a reliable substitute?
- A. The model refused to answer political questions
- B. The model answers were identical to real people's answers
- C. The model was too slow to be useful
- D. The model answers showed far less variation than real people's, led to different regression conclusions, and changed with prompt wording and over time

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The model did answer; the problem was the quality of its answers.
- **B — Incorrect.** If the answers had matched, the authors would have reached a more positive conclusion.
- **C — Incorrect.** Speed is the main attraction of silicon samples, not the problem.
- **D — Correct.** Low variation, different inferences, sensitivity to wording and instability over time make the results unreliable for research.

</details>

**Q5. (Evaluate)** A marketing team proposes replacing a customer survey with AI-simulated customers to save money. What is the strongest objection?
- A. Simulated answers reproduce patterns from training data, including stereotypes, rather than what the actual customers think
- B. AI cannot write in complete sentences
- C. Surveys are illegal without AI
- D. Simulated customers are always more negative than real ones

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** The purpose of a survey is to learn about specific real people; a model can only produce plausible, averaged-out answers.
- **B — Incorrect.** Writing quality is not the issue; representativeness is.
- **C — Incorrect.** There is no such legal requirement.
- **D — Incorrect.** Research found low variation and instability, not a consistent negative bias.

</details>

#### Highly cited publications mentioned in this lesson

- Argyle, L. P., Busby, E. C., Fulda, N., Gubler, J. R., Rytting, C., & Wingate, D. (2023). Out of one, many: Using language models to simulate human samples. *Political Analysis, 31*(3), 337–351. https://doi.org/10.1017/pan.2023.2
- Bisbee, J., Clinton, J. D., Dorff, C., Kenkel, B., & Larson, J. M. (2024). Synthetic replacements for human survey data? The perils of large language models. *Political Analysis, 32*(4), 401–416. https://doi.org/10.1017/pan.2024.5
- Crockett, M. J., et al. (2025). [AI surrogates and illusions of generalizability in cognitive science](https://www.sciencedirect.com/science/article/pii/S1364661325002517). *Trends in Cognitive Sciences.*

*Also cited:* Vesuvius Challenge (2024, February 5), "Vesuvius Challenge 2023 Grand Prize awarded: we can read the first scroll!", https://scrollprize.org/grandprize; Vesuvius Challenge (2026, June), "An entire Herculaneum scroll has been read for the first time," https://scrollprize.org/firstscroll


---

### Chapter 2.4 — Work and the Planet

**Time:** 60 min · **Bloom's levels:** Understand → Analyze → Evaluate

#### Introduction

If an AI tool makes you a faster writer, who benefits most: the strongest writers or the weakest? And can AI forecast the weather better than the world's best physics-based models? This chapter looks at two areas where carefully designed studies give clear, and sometimes surprising, answers. It also teaches a reading skill that applies everywhere in this course: how to tell what a study measured from what a headline says it proved.

#### Lesson

**AI and productivity: field and lab evidence.** You met some of these studies in Chapter 1.5. Here the goal is to read them as evidence.

- **Professional writing.** In a preregistered online experiment published in *Science*, 453 college-educated professionals completed occupation-specific, incentivized writing tasks, and half were randomly given access to ChatGPT. Time taken fell by 40% and rated quality rose by 18%. Inequality between workers decreased. Workers exposed to ChatGPT were twice as likely to report using it in their real jobs two weeks later, and 1.6 times as likely two months later (Noy & Zhang, 2023).
- **Customer support.** A study of 5,172 customer-support agents at a large software company used the staggered introduction of an AI assistant to estimate its effect. The published version reports that the assistant raised issues resolved per hour by roughly 15% on average. Less experienced and lower-skilled agents improved in both speed and quality, whereas the most experienced agents saw small gains in speed and small declines in quality (Brynjolfsson, Li & Raymond, 2025). The working-paper version of this study reported a 14% average gain and a 34% gain for novices; the published version revised the estimates while keeping the pattern. When you see a precise figure for a study, check which version it comes from.
- **Software development.** Three randomized field experiments at Microsoft, Accenture and a Fortune 100 company gave a random subset of developers an AI coding assistant. Combining 4,867 developers, the authors estimate a 26.08% increase in completed tasks (standard error 10.3%), and report that less experienced developers adopted the tool more and gained more (Cui et al., 2026).

Two patterns repeat across these studies: **gains are largest for less experienced workers**, and **gains are smaller or negative where the task is complex or outside the tool's strengths**, which echoes the jagged frontier (Chapter 1.5; Dell'Acqua et al., 2026).

**How to read an effect size.** The software study offers a lesson in humility. The authors note that each experiment is noisy and results vary across experiments. A standard error of 10.3 percentage points on an estimate of 26 means the plausible range is wide: as a rough rule of thumb (approximate, assuming a normal distribution), 26 ± 2 × 10 spans about 6% to 46%. "AI makes developers 26% more productive" is therefore a less accurate summary than "likely a meaningful gain, size uncertain." When a headline gives one precise number, ask for the range.

**What these studies do not measure.** They measure speed, output counts and rated quality on defined tasks, over short periods. They do not measure whether workers keep their skills, whether work is more accurate over the long run, or what happens to wages and jobs (Module 4). A study of nearly a thousand high school mathematics students found that unrestricted access to a general-purpose AI tutor improved practice performance but reduced later performance without the tool, whereas a version designed with learning safeguards largely avoided the harm (Bastani et al., 2025). Performance with a tool is not the same as capability without it. Module 3 returns to this under the name cognitive offloading.

**AI weather forecasting.** Traditional weather forecasts come from physics-based models that run on supercomputers. Machine-learning models now match or beat them on many measures.

- [**GraphCast**](https://deepmind.google/blog/graphcast-ai-model-for-faster-and-more-accurate-global-weather-forecasting/) (Google DeepMind) is a machine-learning model trained directly on decades of reanalysis data. It produces a 10-day global forecast at 0.25° resolution in under a minute on a single Google Cloud TPU, and the authors report that it outperformed the most accurate operational deterministic system on 90% of 1,380 verification targets (Lam et al., 2023).
- [**GenCast**](https://deepmind.google/blog/gencast-predicts-weather-and-the-risks-of-extreme-conditions-with-sota-accuracy/) extends the idea to probabilistic forecasts. Weather cannot be predicted perfectly, so forecasters run *ensembles*, many forecasts showing a range of possible outcomes. GenCast generates 15-day ensembles. Trained on four decades of data up to 2018 and tested on data from 2019, it was more accurate than the European Centre for Medium-Range Weather Forecasts' ensemble system (ENS) on 97.2% of 1,320 combinations of variables and lead times. A forecast takes about 8 minutes on a single TPU, compared with hours on a supercomputer for traditional ensembles (Price et al., 2025).

**Built on decades of public science.** These AI models learned from decades of reanalysis data, which are historical weather records reconstructed by physics-based models from observations collected by public weather services. They also need the current state of the atmosphere, produced by traditional systems, as their starting point. The developers themselves note that traditional models remain essential for this work. AI forecasting builds on, rather than replaces, the public scientific infrastructure behind it.

**Reading the weather result critically.** A result on 97.2% of targets is strong, but ask what remains: the test covered one held-out year, so extreme or rare events deserve ongoing evaluation; averages hide cases that matter most to a person planning for a storm; and performance on new data, years later, is what ultimately builds trust. On the claim ladder, both weather models are well-tested rung-1 and rung-2 results, with real-world validation accumulating as forecasts are used.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** In the Noy and Zhang study, roughly how much did ChatGPT users' time fall, and how much did rated quality rise?
2. **Explain — Understand.** In two sentences, explain why the largest productivity gains went to less experienced workers.
3. **Compare forecasts — Apply.** Compare a weather forecast from an app you use with your national weather service (for example, the U.S. National Weather Service at [weather.gov](https://www.weather.gov/)) for tomorrow. Note any differences. Then write down what you would want to know about the app's forecast method before relying on it for an important decision.
4. **Read an effect size — Analyze.** The software-developer study reports a 26.08% increase with a standard error of 10.3%. (a) Roughly what range of increases is plausible? (b) Why does a wide range matter for a manager deciding whether to buy the tool? (c) Name two outcomes the study did not measure.
5. **Judge — Evaluate.** For an important outdoor decision, such as a field trip or a construction pour, which forecast source would you trust, and why? Use the Source and Stakes steps of SEATS, and say what you would do if two sources disagreed.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** About 40% less time and about 18% higher rated quality.
- **Exercise 2:** AI tools can supply the patterns and phrasing that experienced workers already know, so novices have more room to improve; the tool captures and spreads practices of more able workers.
- **Exercise 4:** (a) Roughly 6% to 46% using two standard errors. (b) A wide range means the true benefit might be modest or large; a decision should not rest on the single central number. (c) Examples: skill growth, code quality over time, long-term maintenance, wages, hiring.
- **Exercise 5:** A strong answer names the official source, notes both forecasts' track records, and tells you to take the more cautious action when stakes are high.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Noy & Zhang, [The productivity effects of generative artificial intelligence](https://cepr.org/voxeu/columns/productivity-effects-generative-artificial-intelligence) — VoxEU (CEPR) | Policy column by the study authors · 2023 · about 10 min | A short, readable account of their *Science* experiment |
| Optional | [GenCast predicts weather and the risks of extreme conditions with state-of-the-art accuracy](https://deepmind.google/discover/blog/gencast-predicts-weather-and-the-risks-of-extreme-conditions-with-sota-accuracy/) — Google DeepMind | Company announcement (press tier) · 2024 | A plain-language account of the method; compare its claims with the paper |
| Optional | [The 2026 AI Index Report, Economy chapter](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) — Stanford HAI | Institutional report | Summary of productivity studies across industries |
| Advanced | Price et al., "Probabilistic weather forecasting with machine learning," *Nature* 637, 84–90 (2025), [doi:10.1038/s41586-024-08252-9](https://doi.org/10.1038/s41586-024-08252-9) | Peer-reviewed | GenCast; read the abstract and introduction |
| Advanced | Brynjolfsson, Li & Raymond, ["Generative AI at Work"](https://academic.oup.com/qje/article/140/2/889/7990658), *Quarterly Journal of Economics* 140(2), 889–942 (2025) | Peer-reviewed | Field evidence from more than 5,000 customer-support agents |

#### Quiz 2.4 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** In the writing experiment by Noy and Zhang, what happened when professionals used ChatGPT?
- A. They wrote more slowly but with fewer errors
- B. Only the strongest writers improved
- C. Quality fell while speed increased
- D. Time fell by about 40%, and rated quality rose about 18%

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Participants became faster, not slower.
- **B — Incorrect.** Inequality between workers decreased, so weaker writers gained more.
- **C — Incorrect.** Rated quality rose along with speed.
- **D — Correct.** The study found gains in both speed and rated quality on its writing tasks.

</details>

**Q2. (Understand)** Across the writing and customer-support studies, which workers tended to gain most from AI assistance?
- A. The most experienced, highest-performing workers
- B. Less experienced or less skilled workers
- C. Workers who did not use the AI tool
- D. Managers rather than front-line workers

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** The most experienced agents gained little in speed and saw small declines in quality in the customer-support study.
- **B — Correct.** Both studies found the largest gains among novices and lower performers.
- **C — Incorrect.** Non-users did not receive the tool's benefits.
- **D — Incorrect.** Both studies focused on front-line work.

</details>

**Q3. (Understand)** Why do AI weather models still depend on traditional, physics-based weather science?
- A. They are not allowed to make forecasts without government approval
- B. They only forecast temperature, not rain or wind
- C. They were trained on decades of data reconstructed by physics-based models, and they rely on traditional systems for the current state of the atmosphere
- D. They are slower than traditional models

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** The dependence is scientific, not legal.
- **B — Incorrect.** Models such as GenCast forecast many variables, including wind and surface and atmospheric conditions.
- **C — Correct.** AI forecasting builds on the data and infrastructure created by decades of public weather science.
- **D — Incorrect.** AI models are much faster once trained.

</details>

**Q4. (Analyze)** A software study reports a 26% productivity gain with a standard error of about 10 percentage points. What is the best interpretation?
- A. Developers will gain exactly 26% in every company
- B. The gain is probably meaningful, but the plausible range is wide, so the size is uncertain
- C. The result is worthless because it is not exactly 26%
- D. The tool makes developers worse, because the standard error is positive

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** An estimate is not a guarantee; the standard error shows how much it could vary.
- **B — Correct.** A rough range of about 6% to 46% means a real gain is likely, but the amount is uncertain.
- **C — Incorrect.** An uncertain estimate can still be useful evidence when read with its range.
- **D — Incorrect.** The standard error measures uncertainty, not direction of effect.

</details>

**Q5. (Evaluate)** A company cites the writing study to claim that "AI makes every worker better at everything." What is the strongest critique?
- A. The study measured speed and rated quality on defined writing tasks, so it says little about complex reasoning tasks or long-term skills
- B. The study was too old to matter
- C. The study included no one who used ChatGPT
- D. The study proved AI makes people worse

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** The claim generalizes far beyond what was measured; other evidence shows gains shrink on complex reasoning, can turn negative outside the frontier, and that performance with a tool differs from skill without it.
- **B — Incorrect.** Age alone does not invalidate a study; the problem is overgeneralization.
- **C — Incorrect.** One group did use ChatGPT; that was the treatment.
- **D — Incorrect.** The study found gains on its tasks, not losses.

</details>

#### Highly cited publications mentioned in this lesson

- Noy, S., & Zhang, W. (2023). Experimental evidence on the productivity effects of generative artificial intelligence. *Science, 381*(6654), 187–192. https://doi.org/10.1126/science.adh2586
- Brynjolfsson, E., Li, D., & Raymond, L. R. (2025). Generative AI at work. *The Quarterly Journal of Economics, 140*(2), 889–942. (Working paper version: NBER Working Paper 31161, 2023. https://doi.org/10.3386/w31161)
- Cui, K. Z., Demirer, M., Jaffe, S., Musolff, L., Peng, S., & Salz, T. (2026). The effects of generative AI on high-skilled work: Evidence from three field experiments with software developers. *Management Science.* https://doi.org/10.1287/mnsc.2025.00535
- Dell'Acqua, F., et al. (2026). Navigating the jagged technological frontier: Field experimental evidence of the effects of artificial intelligence on knowledge worker productivity and quality. *Organization Science.* https://doi.org/10.1287/orsc.2025.21838
- Bastani, H., et al. (2025). [Generative AI without guardrails can harm learning: Evidence from high school mathematics](https://www.pnas.org/doi/abs/10.1073/pnas.2422633122). *Proceedings of the National Academy of Sciences.*
- Lam, R., et al. (2023). Learning skillful medium-range global weather forecasting. *Science, 382*(6677), 1416–1421. https://doi.org/10.1126/science.adi2336
- Price, I., et al. (2025). Probabilistic weather forecasting with machine learning. *Nature, 637*, 84–90. https://doi.org/10.1038/s41586-024-08252-9

---

### Chapter 2.5 — When AI-Based Science Fails

**Time:** 60 min · **Bloom's levels:** Understand → Apply → Evaluate

#### Introduction

A study reports that AI predicts a disease, a conflict or a market crash with 95% accuracy. What would you need to know before believing it? This chapter explains the most common way AI-based research goes wrong, why peer review does not always catch it, and the warning signs you can look for even without technical training. It is the most directly useful chapter in the module, because it equips you to read any AI claim you meet at work or in the news.

#### Lesson

[**Data leakage.**](https://en.wikipedia.org/wiki/Leakage_(machine_learning)) To know whether a model works, researchers test it on data it has not seen during training, the **test set**. **Data leakage** happens when information from outside the training data, typically from the test set, slips into the training process, so the model is partly tested on answers it has already seen. It is like a student who sees the exam questions in advance: the score looks impressive but says little about real ability. Leakage can be subtle. It occurs, for example, when the same patient appears in both training and test data, when data are split in a way that ignores time, or when the model is given information that would not be available at the time of a real prediction.

**How common is it?** Researchers at Princeton (Kapoor & Narayanan, 2023) surveyed reviews of machine-learning-based research in many fields. They found 22 papers across 17 fields that document leakage, collectively affecting at least **294 papers**. The authors stress that this is a lower bound, not a systematic count. They also provide a taxonomy of eight types of leakage and propose "model info sheets," a checklist in which authors document why their model is free from each type. In one case study on predicting civil wars, they found that papers claiming complex machine-learning models outperformed older statistical methods could not be reproduced once leakage was corrected, and the complex models did not perform substantively better than a decades-old logistic regression.

**Why headline numbers mislead even without leakage.** Accuracy alone can be meaningless. Suppose 1 patient in 100 has a disease. A "model" that labels everyone healthy is 99% accurate and finds no one who is sick. A claimed accuracy figure should come with the base rate, with sensitivity (what share of the sick were found), and with a comparison to a simple baseline, such as the older method or a rule of thumb.

**Benchmark contamination.** A related problem affects language models: if the questions in a public test (a benchmark) appear in the model's training data, a high score may reflect memorization rather than ability. It is one more reason to test AI on your own tasks (Chapter 1.5, and Module 3). Chapter 2.1 gave a hint of the same issue from another side: scoring above an expert baseline on exam questions says little about whether a system can replicate real research.

**Why many findings fail even when everyone is honest.** In an influential 2005 essay, John Ioannidis argued that the probability that a research claim is true depends on factors such as study power, bias, the number of other studies on the question, and the ratio of true to false relationships being tested in a field. A finding is less likely to be true when studies are small, effects are small, many relationships are tested with flexible designs, and many teams chase statistical significance (Ioannidis, 2005). AI adds new flexibility (model choices, data splits, tuning), and so adds new opportunities for results that look better than they are.

**Peer review is not a guarantee.** Many leaky studies passed peer review. Reviewers usually judge the text, not the code, and they typically do not rerun the analysis or re-split the data. Peer review lowers the risk of error; it does not remove it. At the same time, peer review is not worthless: it screens out many weak papers, and it is the best first filter available. The right stance is to use the evidence tiers as a starting point and then check the specific warning signs.

**Warning signs anyone can check.**

| Warning sign | What to ask |
|---|---|
| No independent test data | Was the model tested on truly new data, ideally from a different time, place or group of people? |
| Results that seem too good | Is the accuracy far above what experts in the field consider possible? |
| Accuracy without context | What is the base rate? How many positives were found and missed? |
| Headline stronger than the paper | Does the paper itself make the same claim as the news story? |
| No stated limitations | Do the authors explain what their results do *not* show? |
| No comparison with simple methods | Did the AI beat a basic, older approach? |
| Not reproducible | Are the code, data or a detailed description available for others to check? |

These warning signs map directly onto the **Evidence**, **Alternatives** and **Test** steps of SEATS. Sorting them by claim-ladder rung also helps: the first three questions test rung 1, reproducibility tests rung 2, and independent real-world use tests rung 3.

#### Exercises (about 4–5 minutes each)

1. **Define — Remember.** Define data leakage in one sentence, and give one example of how it can happen.
2. **Explain — Understand.** Explain data leakage to a friend or colleague using an exam analogy of your own.
3. **Spot it — Apply.** A model predicts which employees will resign. It is trained and tested on the same group of employees, randomly split, and one input is "has submitted a resignation letter." Identify the source of leakage and explain why the accuracy will look better than it should.
4. **Do the arithmetic — Analyze.** In a population of 1,000 people, 10 have a condition. Model A labels everyone healthy. Model B finds 8 of the 10 sick people but also wrongly flags 40 healthy people. (a) What is Model A's accuracy? (b) What is Model B's accuracy? (c) Which model is more useful for catching the condition, and what does this say about quoting accuracy alone?
5. **Weigh it — Evaluate.** Someone says, "This study is peer-reviewed, so it must be correct." Write a three-sentence response using this chapter, including one thing you would check next.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** When information from outside the training data, such as from the test data, slips into training, making results look better than they are. Examples: the same person in training and test sets; using a feature known only after the outcome.
- **Exercise 3:** A resignation letter is effectively the outcome itself, so using it as an input leaks the answer; the model will look accurate but cannot predict resignations in advance.
- **Exercise 4:** (a) 990 correct of 1,000 = 99.0%. (b) Of the 990 healthy people, 40 are wrongly flagged, so 950 are correctly labeled healthy; adding the 8 sick people found gives 958 correct of 1,000 = 95.8%. (c) Model B is far more useful for catching the condition even though its accuracy is lower; accuracy alone hides this.
- **Exercise 5:** Peer review lowers the risk of error but does not guarantee correctness; leaky studies have passed review; check independent testing, baseline comparisons and whether the headline matches the paper.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Could machine learning fuel a reproducibility crisis in science?](https://www.nature.com/articles/d41586-022-02035-w) — *Nature* News | Science journalism · 2022 · about 10 min | Accessible account of the leakage problem, with responses from other researchers |
| Optional | [Reproducibility Crisis in Machine Learning-Based Science](https://www.youtube.com/watch?v=hfK-fMGTI3M) — Sayash Kapoor | Recorded talk · 2022 | The lead author explains leakage and the civil-war case |
| Optional | Ioannidis, [Why Most Published Research Findings Are False](https://doi.org/10.1371/journal.pmed.0020124), *PLoS Medicine* 2(8), e124 (2005) | Peer-reviewed essay | A classic argument about bias and base rates; read the summary and the corollaries |
| Advanced | Kapoor & Narayanan, "Leakage and the reproducibility crisis in machine-learning-based science," *Patterns* 4(9), 100804 (2023), [doi:10.1016/j.patter.2023.100804](https://doi.org/10.1016/j.patter.2023.100804) | Peer-reviewed | The full study; read the summary and the table of leakage types |

#### Quiz 2.5 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What is data leakage?
- A. When private data is stolen from a research lab
- B. When a model is trained on too little data
- C. When information from outside the training data, such as the test data, slips into training, making results look better than they are
- D. When a study is published before peer review

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** That is a data breach, a security problem rather than a research-design problem.
- **B — Incorrect.** Small datasets cause other problems, but that is not leakage.
- **C — Correct.** Leakage inflates measured performance because the model has, in effect, seen the answers.
- **D — Incorrect.** Publishing a preprint before review is common and is not leakage.

</details>

**Q2. (Understand)** Kapoor and Narayanan examined civil-war prediction. What did they find about papers claiming that complex machine-learning models beat older methods?
- A. The claims could not be reproduced once leakage was corrected, and the complex models were no substantively better than simple logistic regression
- B. The complex models became even more accurate after the correction
- C. The models stopped working entirely
- D. The models predicted every civil war correctly

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** The apparent advantage disappeared once the flawed data handling was corrected.
- **B — Incorrect.** Fixing leakage removes inflated performance; it does not add accuracy.
- **C — Incorrect.** The models still worked, but no better than simpler methods.
- **D — Incorrect.** No forecasting method predicts every civil war.

</details>

**Q3. (Understand)** Why might a language model's high score on a public benchmark be misleading?
- A. Benchmarks are always too easy
- B. The benchmark questions may have appeared in the model's training data, so the score can reflect memorization
- C. Benchmarks measure energy use, not ability
- D. High scores are never possible without cheating by the company

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Many benchmarks are very demanding; difficulty is not the issue here.
- **B — Correct.** This is benchmark contamination, a form of leakage specific to large models trained on internet-scale data.
- **C — Incorrect.** Benchmarks measure task performance.
- **D — Incorrect.** Contamination is often accidental, and high scores can be genuine.

</details>

**Q4. (Apply)** In a group of 1,000 people, 10 have a condition. A model labels everyone healthy. Which statement is correct?
- A. Its accuracy is 99%, yet it finds none of the people who have the condition
- B. Its accuracy is 10%
- C. It is the best possible model because its accuracy is high
- D. Its accuracy cannot be calculated

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** It is right for 990 of 1,000 people, but misses all 10 who have the condition. Accuracy alone can hide a useless model.
- **B — Incorrect.** 10% is the share with the condition, not the accuracy.
- **C — Incorrect.** A model that finds no one with the condition is not useful for its purpose.
- **D — Incorrect.** Accuracy is the share of correct labels, which is easy to compute here.

</details>

**Q5. (Evaluate)** Which statement about peer review is most accurate?
- A. Peer review guarantees that a study is correct
- B. Peer review lowers the risk of error, but studies affected by data leakage have passed it
- C. Peer review is useless and should be ignored
- D. Only preprints can contain errors

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Reviewers usually judge the text, not the code or data splits, so errors can slip through.
- **B — Correct.** Peer review is valuable evidence of quality but not proof; this is why it is the top tier, not a guarantee.
- **C — Incorrect.** Peer review catches many problems and remains an important quality signal.
- **D — Incorrect.** Errors appear in peer-reviewed papers as well as preprints.

</details>

#### Highly cited publications mentioned in this lesson

- Kapoor, S., & Narayanan, A. (2023). Leakage and the reproducibility crisis in machine-learning-based science. *Patterns, 4*(9), 100804. https://doi.org/10.1016/j.patter.2023.100804
- Ioannidis, J. P. A. (2005). Why most published research findings are false. *PLoS Medicine, 2*(8), e124. https://doi.org/10.1371/journal.pmed.0020124

***

Created: 11/04/2026 (C. Lizárraga) <br>
Updated: 12/09/2026 (C. Lizárraga) 
