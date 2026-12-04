## Computational Modeling of Probabilistic Reversal Learning
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/madisonmathews/reinforcement-learning-reversal-task/blob/main/reinforcement_learning_final_project.ipynb)

## Project Overview

This project was completed as a final project for a computational modeling course at the Georgia Institute of Technology. The goal was to compare computational models of decision-making using behavioral data from a probabilistic reversal-learning task.

## Dataset

The behavioral data were obtained from Eckstein et al. (2022), Reinforcement Learning and Bayesian Inference Provide Complementary Models for the Unique Advantage of Adolescents in Stochastic Reversal.

* Participants: 306
* Total trials: 40,229
* Average trials per participant: 131.47

Original data and study resources:

* https://nimh-dsst.github.io/OpenCogData/eckstein-et-al-2022a/
* https://osf.io/7wuh4/

## Research Questions

1. Which computational models best explain participants’ choices during a probabilistic reversal-learning task?
2. How do behavioral patterns differ across participants best fit by different models?
3. How reliably can model parameters and underlying models be recovered from simulated data?

## Computational Models

Five models were implemented and compared:

* Random choice model
* Reinforcement learning (RL)
* Win-stay lose-shift (WSLS)
* Choice kernel (CK)
* Reinforcement learning with choice kernel (RLCK)

Models were fitted using maximum likelihood estimation and compared using the Bayesian Information Criterion (BIC).

## Analyses

* Model-free behavioral analyses
* Model simulations
* Individual participant model fitting
* Full-sample model comparison
* Behavioral differences by best-fitting model
* Parameter distributions
* Parameter recovery
* Model recovery
* Parameter boundary sensitivity analysis
* Multistart optimization

## Main Findings
Reinforcement learning was the most common best-fitting model, followed by win-stay lose-shift. Participants best fit by RL demonstrated the highest average accuracy, while participants best fit by WSLS were more likely to switch choices following unrewarded trials.

Parameter and model recovery were generally stronger for simpler models. Overall model recovery accuracy was 59.33%, with the RLCK model demonstrating the greatest recovery difficulties.

## Reproducing the Analyses

1. Open reinforcement_learning_final_project.ipynb in Google Colab.
2. Obtain the original behavioral dataset from the study resources linked above.
3. Upload the required dataset to the Colab environment and follow the data-loading instructions in the notebook.
4. Run the notebook cells sequentially from top to bottom.
5. The analyses, figures, and results tables will be generated within the notebook.

The notebook uses fixed random seeds for the main stochastic analyses to improve reproducibility.

## Python Libraries

* NumPy
* pandas
* SciPy
* Matplotlib

## Limitations

Some fitted parameters reached their allowed boundaries. More complex models demonstrated poor parameter and model recovery, limiting the interpretation of their fitted parameters. The simulations used a simplified representation of the original task, and the original study’s participant exclusion criteria were not fully replicated.

## Future Directions

Future analyses could examine developmental differences in model preferences and parameter estimates, as well as models that distinguish learning from positive and negative outcomes.
