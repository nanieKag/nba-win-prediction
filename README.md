# NBA Win Prediction

## Question

What makes an NBA team win?

This project explores that question by predicting NBA match outcomes from historical match data.

## Project overview

- **Dataset size:** 26,000 matches
- **Reported accuracy:** 61.8%
- **Tools:** Python, pandas and scikit-learn

The 61.8% figure is the accuracy reported for the project so far. The data and code files are not in this repository yet, so the result cannot currently be reproduced from this repository alone. No dataset source is claimed here until those files and their provenance are added.

## Status

This repository is the starting point for publishing the project. The data and code files will be added by the author later.

## Planned methodology

The methodology to be documented and checked when the code is added includes:

1. Defining the prediction target clearly (for example, whether a specified team wins a match).
2. Preparing match features without using information that would only be known after the match.
3. Splitting the data into training and test sets, with attention to whether a time-based split is more appropriate than a random split.
4. Training a model with scikit-learn and evaluating it on held-out data.
5. Reporting metrics beyond headline accuracy where appropriate, so that the strengths and weaknesses of the predictions are visible.
6. Examining feature importance to see which variables the model relies on most, while remembering that importance does not prove causation.

## Limitations

- A single accuracy figure does not show how well the model performs across different teams, seasons or types of match.
- Match outcomes are affected by factors that may not be captured in the available data, such as late injuries, player availability, rest, travel and in-game events.
- Basketball changes over time, so patterns learned from earlier matches may not hold in later seasons.
- Feature importance can highlight associations used by the model; it does not by itself explain why a team won.
- Until the data, code and evaluation details are added, the reported 61.8% accuracy should be read as a project result awaiting full documentation and reproducibility checks.
