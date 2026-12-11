# SCOTUS Cross‑Ideological Alignment — Part 3 (Closely Divided Cases)

Replication code for:  
**“Who Crosses Over in Close Cases?”**

This repository reproduces the Part 3 analysis of cross‑ideological voting behavior among Supreme Court justices from the 2020 Term through the 2024 Term, restricting attention to closely divided cases.

---

# Overview

Parts 1 and 2 examined cross‑ideological alignment across all cases and across majority vs. dissent votes.  
Part 3 narrows the focus to the cases where crossover matters most — closely divided decisions:

- **Close** cases: the majority had 5 or 6 votes (5–4 and 6–3 decisions)
- **Very close** cases: the majority had exactly 5 votes (5–4 decisions)

For each ideological bloc the analysis estimates each justice’s probability of voting on the same side as the opposing bloc, separately for close and very close cases.

Models are estimated using logistic regression with case‑level clustered standard errors.

---

# Data

The analysis relies on the **justice‑centered dataset** from the Supreme Court Database (SCDB).

To replicate:

1. Download the **2025_01 justice‑centered, citation‑organized** dataset in Stata format from the [Supreme Court Database](http://scdb.wustl.edu/index.php).
2. Place the dataset file in the root directory of this repository.
3. Ensure the file name matches:  
   `SCDB_2025_01_justiceCentered_Citation.dta`

The raw dataset is not included in this repository.

---

# File Structure

The build script generates the files under `data/`, and the analysis scripts generate the figures under `output/figures/`.

```
code/
    00_masterfile.do
    01_build_pairwise_data.do
    02_conservative_analysis.do
    03_liberal_analysis.do

data/
    conservative_close_2020_2024.dta
    liberal_close_2020_2024.dta

output/
    figures/
        part03_conservatives_close.png
        part03_conservatives_veryclose.png
        part03_liberals_close.png
        part03_liberals_veryclose.png
```

---

# Replication Instructions

To reproduce all results:

1. Open Stata (version 18 recommended).
2. Set Stata’s working directory to the repository root (the folder containing `code/` and the SCDB file).
3. Run:

```
do code/00_masterfile.do
```

This will:

- Save two pairwise datasets for the 2020–2024 Terms in `data/`. The build script flags close and very close cases without filtering out other cases.
- Estimate each bloc’s models using `close == 1` for close cases and `close2 == 1` for very close cases.
- Run pairwise comparisons across justices  
- Generate dot‑and‑whisker plots  
- Export figures to `output/figures/`

---

# Methods Summary

- **Sample**: 2020–2024 Terms, closely divided cases  
- **Unit of analysis**: justice‑pair vote  
- **Alignment**: voting on the same side of the case (both majority or both dissent)  
- **Closeness**:
  - Close = majority of 5 or 6 votes (5–4 or 6–3)
  - Very close = majority of exactly 5 votes (5–4)  
- **Estimation**: logistic regression  
- **Standard errors**: clustered by case  
- **Visualization**: margins + marginsplot  

---

# Related Projects

This repository is part of the SCOTUS Cross‑Ideological Alignment Series:

- [Part 1 — Baseline Alignment](https://github.com/financeprofessormckee/Scotus-cross-ideological-alignment-01-baseline)  
- [Part 2 — Majority vs. Dissent](https://github.com/financeprofessormckee/Scotus-cross-ideological-alignment-02-majoritydissent)  
- [Part 3 — Closely Divided Cases (this repo)](https://github.com/financeprofessormckee/Scotus-cross-ideological-alignment-03-closevotes)

---

# License

MIT License.
