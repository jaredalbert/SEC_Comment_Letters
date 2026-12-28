# Execution quality: lit vs. off-exchange (FINRA-reported) trades

Data and code for the study in my comment letter on SEC File No. S7-31-22 (Order Competition Rule).

Sample: 33 thinly traded stocks priced $10 to $50, 12,221 trades, November 15, 2022.

| File | Contents |
|---|---|
| `etd_data.csv` | Trades matched to the prevailing NBBO |
| `Analysis.py` | Computes volume-weighted distance from the nearest NBBO quote, by venue |
| `study_output.csv` | Output of `Analysis.py` |
| `order competition rule letter.pdf` | The comment letter |

To reproduce (requires pandas, numpy, matplotlib): run `python Analysis.py` in this folder.
