# Factors of regional population decline in Japan

JAIST K417EJ course capstone project. Everything is in one notebook, `population_decline.ipynb`, written in short
blocks that each start with a comment. Every notebook section starts with **Methods used** and ends with a **Results summary**.

This README follows the presentation outline. Each part names the notebook section it comes from.

---

## 1. Introduction

**Background.** Japan's population peaked in 2008 and has been falling since. The decline is uneven: Tokyo still
grows, while rural prefectures such as Akita lose more than 1% of their people every year.

**Motivation.** We want to know *why* some regions shrink faster than others, whether the reasons have changed over
time, and how many people each prefecture will have in 5 and 10 years.

**Questions**
1. What are the leading factors of population decline? Have they changed (~30, 20, 10 years ago vs. now)?
2. Do regions and periods differ? (ANOVA)
3. How will each prefecture's population change over the next 5 and 10 years?

---

## 2. Dataset (notebook section 1)

**Source:** the **Social and Demographic Statistics System** (SSDS, 社会・人口統計体系) of the Statistics Bureau of
Japan, downloaded with the [e-Stat API](https://www.e-stat.go.jp/api/). It covers 47 prefectures from 1975 to 2024.
We use 34 statistics: 6 population counts (to build the outcomes) and 28 candidate factors on family, land and
weather, income, jobs, public finance, education, culture, housing, health, welfare and safety. They come from tables `0000010101`–`0000010212`
([list of SSDS tables](https://www.e-stat.go.jp/stat-search/database?toukei=00200502)).

**Preprocessing**

| Problem | What we did |
|---|---|
| **Missing data** | The census counts people only every 5 years, and some surveys run in other years (housing in years ending 3 and 8, doctors every 2 years). Each gap is filled with the last known value, at most 4 years old. Births start in 1980 and income in 1985, so those analyses start later. |
| **5-year vs. yearly data** | We keep a yearly table for charts and a 5-year table (census years 1975–2020) for the analysis. The 5-year table holds each prefecture's change over the next 5 and 10 years. |
| **English vs. Japanese** | SSDS has English tables (`lang=E`). The Vital Statistics tables by prefecture exist only in Japanese, but we did not need them: SSDS already has births, deaths, fertility and marriages. |
| **Prefecture vs. municipal** | Many towns merged between about 2000 and 2010 (about 3,200 municipalities became about 1,700), and few statistics exist at town level. So we use the 47 prefectures, which have consistent data for 50 years. |
| **Exception: Fukushima** | After 2011 its decline was caused by the nuclear evacuation. Those years are flagged, not deleted: they stay in the charts but are left out of the analyses and models. |

**Merge to one big table:** 34 downloads → one table (2,448 rows × 37 columns) → 47 prefectures yearly (2,350 rows)
→ 5-year table (470 rows). The notebook draws this as a diagram for the slides.

Each change is also split into **births − deaths** (natural change) and **moving in − moving out** (migration).
The two parts add up to the total change (average gap −0.04 percentage points).

---

## 3. What is the leading factor? (notebook sections 2, 2b, 2c, 4)

**3 methods**
1. **Correlation:** how strongly each statistic moves together with population change.
2. **Random forest importance:** how much a tree model relies on each statistic.
3. **Lasso regression:** a regression that pushes unimportant statistics to zero.

Each method picks its top 5 of the **28 candidate factors**. Each top 5 is then judged with the same linear regression, trained on 1985–2005 and
tested on 2010–2020.

**Results**
- **First try, with aging rate:** aging rate is #1 in all three methods. But that is almost obvious: old places have
  more deaths. An old population is a *result* of few births and young people leaving, not a root cause, so we
  leave it out and look again.
- **Without aging rate:** random forest's top 5 predicted best (error 0.97 percentage points):
  - fiscal strength
  - marriage rate
  - doctors
  - never-married women aged 30–34
  - high-school graduates taking jobs in another prefecture

  All three methods agree on **marriage rate** and **doctors**.
- **Feature selection helps:** all 28 factors together predict worse (error 1.22) than any method's top 5
  (0.97–1.11). With only 235 training rows, too many factors make the model learn noise.

**Compare**
- **Over time (2b):** about 30 years ago, income, the share of farming jobs and the local tax base (fiscal
  strength) mattered most. Since about 20 years ago, **marriage rate** has been the strongest factor (correlation
  +0.76 → +0.89).
- **Births vs. moving (2c):**
  - Most of the decline is natural. In 2015–2020 the average prefecture lost about 2.2% through deaths exceeding
    births, but only about 0.8% through moving.
  - Natural change goes with marriage rate, never-married women aged 30–34, and fertility.
  - Moving goes with fiscal strength, farming jobs and income: people leave farming areas for places with jobs.
  - Aging faster goes with low fertility, lower household income and a low marriage rate.
- **Other countries (4):** 19 Asian countries from the [World Bank](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392)
  (no key needed).
  - Doctors and hospital beds point the same way as in Japan.
  - Income points the opposite way. Inside Japan, richer prefectures grow because people move there; richer
    countries grow more slowly because people have fewer children.

**Summary:** 28 candidate factors → 5 selected. The leading factor moved from **money and jobs** (income,
farming) to **family** (marriage). Aging is the strongest
signal, but it is a result of the decline rather than its cause.

*Backup (notebook 2d), for questions:* regression checks of whether a link is real.
- Marriage rate is linked to fertility in both checks.
- Income is linked only between places (cities vs. countryside).
- When a prefecture's own unemployment rises, its fertility falls.
- Traffic accidents show no link.

---

## 4. ANOVA: is the trend the same for each group? (notebook section 3)

**Methods:** following the 7 steps from class.
1. **One-way ANOVA:** do the regions differ in population change 2015→2020? This includes the checks (SD ratio,
   Q-Q plot) and η² for the effect size.
2. **Tukey HSD:** which pairs of regions differ?
3. **Repeated-measures ANOVA:** the same 46 prefectures measured in every 5-year period. Do the periods differ?

**Results**
- **Regions differ:** F(6, 39) = 4.47, p = 0.002. Region explains 41% of the differences (η² = 0.41).
- **Tukey:** **Kanto** (+0.2%) differs from **Hokkaido-Tohoku** (−4.4%) and **Shikoku** (−4.0%).
- **Periods differ strongly:** F = 165, p < 0.001. The average 5-year change fell from +4.5% (1975–1980) to −2.3%
  (2015–2020), and turned negative around 2000.
- Caution: the SD ratio is 2.2, slightly above the rule of 2.

---

## 5. Model: predicting population 5 and 10 years ahead (notebook section 5)

**3 methods**
1. **Naive:** the change of the last 5 years simply repeats. This is the baseline to beat.
2. **Linear regression.**
3. **Random forest**, with its settings tuned on a validation period (2005 → 2010).

The inputs are the top 5 statistics from part 3, **aging rate**, and the change of the previous 5 years. Aging rate
is not a root cause, but it is a strong early warning: an old population today means more deaths in the coming years. The models are tested on
years they have not seen: 2015 → 2020 for 5 years ahead, and 2010 → 2020 for 10 years ahead.

**Results**

| Model | Error, 5 years ahead | Error, 10 years ahead |
|---|---|---|
| Naive (trend repeats) | **0.55** | 1.93 |
| Linear regression | 0.72 | **0.98** |
| Random forest | 0.80 | 1.34 |

*Error = mean absolute error, in percentage points of population change.*

- Over 5 years, the recent trend is hard to beat. Over 10 years, the factors help a lot.
- **Aging rate helps the long-term forecast:** without it, the 10-year error was 1.34 (linear regression) and 3.18
  (random forest).
- The random forest was never the best. With only 46 prefectures, simpler models work better.
- **Forecast for the 46 prefectures:** 124.3 million (2020) → 123.5 million (2025) → 119.9 million (2030).
  - Akita (−14.4% by 2030), Iwate and Aomori shrink fastest.
  - Only Tokyo (+5.7%) and Okinawa (+1.3%) still grow.
- **Check against the real 2024 population:** correlation 0.97, so the order of prefectures is right. The average
  error is 1.2 percentage points.

---

## 6. Summary

1. **Aging is the strongest signal but not the root cause.** Fewer marriages lead to fewer births, which leads to
   an older population and more deaths than births. It is still useful as an early warning in the forecast.
2. **Most of the decline is natural** (births − deaths), not people moving away. Moving decides who grows: the
   Tokyo area, where the jobs and tax base are.
3. **The leading factor changed** from money (~30 years ago) to marriage (the last 20 years).
4. **Regions differ clearly:** Kanto grows while the north and Shikoku shrink fastest. Population change has
   fallen almost every period since 1975, and turned negative around 2000.
5. **Forecast:** about 120 million people in the 46 prefectures by 2030, with almost every prefecture shrinking.

Limits: these are associations between prefecture averages, not proof of cause. Fukushima after 2011 is left out.

---

## How to run

**Google Colab**
1. File → Upload notebook → `population_decline.ipynb`
2. Add your e-Stat key as a secret: key icon on the left → name `ESTAT_APP_ID` → turn on *Notebook access*
3. Runtime → Run all (a few minutes)

**Your own computer (Jupyter)**
1. Put your key in a file named `.env` in this folder: `ESTAT_APP_ID=your_key` (it is git-ignored)
2. First time only: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`
3. `source .venv/bin/activate`, then `jupyter lab`
4. Open `population_decline.ipynb` → Run → Run All Cells

Get a free e-Stat key at https://www.e-stat.go.jp/api/. Never put the key in the notebook itself.

## Files

| File | |
|---|---|
| `population_decline.ipynb` | the whole analysis |
| `figures/` | every chart as a `.jpg`, saved each time the notebook runs (named by section, e.g. `3_tukey.jpg`), for the slides |
| `requirements.txt` | Python libraries (Colab already has them) |
| `.gitignore` | keeps your key (`.env`), the virtual environment, CSV files and other images out of git (but not `figures/`) |
