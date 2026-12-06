# Patient privacy budgets for clinical queries

**English** · [简体中文](README.zh-CN.md)

A reading guide for a clinical database in which researchers submit repeated requests for population summaries. It covers how to bound each patient's privacy loss, how to account for releases that different analysts may see together, and how to retain useful answers for rare cohorts.

## Start here

| Question | Start with | What to take from it |
| --- | --- | --- |
| Can privacy loss be tracked for each person over time? | [Feldman and Zrnic, 2021](https://proceedings.neurips.cc/paper_files/paper/2021/hash/ec7f346604f518906d35ef0492709f78-Abstract.html) | Individual accounting and a formal privacy filter for adaptive analyses |
| Can people have different privacy allowances? | [Jorgensen, Yu and Cormode, 2015](https://doi.org/10.1109/ICDE.2015.7113353) | A formal model for heterogeneous privacy preferences |
| What if analysts pool answers across accounts? | [Zhang and He, 2023](https://doi.org/10.1145/3626761) | A multi-analyst database with global and analyst-level privacy accounting |
| Can a refusal disclose information? | [Kenthapadi, Mishra and Nissim, 2005](https://doi.org/10.1145/1065167.1065183) | A classic treatment of the privacy of an answer-or-deny decision |
| Do protected counts still support the original clinical analysis? | [Gieser et al., 2025](https://doi.org/10.1093/jamiaopen/ooaf144) | A real clinical comparison showing that aggregation level changed analytic utility |

A close clinical precedent is pSHARE, a PCORI project by Xiong and colleagues. It studied patient-specific preferences and separate treatment of consented data, with evaluation on public and clinical warehouse data. [pSHARE final report](https://www.ncbi.nlm.nih.gov/books/NBK599332/?report=classic)

## Directory

| File | Use |
| --- | --- |
| [Annotated literature catalog](docs/catalog.md) | Twenty-three primary publications, standards, institutional sources and conference records by topic, with what each supports and what to verify before applying it |
| [Research directions](docs/directions.md) | Four research branches and the evidence needed to compare release workflows |
| [Reference register](references.tsv) | Citation identifiers, titles, venues, DOI where available and official links |

An exposure score, a patient's formal privacy loss, and an analyst's access quota represent different quantities. Start by stating which quantity is being tracked and whose data is protected. Separate operational review of suspicious behaviour from the release mechanism's privacy guarantee. [NIST evaluation guidance](https://csrc.nist.gov/pubs/sp/800/226/final)
