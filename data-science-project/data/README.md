# Data

## Access

The analysis reads one workbook: the final annotated dataset, `Sheet1`, 20,314 rows × 15 columns.

It is **not included in this repository**, for two reasons:

1. the comment text was written by third parties on a public platform, and
2. the file is 3 MB, which is unnecessary weight for a code repository.

It is available from the course archive:

<https://github.com/KarryTsuen/CISC7204-MC636838-2026GitHub/tree/main/cisc7204-Class_A-Team_02-FinalProjectArchive>

Place it beside the notebook, or edit `CANDIDATES` in the configuration cell to point at
your own copy. The notebook prints the resolved path before loading anything, so a wrong
path fails immediately and visibly rather than silently.

## Fields

| Col | Field | Type | Values |
| --- | --- | --- | --- |
| A | `序号` | integer | record number 1–20,314 |
| B | `帖子ID` | text | platform post identifier |
| C | `数据组别` | text | thread group `G1`–`G2534` |
| D | `原文` | text | comment text (truncated summary in this copy) |
| E | `发言者类型` | single label | 8 categories, plus one dual-role combination |
| F | `所持态度立场` | single label | 7 categories |
| G | `治理痛点类型` | multi-label | 12 categories + *unidentifiable* |
| H | `新治理痛点类型` | multi-label | extended labels (exploratory) |
| I | `事件类型和后果` | multi-label | 8 categories + *unidentifiable* |
| J | `新事件类型和后果` | multi-label | extended labels (exploratory) |
| K | `城市及行政区` | text | city and district |
| L | `具体地点` | text | named places, `|`-separated |
| M | `具体单一事件` | text | one incident per thread, 5W+1H |
| N | `治理意见和建议（主类）` | multi-label | 10 main categories |
| O | `治理意见和建议（子类）` | multi-label | specific demand phrases (exploratory) |

Multi-label fields separate values with `|`. A record may carry several labels, so label
counts exceed record counts.

## Counting rules

- split on `|`, trim whitespace, and drop blanks and the markers meaning *none* and
  *unidentifiable*;
- count each label at most once per record;
- the denominator of a share is the number of valid assignments in that column, not the
  number of records.

## Totals used in the figures

| Field | Records with a label | Assignments | Categories |
| --- | ---: | ---: | ---: |
| Speaker type (E) | 20,314 | 20,337 | 8 (+ dual) |
| Stance (F) | 20,314 | 20,314 | 7 |
| Pain points (G) | 6,060 | 8,856 | 12 |
| Events (I) | 4,195 | 4,506 | 8 |
| Recommendations (N) | 12,310 | 17,173 | 10 |

## Explored but not validated

Columns H, J and O were induced by the model and consolidated by hand. They support word
clouds and open questions, and they are **not** covered by the accuracy validation, which
applies to the six original dimensions only.
