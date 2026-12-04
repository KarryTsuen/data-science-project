# E-bike governance in Guangzhou — project archive

**CISC7204 Data Science and Data Visualization · Class A · Team 02**

What do people say about e-bikes in Guangzhou, and what can honestly be counted from it?

This repository holds the whole project: the datasets at each cleaning stage, the notebooks
that document the analysis, every script in the pipeline, the codebook, and the figures.

---

## The question

E-bike policy is argued about in comment threads — parking at metro entrances, delivery
riders on sidewalks, vehicles towed. Each complaint mixes three claims: who is speaking,
what the problem is, and what should change.

The work splits the question in three, and gives each a unit:

| Question | Unit |
| --- | --- |
| Which governance problems and incidents are reported? | one label assignment |
| Who speaks, and from what stance? | one speaker–stance pair |
| Where does the discussion locate them? | one district, one named place |

It does not estimate how many riders break a rule. It measures what a selected corpus of
public discussion says, and states that limit with every figure.

---

## What is in here

| Folder | Contents |
| --- | --- |
| `【1】` | Submission overview and installation guide |
| `【2】` | Datasets at each stage, plus the annotation manual |
| `【3】` | Jupyter notebooks documenting each analysis stage |
| `【4】` | Codebook, and every Python script numbered by pipeline step |
| `【5】` | Visual diagrams interpreting the findings |
| `【6】` | Link to this repository |

## Start here

- **[Codebook](<【4】Codebook - Research explanation documentation/【4】Codebook.md>)** — what every field means and how it was coded.
- **[Installation and test run](<【1】README - Submission overview & installation guide/README.md>)** — how to reproduce the figures.
- **[Visualization notebook](<【3】ipynb documents - for data screening, modelling and visualization/【3D】Data visualization, description and assessment.ipynb>)** — the one notebook that runs end to end.

---

## Data

| Stage | Records |
| --- | ---: |
| Raw corpus after de-duplication | 22,127 |
| After deep noise removal | **20,314** |
| Discussion threads | 2,534 |

Six dimensions are coded per record: speaker type, stance, governance pain points,
events and outcomes, location, and governance recommendations.

The corpus was collected from Xiaohongshu (RedNote) with a Python crawler across 18 hashtags.
The comments were posted publicly and are used here for non-commercial course research. User
names, profile links and other personal identifiers are not included, and no API key or
password appears anywhere in this repository.

---

## Reproduce the figures

```bash
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Open the visualization notebook, choose that environment as the kernel, and run
**Kernel → Restart & Run All**. It reads the final dataset from `【2】`, writes every figure
into a `figures/` folder, and prints the resolved paths first so a wrong path fails visibly.

The map in `【5】` is composed in ArcGIS Pro, so it is supplied as an image rather than rebuilt.

---

## Key findings

- Of 8,856 pain-point assignments, competition with motor traffic takes **16.8%** and
  inadequate non-motorised infrastructure **15.9%**; sidewalk parking or riding adds 12.9%.
- Of 4,506 event assignments, impoundment or an official penalty accounts for **55.1%**,
  against 14.7% for traffic crashes.
- Of 17,173 recommendation assignments, **53.7%** mention stronger enforcement and oversight —
  a wide category that covers lane clearance, registration, impounding and helmet rules.
- The labels are unevenly reliable: administrative geography validates at micro-F1 0.94,
  stance at 0.45. The incident classifier reaches 0.86 recall at 0.41 precision, so its tags
  screen candidate passages rather than count incidents.

**One limitation.** The corpus is a selected sample of one platform. People who post, and
posts a hashtag search can retrieve, are not a random sample of road users; a share of labels
therefore describes the discussion, not the street.

---

## Notes

- The extended pain-point and event labels were induced by the model and consolidated by
  hand. They support the word clouds and are **not** covered by the accuracy validation,
  which applies to the six original dimensions.
- The reference PDFs behind the report are kept in the course working folder rather than here,
  because one of them exceeds GitHub's per-file upload limit.

---

*Course project by Class A, Team 02: Xu Zheng, Tang I Choi, Tan Min Fai Micky, Deng Bo Rui,
Xie Zhi Quan, Kou Chi Wai. Maintained by Zhi Quan Xie.*
