# E-bike governance in Guangzhou — text coding and visual analysis

**CISC7204 Data Science and Data Visualization · Class A · Team 02**

What do people actually say about e-bikes in Guangzhou, and what can be counted from it?

This repository holds the analysis behind the answer: a six-dimension coding scheme for
20,314 Xiaohongshu comments, the validation of those labels against human coding, and the
figures that follow from them.

---

## 1. The problem

E-bike policy in Guangzhou is argued about in comment threads: parking at metro entrances,
delivery riders on sidewalks, vehicles seized and towed. Each complaint mixes three
different claims — who is speaking, what the problem is, and what should change. Read
individually, the threads are vivid but not countable.

The research question is therefore split in three:

| Question | Unit |
| --- | --- |
| Which governance problems and incidents are reported? | one label assignment |
| Who speaks, and from what stance? | one record, one speaker–stance pair |
| Where does the discussion locate them? | one district, one named place |

The project does not estimate how many riders break a rule, or how dangerous a street is.
It measures what a selected corpus of public discussion says, and it reports that limit
with every figure.

---

## 2. Data

| Stage | Records | File |
| --- | ---: | --- |
| Raw corpus after de-duplication | 22,127 | pre-modelling workbook |
| After deep noise removal | **20,314** | final annotated workbook |
| Discussion threads | 2,534 | grouped by post ID |

The corpus was collected with a Python crawler from Xiaohongshu (RedNote) for 18 hashtags
about e-bikes, registration, cycle lanes and restrictions. Titles, post bodies and
comments were exported as separate text rows.

**Permissions and redistribution.** The text was posted publicly on a social platform. The
project uses it for non-commercial course research. Individual comments are not
redistributed in this repository: the analysis file contains the annotation fields and a
record identifier, and the underlying text remains available on the platform. No usernames,
profile links or personal identifiers are included, and no API keys or passwords appear
anywhere in this repository.

The full data dictionary is in `data/README.md`.

---

## 3. Methods and tools

**Coding scheme.** Six dimensions, each coded per record:

| Dimension | Type | Categories |
| --- | --- | --- |
| Speaker type | single label | 8 (+ dual-role combination) |
| Stance | single label | 7 |
| Governance pain points | multi-label | 12 + *unidentifiable* |
| Events and outcomes | multi-label | 8 + *unidentifiable* |
| City / district, specific place | text | — |
| Governance recommendations | multi-label | 10 main categories |

**Pipeline.** Collection → export → de-duplication → first noise screen → LLM semantic
coding (DeepSeek, JSON mode) → deep noise removal → incident extraction → recommendation
extraction → extended pain-point and event discovery → second-pass speaker and stance
review → validation → visualisation.

**Validation.** Three annotators hand-coded disjoint samples using a written manual.
Human and model rows were joined on the post text (584 matches); a confusion matrix was
built for each dimension and scored with micro-precision, micro-recall and micro-F1.

**Tools.** Python 3.11+, `openpyxl` for the workbook, `pillow` for the Sankey, pies and
word clouds, `matplotlib` for the heatmaps, ArcGIS Pro for the district map, and LaTeX for
the report.

---

## 4. Key findings

**Road-space competition dominates the pain-point labels.** Of 8,856 classifiable
assignments, competition with motor traffic takes 16.8% and inadequate non-motorised
infrastructure 15.9%. Sidewalk parking or riding adds 12.9%.

**Penalties dominate the event labels.** Of 4,506 assignments, impoundment or an official
penalty accounts for 55.1%, against 14.7% for traffic crashes. A corpus of discussion and a
police crash register describe different worlds, and the difference is itself a finding.

**Enforcement is the largest recommendation, but it is a wide category.** 9,219 of 17,173
assignment mention stronger enforcement and oversight (53.7%). The sub-category cloud shows
this covers lane clearance, registration, impounding and helmet rules — requests that point
at different practical actions.

**The labels are unevenly reliable.** Administrative geography validates well
(micro-F1 0.94) and stance does not (0.45). The incident classifier reaches 0.86 recall at
0.41 precision: it can find candidate passages for a reviewer, but its tags cannot be read
as a count of incidents.

**One limitation.** The corpus is a selected sample of one platform. People who post, and
posts a hashtag search can retrieve, are not a random sample of road users; a share of
labels therefore describes the discussion, not the street.

---

## 5. Figures

| Figure | What it shows |
| --- | --- |
| `figures/01-speaker-types-and-stances.png` | Sankey: 20,337 speaker–stance pairs |
| `figures/02-governance-challenges-events-and-outcomes.png` | Pain points (8,856) and events (4,506) |
| `figures/03-governance-recommendations.png` | 17,173 recommendation assignments |
| `figures/04-location-wordcloud.png` | Named places, laid out around a blank centre |
| `figures/05-map-and-word-clouds.jpg` | District map plus the same word cloud |
| `figures/06-heatmap-pain-points.png` | Pain-point categories by district |
| `figures/07-heatmap-incidents.png` | Incident categories by district |

---

## 6. How to run the analysis

### Requirements

```bash
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Reproduce the figures

1. Put the final annotated workbook next to the notebook, or edit the `CANDIDATES` list at
   the top of the configuration cell.
2. Open `notebooks/ebike-governance-visualization.ipynb`.
3. Run **Kernel → Restart & Run All**.

The notebook creates `figures/` and writes every chart there. The first cell prints the
resolved workbook path so the run can be checked at a glance.

### Expected output

```
figures/01-speaker-types-and-stances.png
figures/02-governance-challenges-events-and-outcomes.png
figures/03-governance-recommendations.png
figures/04-location-wordcloud.png
figures/06-heatmap-pain-points.png
figures/07-heatmap-incidents.png
```

The map in figure 05 is composed in ArcGIS Pro from the district counts and the word cloud,
so it is supplied as an image rather than rebuilt by the notebook.

---

## 7. Repository layout

```
data-science-project/
├── README.md                                   this file
├── requirements.txt                            dependencies
├── data/
│   └── README.md                               data dictionary and access note
├── notebooks/
│   └── ebike-governance-visualization.ipynb    analysis and figures
└── figures/                                    output figures
```

The wider archive — datasets, codebook, validation notebook and the 47-page report — is in
the course repository:
<https://github.com/KarryTsuen/CISC7204-MC636838-2026GitHub/tree/main/cisc7204-Class_A-Team_02-FinalProjectArchive>

---

## 8. Credits

Course project by Class A, Team 02: Xu Zheng, Tang I Choi, Tan Min Fai Micky, Deng Bo Rui,
Xie Zhi Quan, Kou Chi Wai. This repository is maintained by Zhi Quan Xie.
