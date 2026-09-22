# BanglishSlangBench

## A Leakage-Aware Benchmark for Slang Detection in Romanised Bangla

**BanglishSlangBench** is a benchmark for binary slang detection in Romanised Bangla (Banglish). The benchmark was developed to study slang detection under realistic evaluation conditions, with particular attention to near-duplicate/template leakage, annotation disagreement, model comparison, and human-level agreement.

The accompanying research paper evaluates classical machine-learning models, neural networks, multilingual transformers, and ensemble systems under a group-aware evaluation protocol.

> **Important:** The complete dataset is **not hosted directly in this GitHub repository**. Dataset access is provided manually after an access request.

---

## Dataset Overview

BanglishSlangBench contains:

* **15,495 unique texts**
* **8,308 Slang** instances
* **7,187 Normal** instances
* **20,470 annotation records**
* **9 annotation accounts**
* **10,652 organic texts**
* **4,843 templated/near-duplicate texts**

The primary task is:

```text
Slang = 1
Normal = 0
```

The benchmark should be interpreted as a dataset for **slang, profane, and abusive-expression detection**, rather than as a general hate-speech dataset.

---

## Why Is the Dataset Access-Controlled?

The benchmark combines newly created/collected material with material derived from an existing public Banglish hate-speech dataset.

In addition, some benchmark records originate from social-media content. Personal names and links were removed during preparation, although residual identifying information cannot be completely ruled out.

For these reasons, the complete benchmark is distributed through **manual access requests rather than unrestricted public download**.

The upstream source dataset remains subject to its applicable licence and attribution requirements.

---

## Request Dataset Access

Researchers, students, educators, and other legitimate users may request access by email.

### Contact

**Email:** `alamfatehin@gmail.com`

### Recommended subject

```text
[BanglishSlangBench] Dataset Access Request
```

### Please include

```text
Full Name:
Affiliation / University / Organization:
Country:
Research or Educational Purpose:
Intended Use:
Expected Project Duration:
GitHub / Google Scholar / Personal Profile (optional):
Do you agree to cite the BanglishSlangBench paper? Yes/No
Do you agree to follow the applicable dataset/source licences? Yes/No
```

Requests are reviewed manually. Approved users will receive the appropriate dataset-access instructions.

There is **no automatic download link** for the complete dataset.

---

## Access Policy

By requesting or receiving the dataset, users agree to:

1. Use the dataset only for lawful research, education, benchmarking, or other approved purposes.
2. Respect the licence and attribution requirements of source-derived material.
3. Cite the BanglishSlangBench research paper when reporting results obtained using this benchmark.
4. Give appropriate attribution to upstream datasets where required.
5. Not attempt to identify, contact, harass, target, or profile individuals represented in collected text.
6. Not redistribute the controlled dataset or provide it to third parties without permission.
7. Not use the dataset for discriminatory targeting, harassment, or other harmful purposes.
8. Report accidental personal information or other sensitive material discovered in the dataset to the maintainers.
9. Clearly state the dataset version used in any publication or public benchmark result.

Access may be denied or revoked if these conditions are not followed.

---

## Upstream Dataset

Part of BanglishSlangBench was derived from:

**T. Manzoor, M. S. Omi, A. D. Abir, M. W. R. Araf, T. A. Abir, and F. B. Ashraf, "Banglish (Bengali in English letter) Hate Speech Dataset," Mendeley Data, V1, 2022.**

DOI:

```text
10.17632/58sff5bdxd.1
```

Users must comply with the applicable licence and attribution requirements of the upstream dataset.

---

## Evaluation Protocol

The benchmark uses a leakage-aware evaluation protocol.

Near-duplicate/template families are identified using character-level TF-IDF similarity. Group-aware splitting keeps detected families within a single split or cross-validation fold.

The research paper reports:

* organic test performance
* full-test performance
* templated-part performance
* inter-annotator agreement
* human-ceiling analysis
* bootstrap confidence intervals
* paired statistical comparisons
* calibration analysis
* shortcut analysis
* category-level error analysis

The **organic partition is the primary evaluation partition**.

Results on the templated partition should be treated as a diagnostic rather than as evidence of independent generalisation.

---

## Citation

A formal citation will be added after publication:

> **Citation to be added after publication.**

---

## Repository Contents

At the current stage, this repository intentionally contains only the essential documentation:

```text
BanglishSlangBench/
├── README.md
├── CITATION.cff
└── LICENSE
```

The complete controlled dataset is **not stored in this public repository**.

Code, reproduction scripts, split files, and additional research artifacts can be added later as they become available.

---

## Responsible Use

This dataset contains abusive, profane, and sexually explicit language.

The benchmark may include insulting, sexual, racist, religious, threatening, body-shaming, and other potentially harmful expressions.

Researchers should use appropriate content warnings and avoid reproducing explicit examples unnecessarily.

The benchmark is intended for research and evaluation, not for automated punitive decisions about individuals.

---

## Research Limitations

The benchmark contains annotation disagreement and a relatively small proportion of multi-annotated texts compared with the total corpus.

The human-ceiling analysis should therefore be interpreted as a reference point rather than as a strict theoretical upper bound.

The dataset also contains near-duplicate/template families. Conventional random splitting can produce more optimistic results than the leakage-aware organic evaluation.

Please report the evaluation partition used when citing benchmark performance.

---

## Authors

**Fatehin Alam**
Department of Computer Science and Engineering (CSE)
Port City International University
Chattogram, Bangladesh

**Sayon Baidya**
Department of Computer Science and Engineering (CSE)
Port City International University
Chattogram, Bangladesh

**Sohanur Rahman Sowrav**
Department of Computer Science and Engineering (CSE)
Port City International University
Chattogram, Bangladesh

**Jahid Karim Fahim**
Lecturer, Department of Computer Science and Engineering (CSE)
Port City International University
Chattogram, Bangladesh

---

## Contact

**Fatehin Alam**
Port City International University
Chattogram, Bangladesh

**Email:** `alamfatehin@gmail.com`

For dataset access, licensing questions, corrections, or responsible-disclosure requests, please use:

```text
[BanglishSlangBench] Dataset Access Request
```

---

## Status

**Dataset:** Controlled-access research release
**Code:** Not publicly released yet
**Paper:** Under submission
**Version:** 1.0
