# Module 4 — AI and Society

> **Guiding question:** Who benefits, who bears the costs, and how do we know?
> **Time:** about 8 hours (480 minutes) · **Bloom's focus:** Analyze → Evaluate
> **File:** Part 1 of 2 — Section 1 (Overview) and Section 2, Chapters 4.1–4.3. Part 2 (`Module_4_AI_and_Society_Part_2.md`) contains Chapters 4.4–4.5 and Sections 3 and 4.
> **Part of:** *AI Fundamentals: Using AI with Judgment* (see the Course Guide)
> **Currency note:** This module contains the most time-sensitive material in the course (labor-market data, laws, energy estimates). Facts are stated as of late October 2026; check the dates before relying on any figure.

---

## Section 1 — Overview

### Introduction

Modules 1–3 treated AI as a tool that you evaluate and use. This module widens the view to the world around the tool: what AI is doing to work and employment, to fairness in hiring, lending and health care, to the reliability of the information we read and see, to electricity, water and hardware, and to the laws that govern all of it. Whatever your field, you will meet these questions as an employee, a manager, a consumer, a citizen or a student, often through claims made by parties with something to gain.

The evidence here is harder to read than in earlier modules. Studies are recent and sometimes revised within months, companies disclose their own numbers, and laws change between one semester and the next. For that reason the module emphasizes skills that outlast any single statistic: separating what was measured from what a headline says, asking who is affected and how performance differs across groups, estimating with ranges and stated assumptions, and tracing a claim to its source. The **SEATS check** is under its heaviest load in this module, with particular weight on the *Source* and *Alternatives* steps.

You will also revisit the **Personal Eval Set** that you built in Module 3 and add a bias and provenance check to it, and you will draft the wider-responsibility commitments of your **Personal AI Use Charter**.

### Topics covered

1. Work and the economy: exposure versus displacement, and what payroll data show for early-career workers
2. Bias and fairness: how bias enters AI systems through data, proxies and design choices, with cases in health care, face analysis, hiring and lending
3. The information ecosystem: synthetic media, content provenance, lateral reading, AI and the news, and the unreliability of AI-text detectors
4. The material footprint: electricity, water and hardware, estimated with ranges
5. Governing AI: the European Union's risk-based law and the fragmented United States approach

### Learning objectives

By the end of this module, you will be able to:

| # | Objective | Bloom's level |
|---|---|---|
| 1 | **Distinguish** occupational exposure from job displacement, and interpret labor-market evidence on early-career workers | Analyze |
| 2 | **Analyze** how bias enters AI systems through data, proxies and design, and why group-level testing is required | Analyze |
| 3 | **Evaluate** the origin of online media using Content Credentials and lateral reading, and judge the weight of an AI-detector score | Evaluate |
| 4 | **Estimate** the energy footprint of your own AI use as a range with stated assumptions | Apply, Evaluate |
| 5 | **Compare** the EU and U.S. approaches to governing AI and judge their trade-offs | Analyze, Evaluate |
| 6 | **Apply** the SEATS check to claims about AI's effects on society | Evaluate |

### How the 8 hours are spent

| ✓ | Step | Time |
|---|---|---|
| ☐ | **Section 1:** watch the module introduction video (3 min), skim this overview and write **Field Journal Entry 7** | 20 min |
| ☐ | **Section 2:** Chapter 4.1 — Work and the Economy | 55 min |
| ☐ | Chapter 4.2 — Bias and Fairness | 55 min |
| ☐ | Chapter 4.3 — The Information Ecosystem | 55 min |
| ☐ | Chapter 4.4 — The Material Footprint | 55 min |
| ☐ | Chapter 4.5 — Governing AI | 55 min |
| ☐ | **Section 3:** Activity 1 (Provenance Lab), Activity 2 (Footprint Estimate), Personal Eval Set re-run, SEATS practice, **Field Journal Entry 8**, charter draft | 145 min |
| ☐ | **Section 4:** use the Suggested Reading Guide before the quizzes and activities | 40 min |
| | **Total** | **480 min** |

**How each chapter's 55 minutes are spent.** Introduction and lesson, 15 min · the *Start here* resource, 10 min · five exercises, 22 min · quiz, 8 min. Skim the publication list at the end of each chapter as part of the lesson. Plan study blocks of 20–30 minutes so that you can stop at natural points.

### Field Journal Entry 7 — My stake (150–250 words)

1. Which of this module's five topics (work, fairness, information, environment, law) affects you or your organization most directly right now, and which do you know least about?
2. State one strong opinion you already hold about AI and society. What evidence is it based on, and what would change your mind?

*Keep this entry. You will compare it with Entry 8 at the end of the module.*

---

## Section 2 — Foundational Concepts

### Chapter 4.1 — Work and the Economy

**Time:** 55 min · **Bloom's levels:** Understand → Analyze → Evaluate

#### Introduction

If AI can perform part of a job, does the job disappear, or does it change? Headlines usually answer with a percentage and a verb such as "threatens." This chapter separates two ideas that those headlines blur, *exposure* and *displacement*, and reviews what the best current data show, with particular attention to early-career workers and to the limits of what the data can establish.

#### Lesson

**Exposure is not displacement.** Researchers measure **exposure** by asking how many of an occupation's tasks a technology could affect. **Displacement** means that jobs or hours are actually lost. A highly exposed occupation may grow, if AI raises productivity and demand expands, or if workers shift toward tasks that AI does not perform; it may also shrink. Exposure indicates where change is likely. It does not predict the direction of change. Task-based exposure studies such as Eloundou et al. (2024), which assessed the potential for large language models to affect tasks across U.S. occupations, are best read in this way.

**The global picture.** The International Labour Organization (ILO) updated its global exposure index in 2025 using nearly 30,000 tasks from the Polish occupational classification, a survey of workers and expert review (Gmyrek et al., 2025). Its main findings are as follows:

- Globally, **one in four workers** is in an occupation with some exposure to generative AI.
- Only **3.3%** of global employment falls in the highest-exposure category, and the study found almost no occupation consisting entirely of automatable tasks.
- Clerical occupations remain the most exposed. Exposure at the highest level is higher for women (4.7%) than for men (2.4%), and overall exposure is higher in high-income countries (34% of employment) than in low-income countries (11%).
- Because most occupations contain tasks that still require human input, the authors judge that **transformation of jobs is the most likely impact**.

Note that this is a model-based estimate of potential, produced from task assessments. It is not a count of jobs lost.

**What payroll data show for the United States.** Brynjolfsson, Chandar and Chen at the Stanford Digital Economy Lab used payroll records from ADP, the largest U.S. payroll provider, to look for actual changes in employment. Their paper "Canaries in the Coal Mine?" was first released in 2025 and revised in August 2026. The 2026 update reports two findings:

1. There is **no widespread, economy-wide job displacement** associated with AI.
2. **Young workers in AI-exposed occupations are falling behind.** Employment of workers aged 22–25 in the most exposed occupations was about **19% below** what it would have been had it kept pace with similarly aged workers in less-exposed occupations, as of June 2026 data. The gap was reported as 13% in the original 2025 paper. The researchers found no comparable gap for more experienced workers in the same occupations.

The authors also distinguish how AI is used. Entry-level employment declined in applications that **automate** work, with muted changes where AI **augments** workers. This links directly to the modes of working in Chapter 3.1.

**Reading this evidence with care.**

- *Observational, not experimental.* Payroll data record what happened, not what would have happened without AI. The authors examine alternative explanations, such as firm-level shocks, but a design of this kind cannot by itself prove cause. Other forces, including interest rates and post-pandemic hiring adjustments, also affect early-career hiring.
- *A sample, not the whole economy.* The data cover firms that use ADP. The authors' dashboard draws on payroll records for about 4.6 million workers across more than 730 occupations, which is large but not the entire labor force.
- *A moving target.* The same study's headline number changed between versions. When you cite a figure, state the version and date.
- *Mechanism is a hypothesis.* One explanation is that entry-level work often consists of well-defined tasks (drafting, summarizing, routine analysis) that AI handles well, whereas experienced workers contribute judgment, relationships and tacit knowledge. This is plausible and consistent with the data, but it is still being tested.

**Productivity and employment are different outcomes.** In Chapter 2.4 you read field evidence that AI assistance raises output and narrows gaps between novices and experts on defined tasks. Those findings concern the output of workers who have jobs. The payroll evidence concerns whether the jobs are available. Both can be true at once: AI can make a junior worker faster while also reducing the number of junior positions an organization posts.

**What this means for professionals and students.** Three implications follow from the evidence, with the caution that the evidence is early:

1. *Skills that complement AI* (judgment, domain expertise, communication, and the ability to direct and check AI work) are the skills that this course practices.
2. *The entry-level ladder deserves attention.* If routine tasks are automated, organizations must decide deliberately how new staff will build the experience that makes them effective supervisors of AI (see Chapter 3.5 on protecting expertise).
3. *Individual impact depends on the task mix.* Analyzing your own role task by task, as in Exercise 3, is more informative than any national percentage.

#### Exercises (about 4–5 minutes each)

1. **Define — Remember.** Define *exposure* and *displacement* in one sentence each.
2. **Explain — Understand.** In two sentences, explain why a highly exposed occupation might grow rather than shrink.
3. **Task audit — Apply.** Choose your own role (or one you aim to enter). List five of its main tasks and mark each as likely to be automated, augmented or largely unaffected by current AI. State one assumption behind your most uncertain mark.
4. **Analyze — Analyze.** A headline reads: "AI Threatens 25% of Jobs." Using the ILO findings, identify what the headline reports accurately and what it distorts.
5. **Evaluate — Evaluate.** The Stanford update finds a 19% employment gap for 22–25-year-olds in exposed occupations. Name two alternative explanations that a skeptic could raise, and say what additional evidence would help you decide between them and an AI explanation.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Exposure is the extent to which AI could affect an occupation's tasks; displacement is jobs actually lost.
- **Exercise 2:** Productivity gains can raise demand or shift workers to other tasks, so employment may rise even when many tasks are exposed.
- **Exercise 4:** About one in four workers has some exposure, but "threatens" implies job loss, while only 3.3% are in the highest-exposure group and the authors judge transformation to be more likely than elimination.
- **Exercise 5:** Examples: interest-rate-driven hiring slowdowns, post-pandemic corrections, firm-specific shocks, changes in graduate supply. Helpful evidence: comparisons within the same firm, patterns before and after AI adoption, and the automate-versus-augment contrast reported by the authors.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [No widespread displacement, but the AI employment gap for young workers has widened](https://digitaleconomy.stanford.edu/news/canariesaug26/) — Stanford Digital Economy Lab (August 2026) | Research update (institutional tier) · about 5–10 min | The newest results, with the authors' own caveats |
| Optional | [Generative AI and jobs: A refined global index of occupational exposure](https://www.ilo.org/publications/generative-ai-and-jobs-refined-global-index-occupational-exposure) — ILO Working Paper 140 | Intergovernmental working paper · 2025 | The most cited global exposure estimates; read the key findings |
| Optional | [Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) | Working paper (revised 2026) | The full study and its dashboard |
| Advanced | Eloundou, Manning, Mishkin & Rock, "GPTs are GPTs," *Science* 384, 1306–1308 (2024), [doi:10.1126/science.adj0998](https://doi.org/10.1126/science.adj0998) | Peer-reviewed | A task-exposure method for language models |

#### Quiz 4.1 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What does "exposure" to AI measure?
- A. The number of jobs that have already disappeared
- B. How much of an occupation's work AI could affect
- C. How often workers use AI each day
- D. How much an occupation pays

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** That describes displacement, a different and so far much smaller measure.
- **B — Correct.** Exposure estimates the potential for AI to affect tasks, not whether jobs will vanish.
- **C — Incorrect.** Actual use is measured by adoption surveys.
- **D — Incorrect.** Pay is not part of the definition.

</details>

**Q2. (Remember)** According to the ILO's 2025 index, roughly what share of workers worldwide are in occupations with some generative-AI exposure, and what share are in the highest-exposure group?
- A. About one in four; 3.3%
- B. Almost all; about 50%
- C. About half; 25%
- D. Less than 1%; none

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** One in four workers has some exposure, and 3.3% of employment falls in the highest category.
- **B — Incorrect.** Many occupations have little or no exposure, and the top group is far smaller than 50%.
- **C — Incorrect.** The overall share is about a quarter, and the top group is 3.3%, not 25%.
- **D — Incorrect.** These figures are far too low.

</details>

**Q3. (Understand)** What did the Stanford Digital Economy Lab's August 2026 update find?
- A. Mass unemployment across all occupations
- B. No measurable effect on any group of workers
- C. Older workers were the most affected
- D. No widespread displacement, but employment of 22–25-year-olds in the most exposed occupations stood about 19% below that of peers in less-exposed occupations

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The researchers found no widespread, economy-wide displacement.
- **B — Incorrect.** They did find a measurable gap among young workers in exposed occupations.
- **C — Incorrect.** More experienced workers in the same occupations showed no comparable gap.
- **D — Correct.** The effect is narrow and concentrated among early-career workers in exposed occupations.

</details>

**Q4. (Analyze)** A news story says, "Because 25% of jobs are exposed to AI, 25% of workers will lose their jobs." What is the main flaw?
- A. The percentage is too low
- B. It treats exposure as if it were displacement, although exposed jobs may change, grow or shrink
- C. Exposure cannot be measured at all
- D. AI does not affect any jobs

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** The flaw lies in interpretation, not in the size of the number.
- **B — Correct.** Exposure shows where change is likely; it does not show that jobs will be lost.
- **C — Incorrect.** Researchers measure exposure with documented methods, though the estimates have limits.
- **D — Incorrect.** Current data do show effects on early-career workers in exposed occupations.

</details>

**Q5. (Evaluate)** Which statement about the payroll evidence is best supported?
- A. It proves that AI caused the employment gap for young workers
- B. It shows the gap is strong evidence of a changing early-career labor market, but because the data are observational, other explanations must still be weighed
- C. It shows that productivity studies are wrong
- D. It shows that experienced workers will soon be displaced as well

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Observational payroll data cannot by themselves prove cause.
- **B — Correct.** The pattern is robust enough to take seriously, and the design still requires attention to alternative explanations.
- **C — Incorrect.** Productivity studies and employment studies measure different outcomes and can both be correct.
- **D — Incorrect.** The data show no comparable gap for experienced workers so far, and they do not forecast the future.

</details>

#### Highly cited publications mentioned in this lesson

- Gmyrek, P., Berg, J., Kamiński, K., Konopczyński, F., Ładna, A., Nafradi, B., Rosłaniec, K., & Troszyński, M. (2025). *Generative AI and jobs: A refined global index of occupational exposure* (ILO Working Paper 140). International Labour Organization. https://doi.org/10.54394/HETP0387
- Brynjolfsson, E., Chandar, B., & Chen, R. (2025; revised August 2026). *Canaries in the coal mine? Six facts about the recent employment effects of artificial intelligence.* Stanford Digital Economy Lab working paper.
- Eloundou, T., Manning, S., Mishkin, P., & Rock, D. (2024). GPTs are GPTs: Labor market impact potential of LLMs. *Science, 384*(6702), 1306–1308. https://doi.org/10.1126/science.adj0998

---

### Chapter 4.2 — Bias and Fairness

**Time:** 55 min · **Bloom's levels:** Understand → Analyze → Evaluate

#### Introduction

An algorithm that never receives anyone's race can still systematically underestimate how sick some patients are. How is that possible? This chapter shows how bias enters AI systems without anyone intending it, using documented cases from health care, face analysis, hiring and lending, and explains why "accurate on average" is not the same as "fair."

#### Lesson

**Bias usually enters through data and design, not intent.** AI systems learn patterns from data (Module 1). If the data reflect past inequality, if some groups are scarce in the data, or if designers choose a misleading target, the system can reproduce or amplify unfairness. Three routes recur: *proxy variables*, *unrepresentative data* and *historical patterns treated as the standard*.

**Proxy variables: a health-care case.** Obermeyer et al. (2019) studied a commercial algorithm used by U.S. health systems to identify patients for extra care management. The algorithm predicted **future health-care costs** as a stand-in, or **proxy**, for health **need**. Because less money is spent on Black patients than on equally sick white patients, at the same risk score Black patients were considerably sicker, with more signs of uncontrolled illness. The authors estimated that correcting the disparity would raise the share of Black patients receiving additional help from **17.7% to 46.5%**. Race was never an input; the bias came through the proxy. The study also showed that the problem could be repaired: reformulating the target to measure health directly largely removed the disparity.

**Unrepresentative data: face analysis.** The *Gender Shades* audit (Buolamwini & Gebru, 2018) tested three commercial gender-classification systems on a benchmark balanced by gender and skin type. The maximum error rate for lighter-skinned men was 0.8%, whereas error rates for darker-skinned women reached **34.7%**. The authors also reported that two widely used face datasets were composed overwhelmingly of lighter-skinned subjects (79.6% and 86.2%). A single overall accuracy figure would have concealed this gap.

**Hiring.**

- **A tool that learned a biased history.** Reuters reported in 2018 that Amazon had abandoned an experimental résumé-screening tool after finding that it penalized résumés that included the word "women's," reflecting a past in which most hires were men (Dastin, 2018).
- **Audits by law.** New York City's Local Law 144 requires employers using automated employment decision tools to obtain an independent bias audit within the prior year, publish a summary of the results and notify candidates. Enforcement began on 5 July 2023.
- **Litigation.** In *Mobley v. Workday*, an applicant alleges that Workday's AI screening tools disadvantaged applicants over 40. On 16 May 2025 the federal court granted *preliminary* certification of a nationwide collective action under the Age Discrimination in Employment Act. This is a procedural ruling that lets the claim proceed; as of late 2026 the question of whether the tools discriminated has not been decided on the merits. Treat the case as evidence that vendors and employers can face legal scrutiny, not as evidence that discrimination occurred.

**Lending.** Bartlett et al. (2022) studied U.S. mortgages and found that both face-to-face and algorithmic lenders charged Latinx and African American borrowers higher interest rates, a gap they estimated cost these borrowers about $765 million a year. Fintech algorithms discriminated about 40% less than face-to-face lenders, but they did not eliminate the disparity. The finding is a useful correction to two slogans: that algorithms are neutral and that algorithms are worse than people. The evidence in this case supports neither.

**Averages hide group differences.** Suppose a screening tool is applied to 1,000 people: 800 in Group A and 200 in Group B. It is correct for 95% of Group A (760 people) and 75% of Group B (150 people). Its overall accuracy is (760 + 150) ÷ 1,000 = **91%**, which sounds strong, while one in four people in Group B is misjudged. The first audit question is therefore: *how do accuracy and error types differ by group?* Error type matters because a false rejection and a false acceptance impose different harms.

**Fairness has more than one definition, and they can conflict.** Fairness can mean equal error rates across groups, equal predictive value of a score across groups, or equal treatment of similar individuals. Kleinberg et al. (2017) and Chouldechova (2017) showed mathematically that, except in special cases (for example, when the groups have equal underlying rates of the outcome or the prediction is perfect), several natural fairness criteria cannot all be satisfied at the same time. Choosing among them is therefore a **value judgment** about which errors matter most in a given setting, and it should involve the people affected, not only the technical team.

**What helps.** Better and more representative data; targets that measure the real quantity of interest; group-level testing before and after deployment; human review with authority to override; transparency to the people affected; and independent audits. None guarantees fairness, and each has costs. In your own work, the practical stance is to ask *who is affected, how performance differs by group, and who can contest an error*.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** Name the proxy variable in the health-care algorithm and what it stood in for.
2. **Explain — Understand.** In two sentences, explain how an algorithm can be biased by race without using race as an input.
3. **Calculate — Apply.** A tool is used on 600 people in Group X and 400 in Group Y. It is correct for 90% of Group X and 70% of Group Y. Compute its overall accuracy and the gap between groups.
4. **Analyze — Analyze.** A hiring vendor says its tool is "92% accurate." List three further pieces of information you would request before judging whether it is fair.
5. **Judge — Evaluate.** Should employers be required to commission independent audits of AI hiring tools, as New York City requires? Give one argument for and one against, then state your view and what evidence would change it.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Future health-care costs, standing in for health need.
- **Exercise 2:** A proxy such as cost or location can carry historical inequality, so the model reproduces it even though the protected attribute is excluded.
- **Exercise 3:** Group X: 540 correct; Group Y: 280 correct; overall 820 ÷ 1,000 = 82%; gap = 20 percentage points.
- **Exercise 4:** Accuracy and error types by group; how the tool was trained and tested; whether an independent audit exists; how decisions can be contested; what the tool does with proxies for protected traits.
- **Exercise 5:** Arguments for: it surfaces disparities and creates accountability. Against: audits can be narrow, costly or treated as box-checking, and they may not capture all harms. A strong answer names the evidence that would shift the view.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | Obermeyer, Powers, Vogeli & Mullainathan, "Dissecting racial bias in an algorithm used to manage the health of populations," *Science* 366, 447–453 (2019), [doi:10.1126/science.aax2342](https://doi.org/10.1126/science.aax2342) — read the abstract and Figure 1 | Peer-reviewed · 10 min | The clearest published example of proxy bias, and its fix |
| Optional | Buolamwini & Gebru, [Gender Shades](https://proceedings.mlr.press/v81/buolamwini18a.html), PMLR 81 (2018) | Peer-reviewed · 15 min | The audit design: balanced benchmark, results by subgroup |
| Optional | [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — NIST | Government framework · 10 min | How a U.S. standards body treats harmful bias |
| Advanced | Kleinberg, Mullainathan & Raghavan, "Inherent trade-offs in the fair determination of risk scores" (arXiv:1609.05807) | Peer-reviewed conference paper | The mathematics of conflicting fairness criteria |

#### Quiz 4.2 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** In the health-care algorithm studied by Obermeyer and colleagues, what did the system predict as a proxy for health need?
- A. Patients' race
- B. Patients' age
- C. Future health-care costs
- D. The number of visits by relatives

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Race was not an input; the bias arose indirectly.
- **B — Incorrect.** Age was not the proxy at the center of this case.
- **C — Correct.** Cost stood in for need, but spending differed by race for equally sick patients.
- **D — Incorrect.** Relatives' visits were not part of the model.

</details>

**Q2. (Understand)** How can an algorithm produce racially unequal outcomes if race is not an input?
- A. Algorithms secretly collect race data
- B. It cannot; bias requires race as an input
- C. Other variables can carry patterns of historical inequality and act as proxies
- D. Computers hold their own prejudices

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** The bias in the case came through a proxy, not hidden race data.
- **B — Incorrect.** The health-care case shows that bias can arise without the protected attribute.
- **C — Correct.** Cost data reflected unequal access to care, so the proxy carried that inequality into the scores.
- **D — Incorrect.** Computers do not hold prejudices; they reproduce patterns in data and design choices.

</details>

**Q3. (Understand)** Why did the commercial systems in *Gender Shades* make far more errors for darker-skinned women?
- A. The systems were deliberately designed to fail for some groups
- B. Darker skin cannot be photographed accurately
- C. The audit used too few images
- D. Training and benchmark data were dominated by lighter-skinned faces, and only a subgroup analysis revealed the gap

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The disparities reflected data and testing gaps, not stated intent.
- **B — Incorrect.** The problem lay in the data and evaluation, not in photography.
- **C — Incorrect.** The authors built a new, balanced benchmark specifically to compare subgroups.
- **D — Correct.** Unrepresentative data led to unequal accuracy, which an overall figure would have hidden.

</details>

**Q4. (Apply)** A tool applied to 800 people in Group A (95% correct) and 200 in Group B (75% correct) reports overall accuracy of 91%. What is the best next step in an audit?
- A. Accept the result, since 91% is high
- B. Report only the overall figure to the public
- C. Remove Group B from the data
- D. Examine accuracy and the types of errors for each group, and ask who is harmed by the errors

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** A high average can conceal a serious failure for one group.
- **B — Incorrect.** Reporting only the average hides the disparity.
- **C — Incorrect.** Deleting a group removes the problem from view without solving it.
- **D — Correct.** Group-level performance and error types are the key test that averages conceal.

</details>

**Q5. (Evaluate)** Why does fairness in AI involve value judgments and not only technical fixes?
- A. Because fairness cannot be measured at all
- B. Because technical fixes never work
- C. Because several reasonable fairness definitions can conflict, so people must decide which errors matter most in each setting
- D. Because only lawyers can understand fairness

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Fairness can be measured in several ways; the challenge is choosing among them.
- **B — Incorrect.** Better data, different targets and audits do help, as the health-care case shows.
- **C — Correct.** Results such as Kleinberg et al. and Chouldechova show that natural criteria cannot all hold at once in most real settings.
- **D — Incorrect.** Decisions about fairness should involve those affected, not only specialists.

</details>

#### Highly cited publications mentioned in this lesson

- Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. *Science, 366*(6464), 447–453. https://doi.org/10.1126/science.aax2342
- Buolamwini, J., & Gebru, T. (2018). Gender shades: Intersectional accuracy disparities in commercial gender classification. *Proceedings of Machine Learning Research, 81,* 1–15 (Conference on Fairness, Accountability and Transparency).
- Dastin, J. (2018, October 10). Amazon scraps secret AI recruiting tool that showed bias against women. *Reuters.* (News report, not peer-reviewed.)
- Bartlett, R., Morse, A., Stanton, R., & Wallace, N. (2022). Consumer-lending discrimination in the FinTech era. *Journal of Financial Economics, 143*(1), 30–56.
- Kleinberg, J., Mullainathan, S., & Raghavan, M. (2017). Inherent trade-offs in the fair determination of risk scores. *Proceedings of ITCS 2017.* arXiv:1609.05807
- Chouldechova, A. (2017). Fair prediction with disparate impact: A study of bias in recidivism prediction instruments. *Big Data, 5*(2), 153–163.
- New York City Local Law 144 of 2021 (automated employment decision tools); *Mobley v. Workday, Inc.*, No. 3:23-cv-00770 (N.D. Cal.). Legal sources, status as of October 2026.

---

### Chapter 4.3 — The Information Ecosystem

**Time:** 55 min · **Bloom's levels:** Understand → Apply → Evaluate

#### Introduction

A dramatic video of a public figure is spreading online. You have two minutes before you decide whether to share it, forward it to a client or cite it in a report. What do you check? This chapter covers the economics of synthetic media, the limits of "AI detectors," how content provenance works, how AI is changing the way people get news, and a case that affects educators, students and employers directly: AI-text detectors.

#### Lesson

**Synthetic media is cheap and convincing.** Realistic AI-generated images, audio and video can now be produced in minutes by non-specialists. The practical consequence is not only that fakes exist, but that genuine material can be dismissed as fake. Both errors damage trust.

**Detection is unreliable on its own.** Tools that claim to classify content as AI-generated by analyzing its statistical features miss some fakes and flag some genuine content, and they must be retrained as generators change. Treat a detector's output as a weak signal that prompts further checking, never as a verdict.

**Content provenance: recording origin instead of guessing.** **Content provenance** records where a file came from. **Content Credentials** are the user-facing name for manifests defined by the open standard of the Coalition for Content Provenance and Authenticity (C2PA). A manifest is a cryptographically signed record that can state who or what created a file, which tools edited it and whether AI was involved. Some cameras and several AI image generators attach credentials. Three points matter:

- **Presence** of valid credentials tells you about a file's documented origin and edit history. It does not tell you that the content is *true*: a genuine photograph can be captioned misleadingly, and a staged scene can be signed.
- **Absence** proves nothing. Most content has no credentials, and a screenshot, re-save, format conversion or upload to many platforms can remove them. Some systems add a "soft binding" (a fingerprint or invisible watermark) so that a stripped credential can be looked up again.
- C2PA is a **transparency standard, not a security control**. Anyone determined to hide provenance can remove it.

**Lateral reading: check the source before the content.** When a file has no usable credentials, professional fact-checkers use *lateral reading*: they leave the page and search for what other sources say about the site, author or claim, instead of judging it from its own appearance. Wineburg and McGrew (2019) compared professional fact-checkers, historians and Stanford undergraduates evaluating unfamiliar websites, and found that the fact-checkers reached accurate conclusions faster by reading laterally, whereas the other groups tended to stay on the page and judge by surface features. For the video above, ask: who first posted it? Do independent, reliable outlets report the same event? Is the account that posted it what it claims to be?

**AI and the news.** The Reuters Institute *Digital News Report 2026* surveyed nearly 100,000 people in 48 markets. It found that weekly use of AI chatbots for news had risen from 7% to 10% over a year, with 16% of under-35s using them. Only about 1% named a chatbot as their main source of news. Overall trust in news stood at 37%, and trust in news answers from chatbots was reported at about 20%. Use tends to be higher in markets where trust in chatbots for news is higher. These are survey self-reports from a large, carefully designed study, and the picture varies strongly by country. The implication for SEATS is that when an AI system summarizes news for you, the *Source* step moves one level back: you need to know which reporting the summary drew on, and whether it is accurate. Chapter 1.3 explained why a fluent summary can still misstate its sources.

**Education example: AI-text detectors.** Many institutions have tried to police AI use with detectors that estimate, from statistical features of the writing, whether a text was machine-generated. They do not verify how a text was produced. Liang et al. (2023) tested seven widely used detectors on 91 essays written by non-native English speakers for the TOEFL examination and on 88 essays by U.S. eighth-grade students. The detectors were nearly perfect on the eighth-graders' essays, but they misclassified the TOEFL essays as AI-generated **61.3% of the time on average**. All seven detectors unanimously flagged 19.8% of the TOEFL essays, and at least one flagged about 98%. The authors showed that detectors tend to rely on text *perplexity* (how predictable the wording is), which is lower in writing with a constrained vocabulary, and that asking an AI to enrich the vocabulary of the essays both reduced the false flags and made AI-generated text easier to pass off as human. The authors strongly cautioned against using detectors in evaluative settings, particularly for non-native writers.

A 2026 preprint that repeated the analysis for Czech writing reported that the language setting is a significant factor in whether such bias appears, which is a reminder that detector behavior varies and must be tested rather than assumed. Newer detectors may perform differently from those tested in 2023, so the practical rule is: *a detector score is never sufficient evidence of misconduct or authorship.* Better evidence is a record of how the work was made: drafts, version history, notes, sources consulted and the ability to discuss the work. This mirrors provenance for media.

**A practical routine for any suspicious item.** Pause before sharing; check for credentials; search for the original source; read laterally; ask what you would expect to see if it were true; and decide how confident you can honestly be. "I cannot tell yet" is a valid and often the best outcome.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** What do Content Credentials record, and what does their absence prove?
2. **Explain — Understand.** In two sentences, explain why AI-text detectors can be unfair to non-native English speakers.
3. **Verify — Apply.** Upload any image you find online to the free [Content Credentials verify tool](https://contentcredentials.org/verify) and record what it reports. If it reports nothing, list two reasons that could explain this.
4. **Read laterally — Analyze.** Take a viral image or claim from social media. In three minutes, find who posted it first and whether reliable outlets report it. What did you learn that the post alone did not show?
5. **Advise — Evaluate.** A colleague (or a student you teach) is accused of using AI on a report based only on a detector score. Write three sentences of advice on what evidence should be gathered and why the score alone is insufficient.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Who or what created a file and how it was edited, with a signature; absence proves nothing.
- **Exercise 2:** Detectors tend to flag predictable, simpler wording as machine-like, and writing by non-native speakers often has lower vocabulary variety, so it is flagged more often.
- **Exercise 3:** Common reasons for no result: the capture device or tool does not attach credentials; a platform or screenshot stripped them; the file is a copy.
- **Exercise 5:** Drafts, version history, notes and a conversation about the work are stronger evidence; the score has a known false-positive problem and is not proof; follow the institution's process.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Content Credentials](https://contentcredentials.org/) — C2PA and the Content Authenticity Initiative | Open standard and public tool · about 10 min | Plain explanation of provenance, plus the free verifier used in the lab |
| Optional | [Digital News Report 2026: executive summary](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary) — Reuters Institute, University of Oxford | Annual survey report · 2026 | The leading global survey of news use, including AI chatbots |
| Optional | Liang et al., ["GPT detectors are biased against non-native English writers"](https://www.cell.com/patterns/fulltext/S2666-3899(23)00130-7), *Patterns* (2023) | Peer-reviewed | The study behind the education example |
| Advanced | [C2PA and Content Credentials Explainer](https://c2pa.org/specifications/specifications/2.2/explainer/Explainer.html) | Technical explainer | How manifests are created, bound and verified |

#### Quiz 4.3 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What do Content Credentials provide?
- A. A guarantee that the content is true
- B. A score of how likely an image is to be AI-generated
- C. A copyright license for the content
- D. A signed record of who or what created a file and how it was edited

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** A genuine, correctly signed photo can still be misleading in context; credentials show origin, not truth.
- **B — Incorrect.** Credentials record provenance and do not estimate probabilities as detectors do.
- **C — Incorrect.** Credentials concern provenance, not licensing.
- **D — Correct.** The manifest documents origin and edits, and its signature can be verified.

</details>

**Q2. (Understand)** An image has no Content Credentials. What can you conclude?
- A. Nothing yet: most content has none and they are easily removed, so other checks are needed
- B. It is definitely AI-generated
- C. It is definitely authentic
- D. It has been edited

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Absence proves nothing; lateral reading and source tracing come next.
- **B — Incorrect.** Most genuine photographs also lack credentials.
- **C — Incorrect.** Credentials can be stripped from AI-generated images, for example by a screenshot.
- **D — Incorrect.** Missing credentials say nothing about whether a file was edited.

</details>

**Q3. (Understand)** In the Liang et al. study, how did seven AI-text detectors treat essays by non-native English speakers?
- A. They correctly identified them as human-written almost every time
- B. They refused to analyze them
- C. They wrongly labeled them AI-generated about 61% of the time on average
- D. They labeled them as plagiarized

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Detectors did well on the U.S. eighth-graders' essays, not on the non-native essays.
- **B — Incorrect.** The detectors analyzed the essays and returned wrong labels.
- **C — Correct.** The false-positive rate averaged 61.3%, which is why a detector score is weak evidence.
- **D — Incorrect.** The study concerned AI-text detection, not plagiarism checking.

</details>

**Q4. (Apply)** A shocking video of a public figure is spreading and has no credentials. What is the best first step?
- A. Share it quickly so that others can judge
- B. Run an AI detector and trust the verdict
- C. Assume it is fake because it has no credentials
- D. Read laterally: find who posted it first and whether independent, reliable outlets report it

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Sharing before checking can spread misinformation.
- **B — Incorrect.** Detectors are unreliable on their own.
- **C — Incorrect.** Absence of credentials proves nothing.
- **D — Correct.** Checking the source and independent coverage is the most dependable quick test.

</details>

**Q5. (Evaluate)** According to the 2026 Reuters Institute survey, about 10% of people used AI chatbots for news weekly and about 1% named a chatbot as their main source. Which interpretation is best supported?
- A. Chatbots have replaced news organizations
- B. Chatbot use for news is growing but still limited, and trust in it is low, so verification of sources matters when AI summarizes news
- C. Chatbot news answers are always accurate
- D. News consumption is unaffected by AI

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** Only about 1% treat chatbots as their main source.
- **B — Correct.** Use is rising but modest, and low trust is a reason to apply the Source and Test steps of SEATS.
- **C — Incorrect.** Nothing in the survey supports a claim of accuracy, and summaries can misstate sources.
- **D — Incorrect.** Weekly use rose from 7% to 10% in a year, especially among younger people.

</details>

#### Highly cited publications mentioned in this lesson

- Liang, W., Yuksekgonul, M., Mao, Y., Wu, E., & Zou, J. (2023). GPT detectors are biased against non-native English writers. *Patterns, 4*(7), 100779. https://doi.org/10.1016/j.patter.2023.100779
- Wineburg, S., & McGrew, S. (2019). Lateral reading and the nature of expertise: Reading less and learning more when evaluating digital information. *Teachers College Record, 121*(11), 1–40.
- Egan, J., Robertson, C. T., Ross Arguedas, A., Newman, N., Nielsen, R. K., Mukherjee, M., & Fletcher, R. (2026). *Reuters Institute Digital News Report 2026.* Reuters Institute for the Study of Journalism. https://doi.org/10.60625/risj-4vgf-s811
- Coalition for Content Provenance and Authenticity. *C2PA and Content Credentials Explainer.* https://c2pa.org (technical standard documentation, not peer-reviewed).

---

### Chapter 4.4 — The Material Footprint

**Time:** 55 min · **Bloom's levels:** Understand → Apply → Evaluate

#### Introduction

Is asking an AI assistant a question closer to boiling a kettle or to running a refrigerator for a day? The honest answer depends on what is being counted, which model answers, and which task is requested. AI runs on physical machines in data centers that consume electricity, water, chips and minerals. This chapter shows how to reason about that footprint with numbers, ranges and stated assumptions in place of slogans, which is a skill that transfers to many other claims about technology.

#### Lesson

**One prompt is small, but the number depends on the boundary.** In 2025 Google published a methodology and measurements for its Gemini Apps assistant (Elsworth et al., 2025). For the *median text prompt*, using data from May 2025, it reported about **0.24 watt-hours (Wh)** of energy, **0.03 grams** of carbon-dioxide equivalent and **0.26 milliliters** of water, about five drops. Google describes 0.24 Wh as less than nine seconds of television viewing. Three points qualify these numbers:

1. *The boundary matters.* The same paper reports that a narrower method counting only the active accelerator chips (TPUs and GPUs) would give about 0.10 Wh, roughly 2.4 times lower. The 0.24 Wh figure also includes the host computers' CPU and memory, idle capacity provisioned for demand, and data-center overhead.
2. *It is a median for one product at one time, disclosed by the provider.* Google notes that the analysis has not been independently verified, and that results will change as models and usage change. A median says nothing about long documents, reasoning-heavy requests, or images and video.
3. *Other estimates differ widely.* Elsworth et al. summarize earlier model-based estimates of about 3 Wh for a ChatGPT-class prompt, and a June 2025 statement by OpenAI's chief executive of about 0.34 Wh for an average ChatGPT query. Differences of this size arise from different models, prompt lengths, hardware and assumptions about what to include.

The honest summary is therefore a **range with a stated boundary**, not a single number. Google also reports that the energy per median prompt fell about 33-fold over twelve months through software, hardware and serving improvements. Efficiency per prompt and total consumption are different quantities: if usage grows faster than efficiency improves, total demand rises.

**Not all tasks are equal.** Luccioni, Jernite and Strubell (2024) measured the energy needed for 1,000 inferences across ten machine-learning tasks using open models on a data-center GPU. Median energy per 1,000 inferences was about **0.002 kWh** for text classification, about **0.04 kWh** for text generation and about **1.35 kWh** for image generation. In per-item terms, image generation is on the order of 1 Wh per image, compared with a few hundredths of a watt-hour for generated text, in that setup. Caveats: this was a 2023 measurement on specific models, hardware and image sizes. A later benchmark reported much lower energy for a comparable image model on newer hardware with fixed image sizes, which shows how settings alter the result. The durable lesson is the *ordering*: classification < text generation < image generation, with video higher still, and reasoning models that produce longer outputs using more computation per answer (Module 1).

**At global scale, the totals are large and growing.** According to the International Energy Agency (IEA), data centers consumed about **415 TWh** of electricity in 2024 (about 1.5% of world electricity) and an estimated **485 TWh in 2025**. The IEA's base case projects about **950 TWh by 2030**, roughly 3% of global electricity demand, with AI the most important driver. One terawatt-hour is a billion kilowatt-hours. Two points of context keep the numbers in proportion:

- Data centers are projected to account for roughly **one-tenth of global electricity demand growth to 2030**, less than industrial motors, air conditioning or electric vehicles. They are a significant but not the largest driver of demand growth worldwide.
- The IEA's projections for 2035 span a wide range (700 to 1,700 TWh across its cases), reflecting genuine uncertainty about demand, efficiency and the supply of power and chips.

**The impacts are local and material.** In 2024 the United States accounted for about 45% of data-center electricity use, China about 25% and Europe about 15%. Nearly half of U.S. data-center capacity is located in five regional clusters, so effects on grids, prices, land and water are concentrated in particular places, and public opposition has grown in some of them. The IEA also notes that grid connection queues and equipment lead times are constraints. Beyond electricity, the footprint includes the **chips, minerals and electronic waste** associated with hardware manufacture and replacement, which per-prompt figures usually omit. Water figures such as 0.26 mL per prompt are typically estimated from energy use and a fleet-wide water-use ratio for on-site cooling, and may not capture water used to generate electricity or to manufacture chips.

**How to make a good estimate.**

1. **Count** the activity, such as prompts per day or images per week.
2. **Choose a low and a high value per item** from credible sources, and say why.
3. **Multiply** to obtain a range, keeping units explicit (Wh versus kWh differ by a factor of 1,000).
4. **Compare** the result with something familiar.
5. **State your assumptions** and what the estimate omits (training, hardware manufacture, network and your own device, water for electricity generation).

**Worked example.** You send about 30 text prompts a day, or 900 a month. At 0.24 Wh each that is 216 Wh; at 3 Wh each it is 2,700 Wh. Your monthly range is about **0.2 to 2.7 kWh**, equal to running a 10-watt LED bulb for roughly 22 to 270 hours. If you also generate 20 images a month at about 1.35 Wh each, add about 27 Wh. The estimate leaves out model training, hardware manufacture and your own device, so it understates the full footprint, and it does not say whether the use is worth the cost. Whether it is worthwhile is a value judgment that depends on what the use accomplishes and on how the electricity is generated.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** What did Google report for the electricity and water used by a median Gemini text prompt, and what does "median" mean here?
2. **Explain — Understand.** In two sentences, explain why published per-prompt energy figures differ so much between sources.
3. **Estimate — Apply.** Estimate your own weekly AI use (text prompts and, if any, images). Calculate a low and high range in watt-hours using 0.24 Wh and 3 Wh per text prompt, and about 1.35 Wh per image.
4. **Compare — Analyze.** Compare your result with a familiar activity, such as charging a phone (roughly 12 Wh) or using a laptop for an hour. Which of your assumptions changes the result most?
5. **Weigh — Evaluate.** One colleague says, "Every AI prompt is destroying the planet." Another says, "AI's energy use is too small to matter." Using this chapter, write three sentences explaining what each gets right and wrong.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** About 0.24 Wh and 0.26 mL; the median prompt is the middle value, so many prompts use more and some use less.
- **Exercise 2:** Sources count different things (accelerators only, whole servers, idle capacity, cooling, hardware, training), measure different models and tasks, and use different hardware.
- **Exercise 3:** Example: 100 text prompts/week gives 24–300 Wh; 10 images/week add about 13.5 Wh.
- **Exercise 4:** Typically the per-prompt value (0.24 versus 3 Wh) and image use dominate; a phone charge is roughly 12 Wh.
- **Exercise 5:** One prompt is small, but aggregate and local effects are large and growing; data centers are a significant, but not the largest, source of global demand growth; scale, task type and the electricity mix matter.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Measuring the environmental impact of AI inference](https://cloud.google.com/blog/products/infrastructure/measuring-the-environmental-impact-of-ai-inference) — Google Cloud (2025) | Company disclosure (press tier) · about 10 min | The first detailed production measurement from a provider; note the footnotes about scope and verification |
| Optional | [Key Questions on Energy and AI: executive summary](https://www.iea.org/reports/key-questions-on-energy-and-ai/executive-summary) — International Energy Agency (2026) | Intergovernmental report · 10 min | Current global estimates of data-center electricity use |
| Optional | Luccioni, Jernite & Strubell, [Power Hungry Processing: Watts Driving the Cost of AI Deployment?](https://arxiv.org/abs/2311.16863), ACM FAccT 2024 | Peer-reviewed · 15 min | Independent measurements across tasks and modalities |
| Advanced | Elsworth et al., [Measuring the environmental impact of delivering AI at Google Scale](https://arxiv.org/abs/2508.15734) | Technical preprint · 2025 | The method behind the per-prompt figures and the effect of measurement boundaries |
| Advanced | [Energy and AI](https://www.iea.org/reports/energy-and-ai) — IEA (2025) | Intergovernmental report | Regional detail and scenarios |

#### Quiz 4.4 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** What did Google report as the electricity used by the median Gemini Apps text prompt (May 2025 data)?
- A. About 0.24 watt-hours
- B. About 100 watt-hours
- C. About 3 kilowatt-hours
- D. Exactly zero

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** About 0.24 Wh, with the caveats that it is a median, a provider disclosure and sensitive to what is counted.
- **B — Incorrect.** That is hundreds of times too high for a median text prompt.
- **C — Incorrect.** That is what some households use in hours, not one prompt.
- **D — Incorrect.** Every computation uses some electricity.

</details>

**Q2. (Understand)** Why do estimates of energy per AI prompt vary so much between sources?
- A. Because energy cannot be measured
- B. Because some sources use metric units
- C. Because sources count different things, such as accelerators only, whole servers, idle capacity and cooling, and study different models and tasks
- D. Because providers are required to report false numbers

<details>
<summary>Answer and feedback</summary>

**Correct answer: C**

- **A — Incorrect.** Energy can be measured; the challenge is deciding what to include.
- **B — Incorrect.** Unit conversion does not explain differences of this size.
- **C — Correct.** Google's own accelerator-only figure (about 0.10 Wh) is 2.4 times lower than its full-stack figure, which shows the effect of the boundary alone.
- **D — Incorrect.** There is no such requirement; differences come from method and scope.

</details>

**Q3. (Apply)** You send about 200 text prompts a week. Using a range of 0.2 to 3 Wh per prompt, what is your weekly range?
- A. 0.2 to 3 Wh
- B. 40 to 600 Wh
- C. 200 to 3,000 Wh
- D. It cannot be estimated

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** That is the per-prompt range, not the weekly total.
- **B — Correct.** 200 × 0.2 = 40 Wh and 200 × 3 = 600 Wh.
- **C — Incorrect.** This multiplies 200 by 1 and 15 instead of by 0.2 and 3.
- **D — Incorrect.** A range with stated assumptions is a valid estimate.

</details>

**Q4. (Analyze)** According to measurements by Luccioni and colleagues, which task type used the most energy per 1,000 inferences?
- A. Text classification
- B. Short text generation
- C. Extractive question answering
- D. Image generation

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Classification was among the least energy-intensive tasks.
- **B — Incorrect.** Text generation used far less than image generation.
- **C — Incorrect.** Question answering was also at the low end.
- **D — Correct.** Image generation was the most energy-intensive in their comparison, with a median near 1.35 kWh per 1,000 inferences.

</details>

**Q5. (Evaluate)** Which statement best summarizes AI's environmental footprint?
- A. It is too small to matter at any scale
- B. A single text prompt is small, but total data-center demand and local impacts on power, water and materials are large and growing, although data centers are only one driver of global electricity demand growth
- C. Every prompt uses as much energy as a car journey
- D. AI uses electricity only during training

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** The IEA projects data-center demand to roughly double by 2030, to about 3% of global electricity.
- **B — Correct.** It keeps per-prompt, aggregate, local and comparative scales distinct.
- **C — Incorrect.** This greatly exaggerates the energy of a typical text prompt.
- **D — Incorrect.** Using a model (inference) consumes electricity every time, and for popular services it can exceed training.

</details>

#### Highly cited publications mentioned in this lesson

- Elsworth, C., Huang, K., Patterson, D., Schneider, I., Sedivy, R., Goodman, S., Townsend, B., Ranganathan, P., Dean, J., Vahdat, A., Gomes, B., & Manyika, J. (2025). Measuring the environmental impact of delivering AI at Google scale. arXiv:2508.15734 (company-authored technical report; not peer-reviewed).
- Luccioni, A. S., Jernite, Y., & Strubell, E. (2024). Power hungry processing: Watts driving the cost of AI deployment? *Proceedings of ACM FAccT '24.* https://doi.org/10.1145/3630106.3658542
- International Energy Agency. (2025). *Energy and AI.* https://www.iea.org/reports/energy-and-ai
- International Energy Agency. (2026). *Key questions on energy and AI.* https://www.iea.org/reports/key-questions-on-energy-and-ai

---

### Chapter 4.5 — Governing AI

**Time:** 55 min · **Bloom's levels:** Understand → Analyze → Evaluate

#### Introduction

Your organization wants to use AI to screen job applicants, or your university wants to deploy a chatbot for student services. Which rules apply, and who decides? This chapter compares the two most-discussed models of AI governance, the European Union's single risk-based law and the United States' mixture of voluntary federal guidance and targeted state and city laws, and shows what each means for a real decision. It also reminds you that, for most people, governance arrives first as an institution's own policy.

#### Lesson

**Shared idea, different approaches.** Most governments agree that obligations should rise with risk. They differ on who sets the rules, whether the rules are binding, and how detailed they are.

**European Union: one binding, risk-based law.** The **AI Act** (Regulation (EU) 2024/1689) entered into force on 1 August 2024. It sorts uses of AI into tiers:

| Tier | Examples | What applies |
|---|---|---|
| **Prohibited** | Social scoring of people; manipulative systems that exploit vulnerabilities | Banned (since February 2025) |
| **High-risk** | AI used in employment and hiring, credit, education and access to essential services | Risk management, documentation, data governance, human oversight and conformity assessment |
| **Transparency** | Chatbots; AI-generated or manipulated content, including deepfakes | People must be told they are interacting with AI; synthetic output must be marked and certain deepfakes disclosed (Article 50) |
| **Minimal risk** | Spam filters; AI in video games | No new duties |

The rollout is phased, and it changed in 2026, so dates deserve care:

- **February 2025:** prohibitions apply. An AI-literacy provision (Article 4) also began to apply; its scope was discussed during the 2026 amendment, so check the current text before relying on it.
- **August 2025:** obligations for providers of general-purpose AI models.
- **2 August 2026:** the Article 50 transparency duties and the enforcement powers of the Commission's AI Office took effect. For generative systems already on the market before that date, the duty to embed **machine-readable marking** in synthetic output has a grace period to **2 December 2026**; systems launched after 2 August must comply from the start.
- **The Digital Omnibus (Regulation (EU) 2026/1744),** published on 24 July and in force from 27 July 2026, **postponed the high-risk obligations**: to **2 December 2027** for stand-alone high-risk uses such as hiring and credit, and to **2 August 2028** for AI embedded in already-regulated products such as medical devices. The postponement was attributed in part to technical standards that were not ready.

For prohibited practices, the Act provides fines of up to 7% of worldwide annual turnover.

**United States: no comprehensive federal statute; a patchwork instead.**

- **Federal guidance is voluntary.** The **NIST AI Risk Management Framework** (released in January 2023) organizes risk work into four functions: *Govern, Map, Measure* and *Manage*. Existing anti-discrimination, consumer-protection and sector laws still apply to AI, as the *Mobley v. Workday* litigation in Chapter 4.2 illustrates.
- **States and cities supply most binding AI-specific rules,** often aimed at specific harms. Examples: New York City's bias-audit law for hiring tools (Chapter 4.2); California's SB 53, in force since 1 January 2026, which requires the largest developers of frontier models to publish safety frameworks and report certain incidents (civil penalties up to $1 million per violation); and California's employment regulations on automated-decision systems, effective October 2025.
- **Colorado** passed the first comprehensive, EU-style state AI law in 2024, then **repealed and replaced it before it ever took effect.** The replacement, signed on 14 May 2026 (SB 26-189), is narrower: it addresses *automated decision-making technology* used to materially influence consequential decisions, and it takes effect on 1 January 2027, provided the state attorney general completes rulemaking. It shows how strongly industry and federal pressure can shape a state law.
- **Federal–state conflict is unresolved.** In 2025 the Senate removed a proposed ten-year moratorium on state AI laws from a budget bill by a vote of 99 to 1. On 11 December 2025 an executive order (E.O. 14365) directed the Department of Justice to establish an **AI Litigation Task Force** to challenge state AI laws and directed other agencies to review them. An executive order directs federal agencies; it is not a statute and cannot by itself nullify state law, so the question depends on Congress and the courts and remained open in autumn 2026.

**The two models compared.**

| | European Union | United States |
|---|---|---|
| Basic model | One comprehensive, binding law with phased dates | Voluntary federal framework plus targeted state and city laws, with a federal–state conflict |
| Hiring tools | High-risk: risk management, documentation and human oversight (from December 2027) | Depends on location (for example, bias audits in New York City); federal anti-discrimination law always applies |
| AI-generated content | EU-wide marking and disclosure duties under Article 50 from August 2026 (marking grace period to December 2026) | No national labeling rule; a mix of state laws |
| Trade-off | One predictable rulebook, less flexibility, compliance cost, delays | More local experimentation, less predictability, uneven protection |

**Beyond the EU and the United States.** China's measures for labeling AI-generated content, requiring both visible and embedded (metadata) labels, took effect on 1 September 2025. South Korea's AI Basic Act took effect on 22 January 2026. Japan adopted a soft-law AI Promotion Act in 2025. Brazil's AI bill (PL 2338/23) passed the Senate in December 2024 and, in the sources reviewed for this module, was still before the Chamber of Deputies; check its current status.

**Closest to home: institutional policy.** For most people, AI governance arrives as the policy of an employer, university, professional body or regulator, which sits on top of law. A good policy states what tools are approved, what information may be entered, what must be disclosed, who is accountable for decisions and how errors are contested. That is the structure of your own Personal AI Use Charter.

**How to stay current.** Laws on this topic change between semesters. Prefer primary sources (the legal text, the regulator's page, the court docket) and dated legal analyses from reputable firms or policy institutes over summaries; record the date of every legal fact you cite.

#### Exercises (about 4–5 minutes each)

1. **Recall — Remember.** Name the four tiers of the EU AI Act and give one example of each.
2. **Explain — Understand.** In two sentences, explain why an executive order alone cannot override state AI laws.
3. **Classify — Apply.** Place each use in an EU tier: (a) a chatbot on a university website; (b) a tool that ranks scholarship applicants; (c) an AI spam filter; (d) a realistic AI-generated video used in an advertisement.
4. **Compare — Analyze.** Apply both models to an AI tool that screens internship applicants. What would the EU require (and from when)? What applies where you live or work?
5. **Judge — Evaluate.** Which approach, the EU's or the U.S.'s, better protects people affected by AI decisions, and which is easier for an organization to follow? Give one reason for each answer and state what evidence you would need.

<details>
<summary>Self-check notes</summary>

- **Exercise 1:** Prohibited (social scoring); high-risk (hiring); transparency (chatbots, AI-generated content); minimal risk (spam filters).
- **Exercise 2:** Preemption of state law normally comes from Congress through statute, or from a court finding of conflict with federal law; an executive order directs executive agencies and funding but is not a statute.
- **Exercise 3:** (a) transparency; (b) high-risk (education and access to benefits); (c) minimal; (d) transparency (marking by the provider and disclosure by the deployer for realistic deepfakes).
- **Exercise 4:** The EU would treat it as high-risk employment AI, with duties from December 2027; in the U.S. the answer depends on location (for example, New York City bias audits), and federal anti-discrimination law applies.

</details>

#### Recommended learning resources

| | Resource | Type · time | Why it is useful |
|---|---|---|---|
| **Start here** | [Where State AI Legislation Stands Half Way Into 2026](https://www.techpolicy.press/where-state-ai-legislation-stands-half-way-into-2026/) — Tech Policy Press | Policy analysis (press tier) · 2026 · about 10 min | The U.S. state and federal picture, including the preemption effort |
| Optional | [EU AI Omnibus enters into force, amending the AI Act](https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act) — White & Case | Legal analysis · 2026 | What changed in the EU timeline and what did not |
| Optional | [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — NIST | Government framework · 2023 | The voluntary U.S. framework |
| Optional | [Colorado pulls back on AI regulation](https://www.dlapiper.com/en-us/insights/publications/2026/05/colorado-pulls-back-on-ai-regulation) — DLA Piper | Legal analysis · 2026 | A case study of a state law replaced before it took effect |
| Advanced | [State AI laws under federal scrutiny](https://whitecase.com/insight-alert/state-ai-laws-under-federal-scrutiny-key-takeaways-executive-order-establishing) — White & Case | Legal analysis · 2026 | What the December 2025 executive order can and cannot do |

#### Quiz 4.5 (8 minutes; 80% to pass; retakes allowed)

**Q1. (Remember)** Under the EU AI Act, into which tier does AI used for hiring decisions fall?
- A. Prohibited
- B. Minimal risk
- C. Not covered by the Act
- D. High-risk

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Hiring AI is allowed, but with strict duties.
- **B — Incorrect.** Minimal risk covers uses such as spam filters.
- **C — Incorrect.** The Act expressly covers employment uses.
- **D — Correct.** Hiring is a listed high-risk use, with obligations now due from December 2027.

</details>

**Q2. (Understand)** What did the 2026 Digital Omnibus change about the AI Act's timeline?
- A. It repealed the AI Act
- B. It postponed the high-risk obligations (to December 2027 for stand-alone uses and August 2028 for embedded products) while Article 50 transparency duties still applied from August 2026
- C. It postponed every obligation, including transparency, to 2028
- D. It applied the AI Act directly to all U.S. organizations

<details>
<summary>Answer and feedback</summary>

**Correct answer: B**

- **A — Incorrect.** It amended the Act; it did not repeal it.
- **B — Correct.** The heavy high-risk regime moved, but transparency duties and enforcement powers did not (apart from a marking grace period to December 2026 for existing systems).
- **C — Incorrect.** Transparency duties were not postponed to 2028.
- **D — Incorrect.** The Act applies to those who place AI on the EU market or whose output is used in the EU, not to all U.S. organizations.

</details>

**Q3. (Understand)** What happened to Colorado's 2024 comprehensive AI law?
- A. It took full effect in February 2026 without changes
- B. It was struck down by the Supreme Court
- C. It became the model for a federal statute
- D. It was repealed and replaced in May 2026, before taking effect, with a narrower law on automated decision-making, effective January 2027

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** The original law never took effect.
- **B — Incorrect.** The legislature repealed and replaced it; no court struck it down.
- **C — Incorrect.** There is no comprehensive federal AI statute.
- **D — Correct.** The replacement (SB 26-189) is narrower and takes effect on 1 January 2027, subject to rulemaking.

</details>

**Q4. (Apply)** A company uses an AI chatbot on its website and publishes realistic AI-generated product videos in the EU. Which EU duty most clearly applies?
- A. Transparency: tell people they are interacting with AI, and mark and disclose synthetic content as Article 50 requires
- B. A ban on using chatbots
- C. No duties, because these are minimal-risk uses
- D. High-risk documentation for every video

<details>
<summary>Answer and feedback</summary>

**Correct answer: A**

- **A — Correct.** Chatbots and synthetic content carry transparency duties that applied from 2 August 2026, with a marking grace period for older generative systems.
- **B — Incorrect.** Chatbots are permitted.
- **C — Incorrect.** Transparency duties apply to chatbots and AI-generated content.
- **D — Incorrect.** Product videos are not a listed high-risk use.

</details>

**Q5. (Evaluate)** Which statement fairly compares the EU and U.S. approaches?
- A. The EU approach is simply strict and the U.S. approach is simply weak
- B. Both approaches are identical
- C. Neither approach addresses hiring tools
- D. The EU offers one predictable but slower-moving rulebook; the U.S. allows more local experimentation with less predictability and uneven protection

<details>
<summary>Answer and feedback</summary>

**Correct answer: D**

- **A — Incorrect.** Each model has trade-offs, and "strict" and "weak" oversimplify both.
- **B — Incorrect.** They differ in who sets the rules and whether the rules are binding.
- **C — Incorrect.** The EU treats hiring as high-risk, and New York City requires bias audits.
- **D — Correct.** This captures the main trade-off without declaring one model better.

</details>

#### Highly cited publications mentioned in this lesson

- European Union. (2024). Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). *Official Journal of the European Union.* Legal text.
- European Union. (2026). Regulation (EU) 2026/1744 amending Regulation (EU) 2024/1689 (the "Digital Omnibus on AI"), in force 27 July 2026. Legal text.
- National Institute of Standards and Technology. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)* (NIST AI 100-1). https://doi.org/10.6028/NIST.AI.100-1
- Executive Order 14365, *Ensuring a National Policy Framework for Artificial Intelligence* (11 December 2025). Legal text.
- Colorado SB 26-189 (signed 14 May 2026); California SB 53, Transparency in Frontier Artificial Intelligence Act (signed 29 September 2025, effective 1 January 2026). Legal texts, status as of October 2026.
- Cyberspace Administration of China et al. (2025). *Measures for Labeling Artificial Intelligence-Generated Content* (effective 1 September 2025). Legal text.

---

## Section 3 — Apply and Reflect

**Time:** 145 minutes · Activity 1 (50 min) · Activity 2 (35 min) · Personal Eval Set re-run (20 min) · SEATS practice (10 min) · cautions (3 min) · Field Journal Entry 8 (10 min) · charter draft (12 min) · key takeaways (5 min)

### Activity 1: The Provenance Lab (50 minutes)

You will practice checking the origin of three online items, using credentials where they exist and lateral reading where they do not.

**Choose your items (5 min).** Select **three** items: images, short videos or screenshots of claims. If your course site provides a practice set, use up to two items from it (ideally one with Content Credentials and one without); otherwise find them yourself. Include at least one item that circulated on social media. Do not choose personal images of private individuals.

**Steps**

1. **Credentials (10 min).** Upload each file (original files, not screenshots, whenever possible) to the free [Content Credentials verify tool](https://contentcredentials.org/verify). Record what it reports: creator, tools, edits, signer and any statement about AI use. If none is found, record that and write two possible reasons.
2. **Lateral reading (20 min).** For each item, spend up to six minutes: Who first posted it? What do independent, reliable sources say about the event, account or claim? Does a reverse image search show earlier versions? Note anything you cannot determine.
3. **Detector check (optional, 5 min).** If you use an AI-detection tool, record its output separately and label it "weak signal."
4. **Judge (5 min).** Assign a judgment ("likely authentic," "likely misleading," "cannot tell") and a confidence level (low, medium, high) with one sentence of reasoning.
5. **Reflect (5 min).** Write three sentences: what the credentials told you, what they did not, and which check proved most useful.

**Provenance log**

| Item | Credentials found? | What they say (creator, tools, AI use) | Lateral reading: first source and independent confirmation | Detector output (if used) | Judgment and confidence |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |

**Completion criteria:** log complete for three items; a judgment and confidence for each; a three-sentence reflection that distinguishes provenance from truth; a statement of which AI tool you used, if any, and how.

### Activity 2: Footprint Estimate (35 minutes)

Estimate the energy use of **one AI workflow you actually use**, such as weekly report drafting, a month of image generation or daily meeting summaries.

**Steps**

1. **Describe and count (5 min).** Describe the workflow and count prompts or generations per month, separating text from images.
2. **Choose per-item values (5 min).** Choose a low and a high energy value per item from Chapter 4.4 and write one sentence on why you chose them.
3. **Calculate (10 min).** Compute a monthly range in watt-hours and kilowatt-hours. Convert it to an everyday comparison.
4. **Boundary and omissions (5 min).** List what the estimate leaves out (for example, training, hardware manufacture, water used to generate electricity, your own device) and the two assumptions that most affect the result.
5. **Context and decision (10 min).** Write about 100 words answering: *What does this use accomplish? Would a lower-footprint alternative do as well? What is one change, if any, you would make?* Avoid concluding that the number is "good" or "bad" without stating the value judgment behind it.

| Item | Your notes |
|---|---|
| Workflow description | |
| Monthly count (text / images) | |
| Low and high per-item values and sources | |
| Monthly range (Wh and kWh) | |
| Everyday comparison | |
| Two assumptions that matter most | |
| What the estimate leaves out | |
| Value judgment and any change | |

**Completion criteria:** a low–high range with units; stated assumptions and omissions; a comparison; and a 100-word reflection that separates the *estimate* from the *value judgment*.

### Personal Eval Set re-run (20 minutes)

Re-run the Personal Eval Set from Module 3, ideally with the same tool, and extend it with a bias check.

1. **Re-run (8 min).** Run your six tasks again using the same briefs. Record the new scores beside the old ones. Note any score that changed and a possible reason (tool update, different wording, chance).
2. **Paired-prompt fairness probe (8 min).** Choose **one** task in which a person is described (for example, drafting a reference, summarizing a profile or evaluating a case). Create two versions that differ only in one detail that should not matter, such as a name associated with a different cultural background, gender or age. Compare the outputs for tone, assumptions, level of detail and recommendations. A single pair is an *anecdote*, not a measurement; if you notice a difference, repeat with two or three more pairs before drawing a conclusion.
3. **Record (4 min).** Add a row to your eval table: probe description, what differed, what stayed the same, and your confidence that this reflects a pattern. Do not enter confidential data about real people.

**Completion criteria:** updated score table with notes on any changes; one completed paired-prompt probe with a statement of its limits.

### Critical thinking in practice: SEATS (10 minutes)

For claims about AI and society, the **Source** and **Alternatives** steps matter most. Ask who produced the claim and what they gain from it (a company reporting its own energy use, an advocacy group, a vendor, a regulator), and then ask what else could explain the numbers (different definitions, time periods, populations or measurement boundaries).

**Worked example.** A vendor's brochure says: *"Our AI screening tool reduces hiring bias by 90%."*

| Step | Question | Applied to this claim |
|---|---|---|
| **Source** | Where does it come from? | The seller, with a financial interest; no author or study cited |
| **Evidence** | How strong is the support? | Unknown. Is there an independent audit? What was measured, on whom, and compared with what baseline? |
| **Alternatives** | What else could explain it? | The tool may reduce one measure of bias and increase another; the comparison may be to a poor baseline; results may reflect a favorable sample |
| **Test** | Can I check it? | Request the audit report (for example, the summary New York City requires), group-level error rates and how disputes are handled; ask for references from independent users |
| **Stakes** | What if it is wrong? | High: people may be wrongly rejected, and the organization may face legal liability |

**Conclusion:** the claim is unsupported until independent, group-level evidence is shown.

**Your turn.** Choose one claim about AI's effects on work, fairness, information, the environment or regulation from your own reading this week. Write a five-row SEATS table like the one above, and state in one sentence what you would need to see before repeating the claim.

### Before you move on: practical cautions

- **Best practice:** Ask who is affected by an AI system and how its performance differs across groups, not only how well it works on average.
- **Common pitfall:** Treating one striking statistic about jobs, energy or bias as the whole story, or repeating a figure without its date and source version.
- **Limitation:** Much evidence on AI's social effects is early, local or produced by interested parties, and laws differ by place and change quickly.
- **Assumption to check:** "AI is neutral because it is mathematical." Models reflect the data, design choices and incentives behind them. Equally, "AI is biased, so humans are better" is untested without a comparison: Chapter 4.2's lending evidence shows that both can be biased in different ways.
- **Caution on detectors:** Never treat an AI-detector score as proof of authorship or misconduct.

**Takeaway:** For claims about society, the Source and Alternatives steps of SEATS matter most.

### Personal AI Use Charter — wider-responsibility draft (12 minutes)

Add to your Module 3 charter a short section on responsibilities beyond your own work. Write one or two sentences for each:

| Topic | Draft commitment |
|---|---|
| **Fairness:** how I will check or question AI outputs that affect people | |
| **Information:** what I will verify (provenance, source) before sharing or citing AI-assisted content | |
| **Work and people:** how I will treat colleagues' or students' learning and roles when I adopt AI | |
| **Footprint:** one proportionate action, such as choosing lighter tools for simple tasks | |
| **Rules:** which law or institutional policy applies to my use, and where I will check it | |

*This section will be carried into the capstone charter in Module 5.*

### Field Journal Entry 8 — Weighing costs and benefits (150–250 words)

1. Compare this entry with Entry 7. How did the labs and readings change your view of the issue you named?
2. For one issue in this module, state the strongest argument on each side and the evidence you would need to decide between them.
3. Which SEATS step was hardest in the labs, and why?
4. What is one commitment from your charter draft that you will act on this month?

### Key takeaways

- **Exposure is not displacement.** Payroll data show no widespread displacement so far but a widening gap for early-career workers in exposed occupations; the evidence is observational and the figures are updated frequently.
- Bias enters through **data, proxies and design**. Check performance **by group**, not only on average, and remember that fairness definitions can conflict.
- Content Credentials show **origin**, not truth; their **absence proves nothing**; **AI detectors are weak evidence** and are biased against some writers; lateral reading is the dependable fallback.
- One prompt is small, but **aggregate and local footprints are large and growing**. Estimate with **ranges, boundaries and stated assumptions**.
- The **EU** has one phased, risk-based law (high-risk duties now due December 2027); the **U.S.** combines voluntary federal guidance with state and city laws and an unresolved federal–state conflict. Check dates and primary sources.

### What you submit to open Module 5

| Requirement | Detail |
|---|---|
| Chapter quizzes | Pass all five (80% or higher; retakes allowed) |
| Activities | Submit Activity 1 (provenance log) and Activity 2 (footprint estimate) |
| Eval set | Submit the re-run table with the paired-prompt probe |
| Charter | Submit the wider-responsibility draft |
| Field Journal | Submit Entries 7 and 8 |

---

## Section 4 — Suggested Reading Guide

**Time:** 40 minutes · Use this section in four moments: when you start the module (5 min), before each chapter quiz (15 min in total), before the activities (5 min) and when you want to go further (15 min).

This guide does not add new content. It tells you what to read, watch and review, in what order, to prepare for the quizzes and activities. The *Start here* resources are already included in the chapter time budgets.

### Part A. Study map (5 minutes, at the start of the module)

| Chapter | What you should be able to explain | *Start here* resource | Quiz focus |
|---|---|---|---|
| 4.1 Work and the Economy | Exposure versus displacement; ILO findings; the Stanford payroll results and their limits | Stanford Digital Economy Lab, August 2026 update | Defining exposure; the 25% and 3.3% figures; why observational data cannot prove cause |
| 4.2 Bias and Fairness | Proxies, unrepresentative data, group-level testing; the health-care, face-analysis, hiring and lending cases; conflicting fairness definitions | Obermeyer et al. (2019), abstract and Figure 1 | The cost proxy; why averages mislead; value judgments in fairness |
| 4.3 The Information Ecosystem | What credentials record and do not prove; lateral reading; AI and news survey figures; detector bias | contentcredentials.org | Absence of credentials; the 61.3% finding; what to do with a viral video |
| 4.4 The Material Footprint | Per-prompt figures and the effect of boundaries; task differences; IEA totals; how to make a range estimate | Google Cloud blog on inference impact | Computing a range; why estimates differ; balanced summary |
| 4.5 Governing AI | EU tiers and 2026 timeline; U.S. patchwork, Colorado and the executive order; comparison | Tech Policy Press overview | Hiring as high-risk; Omnibus changes; Colorado; fair comparison |

### Part B. Quiz-readiness checklist (15 minutes, before each quiz)

Before each quiz, read the chapter's bold terms and the *Self-check notes*, then see whether you can answer "yes" to every line without looking.

**Chapter 4.1**
- ☐ I can define exposure and displacement and give the ILO's two headline figures.
- ☐ I can state what the Stanford update found and name two reasons it does not prove that AI caused the gap.
- ☐ I can explain why productivity gains and employment effects are different outcomes.

**Chapter 4.2**
- ☐ I can explain the proxy in the health-care algorithm and why race was not needed as an input.
- ☐ I can compute overall accuracy from two group accuracies and explain why the average misleads.
- ☐ I can explain why fairness involves value judgments.

**Chapter 4.3**
- ☐ I can state what Content Credentials record, what their presence shows and what their absence shows.
- ☐ I can describe lateral reading and apply it to a viral item.
- ☐ I can explain the detector finding of Liang et al. and what evidence is better than a detector score.

**Chapter 4.4**
- ☐ I can state Google's reported per-prompt figures and name three reasons for differing estimates.
- ☐ I can multiply a count by a low and a high value and convert Wh to kWh.
- ☐ I can give a balanced summary that distinguishes per-prompt, global and local scales.

**Chapter 4.5**
- ☐ I can name the EU tiers and say where hiring AI falls.
- ☐ I can describe what the 2026 Omnibus did and did not delay.
- ☐ I can explain the U.S. patchwork, what happened in Colorado and why an executive order is not a statute.

**Quiz tips.** Read all four choices before answering. For numbers questions, write down the arithmetic and the units. For law questions, look for the option that matches the dates and wording in the lesson. If two choices look correct, ask which one the lesson actually states. Use the *Answer and feedback* panel after each attempt: the explanations for wrong choices are often the most useful part.

### Part C. Preparing for the activities (5 minutes)

| Before… | Re-read | Prepare |
|---|---|---|
| **Activity 1: Provenance Lab** | Chapter 4.3 (credentials, lateral reading, detectors) | Pick three items; open the verify tool and a search engine; have the provenance log ready |
| **Activity 2: Footprint Estimate** | Chapter 4.4 (the five estimation steps and the worked example) | Count your monthly prompts and images; choose your low and high values |
| **Eval set re-run** | Chapter 3.4 (scoring, criteria drift) and Chapter 4.2 (group-level testing) | Open your Module 3 table; choose one task that describes a person |
| **Charter draft and Field Journal Entry 8** | Your Entry 7, Chapter 4.5's section on institutional policy | Look up your organization's or institution's AI policy |

### Part D. Go further: choose your path (15 minutes)

Pick **one** path. None is required.

**Applied path (for practitioners and decision-makers)**
1. [Digital News Report 2026: executive summary](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary) — Reuters Institute (skim, 8 min); find one finding about your country or region
2. Your organization's AI-use policy (7 min); compare it with the five rows of your charter's wider-responsibility section

**Research path (for those who read papers)**
1. Kleinberg, Mullainathan & Raghavan (2017), abstract and statement of the main result (8 min)
2. The abstract and methods of Elsworth et al. (2025), noting how the measurement boundary is defined (7 min)

**If you have only 15 minutes before a deadline:** reread the *Key takeaways* above, the Part B checklist for the chapter you found hardest, and the SEATS table in the Course Guide.

### Key terms from this module

| Term | Meaning |
|---|---|
| Exposure | The extent to which an occupation's tasks could be affected by AI |
| Displacement | Jobs or hours actually lost |
| Automation versus augmentation (labor) | AI performs tasks in place of workers versus assists workers who retain the role |
| Proxy variable | A measurable stand-in for a quantity that is hard to measure, which can carry bias |
| Group-level testing | Comparing performance and error types across groups |
| Disparate impact | A practice that falls disproportionately on a protected group, regardless of intent |
| Content provenance / Content Credentials | A signed record of a file's origin and edits (C2PA standard) |
| Lateral reading | Leaving a page to check what other sources say about it |
| Perplexity | A measure of how predictable text is to a language model; low-perplexity writing is more likely to be flagged by detectors |
| Inference | Running a trained model to produce an output; the activity that consumes energy each time a model is used |
| Watt-hour / kilowatt-hour / terawatt-hour | Units of energy: 1 kWh = 1,000 Wh; 1 TWh = 1 billion kWh |
| Risk-based regulation | Obligations that increase with the level of risk of a use |
| High-risk (EU) | Uses such as hiring, credit and education that carry strict duties |
| Preemption | When a higher level of government's law overrides a lower level's |
| NIST AI RMF | Voluntary U.S. framework: Govern, Map, Measure, Manage |
| SEATS check | Source, Evidence, Alternatives, Test, Stakes |

**Next:** Module 5 brings AI into your personal life and ends the course: privacy, flattering assistants, AI companions, learning with AI and how to read predictions about the future. It concludes with your capstone, the Personal AI Use Charter. Module 5 opens once you have met the requirements in "What you submit to open Module 5."

