# Musa Emin Ozdem

I study how to evaluate AI agents when an apparently successful result leaves an important question open.

[Research papers and data](https://sciencetostartup.com/research/) · [ORCID](https://orcid.org/0009-0002-9130-9101) · [Semantic Scholar](https://www.semanticscholar.org/author/Musa-Emin-Ozdem/2605993567)

### [Multi-agent dynamics and calibration](https://sciencetostartup.com/research/multi-agent-calibration/)

A team of AI agents leaves 145 Chemistry questions for review. Only 120 could still be waiting. What happened to the other 25?

I checked the denominators in Wang and colleagues’ [study of multi-agent debate](https://doi.org/10.18653/2026.emnlp-main.830). Across eight subjects, at least 89 of 1,577 final flags concern cases that would already have closed under an earlier stopping rule. The [interactive comparison](https://sciencetostartup.com/research/multi-agent-calibration/demo/) shows how much we can tell without the individual histories.

I directed the study and reviewed the calculations and their interpretation. OpenAI Codex agents developed the analysis, prepared and tested the code, and drafted the report.

[Paper](https://doi.org/10.5281/zenodo.25777504) · [Code](https://github.com/tirtilaklak/multi-agent-calibration) · [Tables](https://huggingface.co/datasets/muse26/debate-review-queues) · [MMLU-Pro contribution](https://github.com/TIGER-AI-Lab/MMLU-Pro/pull/90)

[The people who already hung up](https://musaeminozdem.com/writing/the-people-who-already-hung-up) · [Cite paper 1.0](https://sciencetostartup.com/research/multi-agent-calibration/citation.bib)

### [Economically valuable knowledge work](https://sciencetostartup.com/research/economically-valuable-knowledge-work/)

A translator sent back [four sentences without a change](https://musaeminozdem.com/writing/four-sentences-no-changes). The clock recorded 230 seconds. How should a manager divide a known total among documents when the only clues are their lengths and the edits?

I compared both rules with the time recorded in two translation studies. Edits came closer in DivEMT. Words came closer in QE4PE until I changed [which clock to use](https://sciencetostartup.com/research/economically-valuable-knowledge-work/demo/). Giving each rule half the weight reduced the pooled discrepancy in both studies. The hours on the timesheet stayed the same.

Sarti and colleagues collected the data. I directed the study and reviewed the estimates and figures. OpenAI Codex agents developed the operational analysis, ran the calculations and drafted the report.

[Paper](https://doi.org/10.5281/zenodo.25777078) · [Reproduce the analysis](https://github.com/tirtilaklak/knowledge-work) · [Aggregate results](https://huggingface.co/datasets/muse26/translation-review-time)

[Cite paper 1.0](https://sciencetostartup.com/research/economically-valuable-knowledge-work/citation.bib)

### [Multimodal agents](https://sciencetostartup.com/research/multimodal-agents/)

A walker asks for a shoe repair shop instead of a bookshop. By the time the call ends, the walker has closed 72% of the distance to the bookshop and 46% of the distance to the shoe repair shop. [Which destination counts?](https://sciencetostartup.com/research/multimodal-agents/demo/)

In 57 DuplexWorld-Omni walks with a recorded change of plan, using the revised stop to measure progress changed six task scores. All eight walks that earned separate credit for reaching the revised stop failed both task calculations. A reviewer who kept only successful walks would lose every one of those examples.

Bhosale and colleagues released the benchmark and recordings. I commissioned this study. OpenAI Codex agents carried out the analysis and drafted the report. The [proposed comparison](https://github.com/duplexworld/duplexworld-benchmark/pull/1) preserves the published grading default.

[Paper](https://doi.org/10.5281/zenodo.25740065) · [Reproduce the analysis](https://github.com/tirtilaklak/multimodal-agents) · [Walking records](https://huggingface.co/datasets/muse26/walking-destinations)

[The bookshop and the shoe repair shop](https://musaeminozdem.com/writing/the-bookshop-and-the-shoe-repair-shop) · [Cite paper 1.0](https://sciencetostartup.com/research/multimodal-agents/citation.bib)

### [Computer use](https://sciencetostartup.com/research/computer-use/)

Suppose two reviewers want different examples of a browser agent doing the same job. On [task 090](https://sciencetostartup.com/research/computer-use/demo/#inspect/090/two), two model names earned full credit. Open either folder and you get the same 95 files.

I counted two examples only when I could point to two distinct episodes. Of 300 WebArena-Pro tasks, 154 have at least one published success. For a second example, 121 tasks qualify by model name and 114 by episode. A pass tells us the benchmark accepted the result. We still need evidence that the agent did what the user asked.

The WebArena-Pro team documented the shared runs. I chose the comparison and verified the code, figures and underlying records. OpenAI Codex agents ran the analysis and drafted the report.

[Paper](https://doi.org/10.5281/zenodo.25735850) · [Reproduce the analysis](https://github.com/tirtilaklak/computer-use) · [Task counts](https://huggingface.co/datasets/muse26/browser-task-coverage) · [Calendar evaluation issue](https://github.com/google-research/android_world/issues/409)

[Two numbers for the same flight](https://musaeminozdem.com/writing/two-numbers-for-the-same-flight) · [Cite paper 1.0](https://sciencetostartup.com/research/computer-use/citation.bib)

### [Scientific discovery](https://sciencetostartup.com/research/scientific-discovery/)

Two graders agreed on 1,147 of 1,200 replies from a quantum sensing experiment. Seven disputed grades still put two AI assistants in opposite orders. In the [corrected report](https://doi.org/10.5281/zenodo.25724697), I chose one grader for both assistants at each checkpoint so they face the same standard. Eleven of twelve leads survive that rule. Ten survive if the lab settles each dispute separately. Both counts hold agreements fixed.

Could the assistants tie at high effort? Neither grader saw a tie. It takes six particular decisions, including a pass on [one unresolved reply](https://github.com/tirtilaklak/scientific-discovery/blob/report-v2.1/review/case0088.md). Two masked AI readings favored a fail. I left the grade open.

Isogawa and colleagues ran the experiment and reported the reversal. I directed the study and take responsibility for the interpretation. OpenAI Codex analyzed the records and drafted the report.

[Reproduce the analysis](https://github.com/tirtilaklak/scientific-discovery) · [Paired grades](https://huggingface.co/datasets/muse26/ramsey-checkpoint-grades) · [Try the decision](https://sciencetostartup.com/research/scientific-discovery/demo/) · [Five papers left to mark](https://musaeminozdem.com/writing/five-papers-left-to-mark)

[Proposed checksum correction](https://github.com/takuyaisogawa/nv-autonomous-experiments/pull/2) · [Cite paper 2.1](https://sciencetostartup.com/research/scientific-discovery/citation.bib)

### [Recursive self-improvement](https://sciencetostartup.com/research/recursive-self-improvement/)

RSIBench stopped nine proposals after one attempt per task. Could a different comparison have kept them in the running? Suppose the same 15 tasks always return a pass or a fail, the search history stays fixed and the screen stops a proposal exactly when it loses at least three paired comparisons. Then either alternative column could reopen all nine tests or none. The [revised working paper](https://doi.org/10.5281/zenodo.25708582) shows why we still need the missing results to tell whether a good change slipped through.

[Reproduce the analysis](https://github.com/tirtilaklak/rsibench-first-attempt) · [Dataset](https://huggingface.co/datasets/muse26/rsibench-first-attempt) · [Choose where to spend 30 attempts](https://sciencetostartup.com/research/recursive-self-improvement/demo/) · [The first column](https://musaeminozdem.com/writing/the-first-column)

[Proposed controller feedback](https://github.com/AgentExams/RSIBench/pull/6) · [Cite paper 1.1](https://sciencetostartup.com/research/recursive-self-improvement/citation.bib)

### [SRE and incident diagnosis](https://sciencetostartup.com/research/sre-incident-diagnosis/)

Two hotel problems account for 39 of 63 joint passes in SREGym’s New group. The remaining eleven tell a different story. This exploratory analysis places bounds on what the public results can establish. In [version 1.1 of the working paper](https://doi.org/10.5281/zenodo.25703136), I compare all 78 pairs of faults and examine two later submissions separately. I reviewed the revision before publication. Page 12 describes how AI assisted the work. The paper has not been peer reviewed.

[Reproduce the analysis](https://github.com/tirtilaklak/sre-incident-diagnosis) · [Derived dataset](https://huggingface.co/datasets/muse26/sregym-mitigation-bounds) · [Make a rollout decision](https://sciencetostartup.com/research/sre-incident-diagnosis/demo/) · [The next twenty customers](https://musaeminozdem.com/writing/the-next-twenty-customers)

[Cite paper 1.1](https://sciencetostartup.com/research/sre-incident-diagnosis/citation.bib)

### [Long-horizon coding](https://sciencetostartup.com/research/when-the-pass-count-holds/)

A coding agent can pass the same number of tests on successive attempts while different tests fail. Which changes would a reviewer miss by looking only at the total?

[Paper](https://doi.org/10.5281/zenodo.25675714) · [Code](https://github.com/tirtilaklak/long-horizon-coding) · [Data](https://huggingface.co/datasets/muse26/swe-ci-test-transitions) · [The 85th test](https://musaeminozdem.com/writing/which-test-failed)

[Try the exercise](https://sciencetostartup.com/research/when-the-pass-count-holds/demo/) · [Test report proposal](https://github.com/SKYLENAGE-AI/SWE-CI/pull/8) · [Cite paper 2.0](https://sciencetostartup.com/research/when-the-pass-count-holds/citation.bib)

### Replication

I welcome a counterexample to the [checkout exercise](https://github.com/tirtilaklak/sre-incident-diagnosis/tree/main/decision). Identify a signal available before the replay that separates a one-time backlog from client retries. Please share the signal and timing in a [repository issue](https://github.com/tirtilaklak/sre-incident-diagnosis/issues) using synthetic or redacted details.

[Writing](https://musaeminozdem.com/writing) · [ScienceToStartup](https://sciencetostartup.com/research/) · [ORCID 0009-0002-9130-9101](https://orcid.org/0009-0002-9130-9101)
