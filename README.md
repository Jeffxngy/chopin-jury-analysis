# Chopin Jury Analysis

This project started with the 19th Chopin Competition in Warsaw (2025), where many listeners felt for example that David Khrikuli deserved more than he got. I play a lot of Chopin myself, and it made me ask: how much does a result depend on which jurors happen to be on the jury?

Using the official score sheets, I analysed how the 17 jurors score, and simulated the competition 10,000 times with different juries under the official rules. The answer for Khrikuli: his chance of a prize was 51%, a coin flip rather than a robbery.

The long-term goal is to answer the question "how well would I do in the Chopin Competition?" by comparing a recording of my own playing with past participants. That part is the next step.

![Chance of a prize in the final](figures/final_prize_probability.png)

## Key findings
- **The simulation reproduces reality:** the 8 finalists with the highest prize probability are exactly the 8 real laureates.
- **The last prize was a coin flip:** William Yang (0.65) vs. David Khrikuli (0.51).
- **Eric Lu's win was robust:** he wins with about 89% of simulated juries.
- **Stage 1:** for roughly 10–15 contestants, advancing was close to 50/50. The official correction rule decided one place: Tiankun Ma (38th by raw scores) dropped to 41st, Miki Yamagata rose from 41st to 38th.
- **Jurors agree only weakly:** most correlations between jurors are 0.1–0.4. Yulianna Avdeeva is the least in line with the rest (0.14), Wojciech Świtała the most (0.38).
- **The biggest taste split (PCA):** Khrikuli and Pawlak on one side, Xiaoyu Hu and Vincent Ong on the other. A permutation test shows the pattern is real (16.5% explained vs. ~10% on shuffled data), but modest.

## Method
1. **Parsing (Python):** the official PDF score sheets → `data/processed/scores.csv`, one row per contestant × juror × stage. Validated by recomputing every official average (0 mismatches, 155 performances).
2. **Juror analysis (Python):** leniency, correlations, PCA and k-means.
3. **Simulation (MATLAB):** bootstrap the jury (draw 17 jurors with replacement), apply the official rules, repeat 10,000 times:
   - correction of outlier scores (±3 points in stage 1, ±2 later)
   - carry-over weights: stage 2 = 30/70, stage 3 = 10/20/70, final = 10/20/35/35

## Assumptions and limitations
- Earlier stages are held fixed at their official results; only the current stage's jury is resampled.
- Contestants advance by points. In reality the jury decides after discussion, and prizes need a two-thirds vote.
- The simulation measures how much a result depends on *which jurors* were present, not whether the jury's taste was "right".

## How to run
pip install -r requirements.txt
python scripts/parse_scores.py

Then in MATLAB, with the `matlab` folder as current folder: `run_all_stages`

## Data
Official scores from the [Chopin Institute](https://www.chopincompetition.pl/en/newsroom/19th-chopin-competition-judges-scores?id=144). Rules: [Jury Regulations](https://storage.nifc.pl/web_files/_plik/file_manager/files/813353_Rules_Jury_last_02.10.ENG.pdf) (§ XIII–XIV). The raw PDF is not included in this repo.

## What I learned
TODO: 3–5 bullet points from your Obsidian notes, in your words.