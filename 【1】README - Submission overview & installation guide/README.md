# E-bike Governance in Guangzhou — Final Project Archive

**CISC7204 Data Science and Data Visualization · Class A · Team 02**

Identifying and Analyzing Governance Pain Points and Incidents of E-bikes
Based on Online Community Platform Data: A Case Study of Guangzhou, China

---

## 1. What this submission contains

This archive is the complete working package behind the project. It holds the
datasets at each cleaning stage, the notebooks that document the analytical
pipeline, every script used in that pipeline, the figures reported in the
presentation and report, and the link to the public repository.

| Folder | Contents |
| --- | --- |
| `【1】` | This README — what is included and how to test-run it |
| `【2】` | Annotated datasets at each stage, plus the annotation manual |
| `【3】` | Jupyter notebooks documenting each analysis stage |
| `【4】` | Codebook — every Python script used, numbered by pipeline step |
| `【5】` | Visual diagrams used to interpret the findings |
| `【6】` | GitHub URL of the public repository |
| `【7】` | Reference documents - annual transport reports, regulations and papers |

---

## 2. Datasets (`【2】`)

All files share the same worksheet structure (`Sheet1`), with the record number in
column A and one column per coded dimension from column E onwards.

| File | Records | Description |
| --- | ---: | --- |
| `【2A】Pre-modelling dataset（22127 records）.xlsx` | 22,127 | Raw corpus after de-duplication and the first noise screen |
| `【2B】Data after deep noise removal (20,314 records).xlsx` | 20,314 | Corpus after the second (deep) noise removal |
| `【2D】The final dataset ( annotated version ).xlsx` | 20,314 | Final dataset with all labels, including the extended categories |
| `【2C】Annotation manual.docx` | — | Coding manual used by the human annotators |

### Coded dimensions

| Columns | Dimension | Type |
| --- | --- | --- |
| E | Speaker type | single label, 9 classes |
| F | Stance towards e-bike governance | single label, 7 classes |
| G, H | Governance pain-point types, and the extended labels | multi-label |
| I, J | Event types and outcomes, and the extended labels | multi-label |
| K, L | City / district and specific location | free text |
| N, O | Governance recommendations, main and sub-categories | multi-label |

`【2D】` is the file that `【3D】` reads and that every figure in `【5】` is derived from.

---

## 3. Notebooks (`【3】`)

The pipeline is documented stage by stage. Each notebook explains the reasoning
behind a step, shows the code that produced it and reports what came out.

| Notebook | Stage | Executable end-to-end? |
| --- | --- | --- |
| `【3A】Data acquisition ( web crawler for Xiaohongshu ).ipynb` | Web crawler: 18 hashtags, post titles, body text and comments | No — requires a live Xiaohongshu session and network access |
| `【3B】Data semantic analysis and modelling ( with DeepSeek-v4.1-flash LLM ).ipynb` | LLM semantic coding across the six dimensions | No — requires a DeepSeek API key; the output is frozen in `【2D】` |
| `【3C】Accuracy validation .ipynb` | Human gold standard vs. model labels, confusion matrices | Partly — needs the annotation files listed in §6 |
| `【3D】Data visualization, description and assessment.ipynb` | Frequencies, Sankey diagram, pies, word clouds, heatmaps | **Yes** — reads `【2D】` and writes all figures |

**Why only `【3D】` is fully re-runnable.** Stages A–C depend on resources that
cannot be shipped inside an archive: a logged-in crawler session, a paid API key,
and three human annotators. Their inputs and outputs are therefore preserved as
data files instead, and the notebooks document exactly how each output was
produced. Stage D depends only on the final dataset, so it reproduces every
figure from scratch.

---

## 4. Codebook (`【4】`)

Scripts are numbered in the order they were run. Together they form the full,
reproducible pipeline from raw crawl output to the final annotated dataset.

| No. | Script | What it does |
| --- | --- | --- |
| 1 | `【1】Web crawler Python网页爬虫新程序.py` | Crawls posts and comments for 18 hashtags |
| 2 | `【2】Extract the raw data from the crawler 爬虫结果导出.py` | Exports crawl results into a tabular dataset |
| 3 | `【3】Duplication for the data 小红书爬虫结果联合去重.py` | Removes duplicate posts and comments |
| 4 | `【4】First time noise cancellation …` | First-pass noise removal |
| 5 | `【5】Data Modelling with DeepSeek API …` | LLM semantic coding across the six dimensions |
| 6 | `【6】Second time noise cancellation …` | Deep noise removal: pure hashtags and off-topic threads |
| 7 | `【7】Extract the single incidents 具体单一事件提取.py` | Extracts one concrete incident per thread in 5W+1H form |
| 8 | `【8】Excavation of governance advice …` | Extracts citizens' governance demands and merges synonyms |
| 9 | `【9】Excavation of more governance pain points …` | Extends the pain-point taxonomy beyond the original classes |
| 10 | `【10】Comprehensive data improvement …` | Second-pass speaker and stance coding, label consolidation |
| 11 | `【11】Accuracy Validation …` | Draws the gold-standard sample and builds confusion matrices |
| 12 | `【12】Data visualization …` | Mirror of notebook `【3D】` for reference |

---

## 5. Visuals (`【5】`)

| File | Content |
| --- | --- |
| `【Figure 1】`–`【Figure 8】` | Main result figures used in the report |
| `05-map-and-wordclouds.jpg` | Composite: district map plus location word clouds |
| `【Accuracy Validation 01】What was compared？.jpg` | Validation design: what was compared against what |
| `【Accuracy Validation 02】Headline numbers.jpg` | Agreement and macro-F1 summary |
| `【Accuracy Validation 03–08】Confusion Matrix 01–06` | One confusion matrix per coded dimension |

---

## 6. Installation and test-run

### Environment

- Python 3.11 or later
- Packages: `openpyxl`, `pillow`, `numpy`, `matplotlib`, `jupyter`
- Fonts: Times New Roman (`times.ttf`, `timesbd.ttf`) — present by default in `C:\Windows\Fonts`

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install openpyxl pillow numpy matplotlib jupyter
.\.venv\Scripts\python.exe -m jupyter lab
```

On macOS or Linux use `.venv/bin/python` instead.

### Reproducing the figures (recommended test)

1. Open `【3】\【3D】Data visualization, description and assessment.ipynb`.
2. Select a kernel that uses the environment above.
3. Run **Kernel → Restart & Run All**.

The notebook locates the dataset through a relative path
(`..\【2】Datasets ( annotated ) - with descriptions\【2】The final dataset ( annotated version ).xlsx`),
creates `figures\` inside `【3】` and writes every figure there. The first cell prints
the resolved dataset path and output directory so the run can be verified at a glance.

Expected outputs:

```
【3】\figures\01-speaker-types-and-stances.png
【3】\figures\02-governance-challenges-events-and-outcomes.png
【3】\figures\03-governance-recommendations.png
【3】\figures\04-location-wordcloud.png
【3】\figures\06-heatmap-pain-points.png
【3】\figures\07-heatmap-incidents.png
```

### Re-running the accuracy validation (optional)

`【3C】Accuracy validation .ipynb` needs four workbooks placed beside it:

```
【10】最终版数据（二次标注完成）.xlsx          model labels
人工标注数据集01（已完成）.xlsx                 human batch 1
人工标注数据集02_DONE.xlsx                     human batch 2
人工标注数据集03(1).xlsx                       human batch 3
```

The notebook joins human and model rows on the post text and reports how many
records matched; in the run reported here 584 of 606 records matched (96.4%), the
remainder being posts whose text is absent from the model file.

### Not reproducible by design

`【3A】` and `【3B】` require a live crawler session and a DeepSeek API key. They are
included so that the method can be audited line by line; their results are frozen
in `【2A】`, `【2B】` and `【2D】`.

---

## 7. Notes on the analysis

- **Unit of analysis.** The record is a single comment; comments are additionally
  grouped into 2,533 discussion threads by post ID.
- **Multi-label dimensions.** A record may carry several pain-point or event
  labels; percentages are of valid label assignments, not of records.
- **Coverage.** After the extension pass, 38.7% of records carry at least one
  governance pain-point label; the remainder are opinion, questions or unrelated
  text rather than coding failures.
- **Exploratory categories.** The extended pain-point and event labels were
  induced by the model and manually consolidated. They are reported descriptively
  and are not covered by the accuracy validation, which applies to the six
  original dimensions.
- **Validation design.** Accuracy was assessed per dimension against a human gold
  standard, using confusion matrices rather than a single pooled score, because the
  six dimensions differ substantially in task difficulty.

---

## 8. Interpreting the visuals

The notebook `【3D】` explains each figure in a markdown cell immediately below it,
following the five questions posed in the assignment brief: how the visual applies
effective design guidance in the tradition of Alberto Cairo, and whether it is
**truthful**, **functional**, **beautiful** and **insightful**.

---

## 9. Limitations

- The corpus reflects what was posted publicly on one platform; participation and
  collection criteria shape the distributions.
- Several records may refer to the same real-world incident.
- Annotation of short, ironic and Cantonese social-media text is inherently
  subjective, which bounds achievable agreement on the stance and event dimensions.
- Fonts and library versions can shift word-cloud layout slightly between machines.

---

## 10. Repository

The public GitHub repository is listed in `【6】`.
