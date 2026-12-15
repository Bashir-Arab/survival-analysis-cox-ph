
# Survival Analysis: The Cox Proportional Hazards Model

Presentation slides and Jupyter notebooks for a seminar on **Survival Analysis**, centered on the **Cox Proportional Hazards (Cox PH) model**. This repository serves as a hands-on reference for seminar attendees who want to explore the theoretical foundations, evaluation metrics, model limitations, and Python implementations in greater depth.

---

## Topics Covered

* **Foundations of Survival Analysis:** Right-censoring, survival function $S(t)$, cumulative hazard $H(t)$, and hazard rate $h(t)$.
* **Core Idea of the Cox PH Model:** Semi-parametric formulation, baseline hazard $h_0(t)$, hazard ratios, and partial likelihood estimation.
* **Model Evaluation:** Concordance index (C-index), time-dependent concordance ($C^{\text{td}}$), Integrated Brier Score (IBS), and testing the proportional hazards assumption via Schoenfeld residuals.
* **Limitations & Modern Extensions:** Relaxing the proportional hazards assumption using stratification, time-varying covariates, and neural survival models (**Cox-Time**).
* **Python Implementation:** Practical workflows and comparisons using Python survival analysis packages such as `lifelines`, `scikit-survival`, and `pycox`.

---

## Repository Contents

* `slides/` — Seminar presentation slides covering theory, equations, and visual intuition.
* `survival_analysis_visualizations.ipynb` — Visualizations/Figure that demonstrate the core concepts of survival function, hazard ratio interpretation, and proportional hazards diagnostics.
* `cox_model_fitting_evaluation.ipynb` — Adapted tutorial notebook demonstrating **Cox-Time**, a continuous-time neural network extension of the Cox PH model that relaxes the proportional hazards assumption.

---

## About `cox_model_fitting_evaluation.ipynb` (Adapted Notebook) "Not Completed Yet"

### Why It Is Included
A core limitation of the standard Cox Proportional Hazards model is the **proportional hazards assumption**: the relative risk between two individuals is assumed to remain constant over time. When covariate effects vary over time, standard Cox PH can become misspecified.

`cox_model_fitting_evaluation.ipynb` bridges the classical Cox PH model presented in the seminar to modern deep survival analysis. Proposed by Kvamme et al. (2019), **Cox-Time** parameterizes the log-risk function as a neural network $g(\mathbf{x}, t)$ that takes both covariates $\mathbf{x}$ and time $t$ as inputs—preserving Cox's continuous-time partial-likelihood framework while removing the proportional hazards constraint.

### Minor Adjustments Made to the Original Notebook
This notebook is reused and lightly adapted from George H. Chen's [`survival-intro/S3.4_Cox-Time`](https://github.com/georgehc/survival-intro/blob/main/S3.4_Cox-Time.ipynb) repository with the following modifications:
1. **Seminar Framing & Attribution Header:** Added an opening Markdown overview connecting Cox-Time to the proportional hazards limitation discussed in the seminar slides, along with full source attribution.
2. **Environment & Reproducibility Setup:** Added inline package installation instructions (`pycox`, `torchtuples`) and fixed random seeds (`numpy` and `torch`) for consistent results across runs.
3. **Expanded Annotations:** Added clarifying comments around data preprocessing, training loss, and time-dependent evaluation metrics ($C^{\text{td}}$ and Integrated Brier Score) for attendees new to `pycox`.

---

## References & Attribution
### Talk and Presentation:
* Kleinbaum, D. G., & Klein, M. (2012). Survival Analysis: A Self-Learning Text (3rd ed.). Springer.(Chapters 1 & 3, pp. 1–53, 97–159).
https://doi.org/10.1007/978-1-4419-6646-9
* Royston, P., & Altman, D. G. (2013). External validation of a Cox prognostic model: principles and methods. BMC Medical Research Methodology, 13(1), 33
* Chen, G. H. (2021). A Tour of Survival Analysis, from Classical to Modern [Tutorial slides]. Carnegie Mellon University.
https://sites.google.com/view/survival-analysis-tutorial
*  Sontag, D., & Szolovits, P. (2019). 6.S897 / HST.956: Machine Learning for Healthcare (Lectures 4 & 5: Risk Stratification and Survival Modeling) [Lecture Notes]. MIT OpenCourseWare.
https://ocw.mit.edu/courses/6-s897-machine-learning-for-healthcare-spring-2019/
* Chen, G. H. (2024). An Introduction to Deep Survival Analysis Models for Predicting Time-to Event Outcomes. Foundations and Trends® in Machine Learning, 17(6), 921–1100. 
https://doi.org/10.1561/2200000114
### Adapted Notebook & Source Repository
* **Specific Notebook:** Chen, G. H. *S3.4_Cox-Time.ipynb* [Jupyter Notebook]. GitHub. https://github.com/georgehc/survival-intro/blob/main/S3.4_Cox-Time.ipynb
* **Full Repository:** Chen, G. H. *survival-intro: Introduction to Survival Analysis* [Computer software]. GitHub. https://github.com/georgehc/survival-intro

```bibtex
@misc{chen_survival_intro,
  author       = {Chen, George H.},
  title        = {survival-intro: Introduction to Survival Analysis},
  year         = {2024},
  publisher    = {GitHub},
  journal      = {GitHub repository},
  howpublished = {\url{[https://github.com/georgehc/survival-intro](https://github.com/georgehc/survival-intro)}}
}
