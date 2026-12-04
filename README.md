Computational Modeling of Probabilistic Reversal Learning

Project Overview

This project was completed as a final project for a computational modeling course at the Georgia Institute of Technology. The goal was to compare computational models of decision-making using behavioral data from a probabilistic reversal-learning task.

Dataset

The behavioral data were obtained from Eckstein et al. (2022), Reinforcement Learning and Bayesian Inference Provide Complementary Models for the Unique Advantage of Adolescents in Stochastic Reversal.

* Participants: 306
* Total trials: 40,229
* Average trials per participant: 131.47

Original data and study resources:

* https://nimh-dsst.github.io/OpenCogData/eckstein-et-al-2022a/
* https://osf.io/7wuh4/

Research Questions

1. Which computational models best explain participants’ choices during a probabilistic reversal-learning task?
2. How do behavioral patterns differ across participants best fit by different models?
3. How reliably can model parameters and underlying models be recovered from simulated data?

Computational Models

Five models were implemented and compared:

* Random choice model
* Reinforcement learning (RL)
* Win-stay lose-shift (WSLS)
* Choice kernel (CK)
* Reinforcement learning with choice kernel (RL+CK)

Models were fitted using maximum likelihood estimation and compared using the Bayesian Information Criterion (BIC).

Analyses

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

Main Findings
