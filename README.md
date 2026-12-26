# Postpartum Depression vs. Baby Blues — Reddit NLP Research

Academic NLP project on postpartum mental-health self-reports, combining manual annotation, prompt engineering, LLM evaluation, traditional text classification and statistical analysis.

**Public portfolio edition:** read the research notebooks on GitHub, or run the public demo with six original annotation interfaces on fictional data. Original source texts and row-level annotations are private.

## Research objectives

1. Can a supervised text classifier distinguish explicit self-reports of PPD from baby blues, and how does masking the condition names affect performance?
2. Can structured LLM prompts identify explicit self-reports, uncertainty and related fields reliably enough for exploratory dataset annotation?
3. How do posts expressing uncertainty about PPD differ from posts self-reporting current PPD in symptom prevalence and timing since childbirth, and does adjusting for timing account for the difference in crying?

## Workflow

- Processed 1,025,020 Reddit submissions across four parenting/postpartum communities; selected 22,928 keyword-matched posts.
- Manually annotated 100 posts and reviewed the binary pilot subset for historical mentions and primary focus.
- Designed structured annotation prompts and used Gemini for a 100-post pilot, disagreement analysis and a partial larger-scale experiment (299 archived annotations of a 2,000-post allocation).
- The remaining 22,828 posts were processed using Claude Haiku, duplicate-text label reuse and keyword filtering; not all posts were individually submitted to an LLM.
- Developed interactive annotation and validation widgets, and evaluated agreement with manual labels.
- Explored TF-IDF and logistic regression for pilot text classification; used statistical tests and logistic regression for the follow-up research question.

![Post label distribution](figures/figure1_label_distribution.png)

## Key results

| Evaluation | Result | Scope |
|---|---:|---|
| Gemini pilot | 82% agreement, kappa 0.76 | 100 manually annotated posts |
| Haiku validation | 95% agreement, kappa 0.9333 | 40 stratified sampled posts |
| Keyword-filter review | 100% agreement | 50 sampled posts, after final manual review |
| BOTH review | 42/57 confirmed | 8 explicit transitions |
| Masked text classification | 73.1% accuracy | 26 focused posts, 4-fold CV |
| Unmasked text classification | 88.5% accuracy | Same 26 focused posts and folds |

Gemini and Haiku evaluation samples differ, so their agreement figures are not a controlled head-to-head comparison. The classification experiment is exploratory: explicit condition words are potential shortcuts, and the sample is small.

## Follow-up analysis: uncertainty vs. current PPD

Following the professor's suggested research question, UNCERTAIN posts and current PPD posts (historical mention NO or MIXED) were restricted to primary focus YES. The final groups contained 1,918 and 3,376 posts, respectively.

All 13 symptoms were compared using Pearson chi-square tests, Holm correction and phi effect sizes. Four symptoms differed after correction. The full aggregate table is in [symptom_statistical_comparison.csv](results/symptom_statistical_comparison.csv).

![Significant symptom differences](figures/figure3_symptom_differences.png)

Crying appeared in 37.38% of UNCERTAIN and 24.56% of current PPD posts (Holm-adjusted p = 7.60e-22; phi = 0.136). Median timing was 11.0 vs. 17.2 weeks postpartum (Mann–Whitney p = 3.57e-29). In logistic regression on 3,840 posts with timing data, crying remained associated with uncertainty after adjustment for log-transformed postpartum weeks (OR 1.64, 95% CI 1.42–1.89), and in the full 13-symptom model (OR 1.68, 95% CI 1.45–1.95). Timing alone does not explain the observed association; these models do not establish causality.

## Project structure

| File | Purpose |
|---|---|
| [Public_Demo.ipynb](notebooks/Public_Demo.ipynb) | Run all six annotation/review interfaces on fictional examples and view aggregate results |
| [dataset_creation.ipynb](notebooks/dataset_creation.ipynb) | Collection, preprocessing, manual annotation, review and baseline classification |
| [LLM_Annotation.ipynb](notebooks/LLM_Annotation.ipynb) | Gemini prompt design, annotation experiments and evaluation |
| [Haiku_Analysis.ipynb](notebooks/Haiku_Analysis.ipynb) | Dataset exploration, statistical comparison and manual validation |
| [PPD_Baby_Blues_Research.ipynb](notebooks/PPD_Baby_Blues_Research.ipynb) | Classification experiments with and without explicit condition-name masking |
| [Annotation prompt v2](prompts/annotation_prompt_v2.txt) | Detailed Haiku annotation instructions and output schema |
| figures/, results/ | Original aggregate plots and research results |

## Run the public demo

From the repository folder:

~~~bash
python -m pip install -r requirements.txt
jupyter lab
~~~

Open notebooks/Public_Demo.ipynb and run the setup cell and the widget cells you want to explore. All examples are fictional; their labels and saved decisions are not part of the research dataset or reported metrics. The tools write only to separate temporary demo directories.

The four research notebooks retain the original workflow and selected recorded aggregate outputs. They are intended for inspection; their full pipeline requires the original private CSVs and, for new LLM requests, explicitly authorized API access. The public package cannot reproduce the original study from scratch. No live API call is required for the demo.

## Contributions and AI-assisted development

- The project author completed the manual annotations, manual review and validation checks.
- The professor assisted with part of the annotation work.
- The code was developed with AI assistance. The author reviewed the generated code and checked its behavior and results during the project.

## Privacy and limitations

Only aggregate statistics, code, annotation instructions and fictional examples are distributed. Original Reddit texts, identifiers, per-post labels, annotation notes and identifying excerpts are withheld; private data is excluded by .gitignore. Do not commit any private dataset, API keys or notebook outputs generated from private inputs.

The labels represent explicit user self-reports, not clinical diagnoses. Keyword selection, automated annotation error, missing timing, small validation samples, potential shortcut learning and the nonrepresentative population of Reddit users limit interpretation. Findings are exploratory associations, not causal evidence or medical advice.
