<p align="center">
  <img src="maddie_logo.svg" alt="MADDIE logo" width="560">
</p>

# MADDIE

**MADDIE** stands for **M**etabolomics **A**ssessment, **D**ata processing, **D**iscovery, **I**nterpretation, and **E**ducation.

MADDIE is a human-supervised large language model (Claude) skillset that takes untargeted LC-MS/MS metabolomics data from a raw feature table to referenced, testable biological hypotheses within hours. It accompanies the paper:

> **MADDIE: A human-supervised language model workflow aids biological interpretation of untargeted metabolomics experiments**
> Heath H, de Pessemier B, Patel L, Wang C, Lee K, Seo J, Nelson M, Caraballo-Rodríguez AM, Zemlin J, Charron-Lamoureux V, Kang KB, Wang M, Brito A, Mannochio Russo H, Knight R, La Frano MR, Dorrestein PC.
> *(citation and DOI to be added upon publication)*

## Why MADDIE?

Untargeted metabolomics can reveal rich biology, but the complexity of analysis, annotation, and interpretation keeps it out of reach for many researchers. MADDIE starts from your question, hypothesis, or project goal and guides you through quality control, statistics, molecular networking, literature and repository-level evidence, and hypothesis generation, with you approving each step.

## How MADDIE works

MADDIE is a set of plain-language instructions that the language model reads at run time. It is packaged as one Claude skill (a router file, `SKILL.md`, plus reference files) that reads each stage's instructions only when that stage begins.

**Inputs.** Outputs of a GNPS2 [Everything Bagel](https://gnps2.org) job (feature table, library annotations, network files, task parameters), sample metadata, and a statement of your biological question and group comparisons. Feature tables from other processing software, or tables already filtered or normalized upstream, can also be used; MADDIE records which steps were performed upstream and does not repeat them. Optional inputs (batch information, run order, internal standards) improve QC.

**Workflow.**

| Stage | What happens |
|---|---|
| 1. Data retrieval | Fetches the Everything Bagel outputs (or asks you to attach the files). |
| 2. Part 1: Preliminary analysis | Technical only. Assesses data quality and study design, then recommends each processing and statistics step with its reasons (QC, batch and drift, filtering, normalization, covariates, statistics). A step runs only after you approve it. |
| 3. Part 1 report | PDF report and handoff package (figures, code, per-feature results, decision log), with no biological interpretation. |
| 4. Part 2: Biological interpretation | Starts only when you ask. Groups features that change together into emerging patterns, tests them against the molecular network, the literature, and public data (e.g., MASST), and proposes hypotheses, each with a follow-up test. |
| 5. Part 2 reports | A short main report and a full report, with findings tagged Observed, Inferred, or Speculative, plus a handoff package. |

**Guiding principles.**

- **Human-supervised.** Every decision is assessed, explained, approved by you, run in code, checked, and recorded. Nothing is changed, removed, or restored without telling you and asking.
- **Auditable.** Every decision, its reason, and the code used are saved in a decision log and handoff package so results can be rerun and verified.
- **Separated stages.** Part 2 does not alter Part 1 without your approval, so preliminary results are not biased by prior publications.
- **Limitations are communicated.** Missing inputs, confounders, and sensitivity to processing choices are flagged in the reports.

> MADDIE's output is a first pass, not a final answer. Its statistics and interpretations can contain errors and confounded findings, and must be checked by the user, ideally with a metabolomics expert or biostatistician.

## Getting started

<!-- TODO: add installation instructions for the skill (e.g., Claude Desktop / Claude Code). -->

Start a Claude session with the skill enabled and include the trigger phrase **"MADDIE"** (capitalization does not matter) in your prompt, along with your biological question and desired group comparisons, for example:

```
MADDIE. Compare cases with controls. I want to understand which features differ in
people with IBD to learn more about IBD pathophysiology.
```

Tips from beta-testing:

- Provide as many optional input files as you can, and describe the study design, sample groups, covariates, and aims up front.
- If you care about specific single metabolites, say so in your first prompt; by default MADDIE favors broad patterns.
- Select fewer than five emerging patterns at a time to pursue.
- MADDIE never declares the analysis finished; you decide when to stop.
- QC and prevalence filter recommendations can be conservative. Ask MADDIE to compare several options.

## Versions and updates

The current version of MADDIE is v4.3. 

New versions of the MADDIE skillset are released and maintained in this repository. Check the releases and version history here for the latest version. Each PDF report records the skillset version used at the top.

The analyses in the paper used skillset versions 3.0 and 4.3, all available here.

## Data and code

- Chat transcripts, handoff files, PDF reports, skillset-generated code, and input files for all analyses in the paper: [Zenodo community](https://zenodo.org/communities/ai_bio_skillset_hheath)
- Skillset (including versions 3.0 and 3.4) and figure-generation code: this repository

## Contact

Questions, bug reports, and feature requests are welcome through GitHub issues.
