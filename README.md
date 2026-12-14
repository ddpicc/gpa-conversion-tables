# GPA conversion tables (CSV)

An open, source-linked CSV of the reference tables used by [Convert My GPA](https://convertmygpa.com/): the US 4.0 letter bands with their 5.0 and 10-point proportional positions.

The site also documents, page by page, the official Canadian and UK grading scales it compares — with a URL and a checked date for every table. Those are not merged into this CSV, because the point of that work is that the scales do not convert into one another.

## Files

- `gpa-conversion-chart.csv` — 41 rows, one per 0.10 step of the 4.0 scale.

## Columns

| Column | Meaning |
| --- | --- |
| `4.0 GPA` | Position on the 4.0 scale. |
| `Nearest letter (estimate)` | The letter the position maps to on the reference band table. An estimate, not an official grade. |
| `Letter percentage band (reference)` | The percentage range the reference band table assigns to that letter. Bands differ between institutions; this is one published table, not a national rule. |
| `5.0 scale (estimate)` | The same position projected proportionally onto a 5.0 maximum. |
| `10-point (estimate)` | The same position projected proportionally onto a 10-point maximum. |

Proportional columns compare positions on two scales. They do not account for different pass marks, grade thresholds or course weighting, so a projected value is not a conversion an institution would certify.

## Sources

The full source list, with access dates, is on the chart page that publishes this file: <https://convertmygpa.com/gpa-conversion-chart/>.

## License

CC BY 4.0. Reuse it, including commercially, with attribution to <https://convertmygpa.com/>.
