# GSSEA Game Evaluation Framework

A reusable scorecard for evaluating mobile games, built for licensing decisions and competitive benchmarking.

**Live:** https://tiennn3.github.io/game-eval-framework/

## What it does

Seven sections, 44 criteria, each split into FACT (objective data with a source) and JUDGEMENT (1 to 5 against written anchors), so two reviewers land on the same score.

| Section | Licensing | Competitive |
| --- | --- | --- |
| Product snapshot | 10% | 10% |
| Gameplay | 25% | 30% |
| Monetization | 20% | 25% |
| LiveOps readiness | 15% | 20% |
| Art, story and tech | 10% | 10% |
| SEA market fit | 10% | 5% |
| Business and licensing | 10% | not scored |

The licensing recommendations are **Proceed** for 70–100, **Reassess later** for 55–69, and **Not a fit right now** for 0–54. The lowest tier applies to the version reviewed and can be revisited after a substantial update. A red-flag score of 1 or 2 caps the recommendation at **Reassess later**.

## Screens

- **Overview** ranking, section heatmap, verdict mix across the whole pipeline
- **Evaluate** eight steps, grouped fact fields, live score, keyboard scoring
- **Result** scorecard with gauge, radar, SWOT, next actions by user group, evidence images
- **Compare** up to three games side by side
- **Guide** scale, thresholds and weights

Bilingual EN and VI. Evaluations save in the browser; export and import as JSON.

## Running it

Open `index.html`, or serve the folder. No build step and no dependencies beyond a web font.

## Note

Preloaded evaluations come from past GSSEA research documents. Scores are one reviewer's reading of those documents against this rubric, not an official position.

Images are cropped from the source review decks and remain the property of their respective studios.
