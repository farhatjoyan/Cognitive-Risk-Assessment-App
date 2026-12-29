# Dementia Risk Assessment App

A Streamlit app that estimates the probability of dementia from 14 survey answers, using a logistic regression model trained on the National Health and Aging Trends Study (NHATS). Built for a research study in the School of Nursing at UNC Wilmington.

**[Open the live app](https://uncw-cognitive-risk-assessment-app.streamlit.app/)**

> For research and demonstration only. Not a diagnostic tool, and not for medical decisions.

![Risk result](assets/Screenshot_result.png)

## Results

Three models were compared on NHATS Round 13 data, using the same predictors, an 80/20 train/test split and a fixed random seed. Test set results:

| Model | AUROC (95% CI) | Accuracy | Macro precision | Macro recall | Macro F1 |
|---|---|---|---|---|---|
| **Logistic regression (L1)** | **0.797 (0.764-0.828)** | 0.816 | 0.717 | 0.620 | 0.641 |
| Random forest | 0.754 (0.721-0.785) | 0.794 | 0.657 | 0.594 | 0.607 |
| XGBoost | 0.732 (0.694-0.764) | 0.794 | 0.661 | 0.610 | 0.624 |

Logistic regression had the highest AUROC and the smallest gap between training and test accuracy (0.805 vs 0.816). Random forest overfit (0.992 vs 0.794). The models have not been formally compared, for example with DeLong's test.

- **Participants:** 6,222, split 80/20 into training and test sets
- **Outcome:** dementia status derived from NHATS Round 13, using reported diagnosis, the AD8 proxy questionnaire, and tests of memory, orientation and clock drawing

## My role

- **Model (team):** built with two other students under faculty supervision over two semesters. Our team handled the technical work, and nursing faculty guided the choice of variables.
- **App (individual):** the nursing department then commissioned me to design, build and deploy this app.

## How it works

1. The user answers 14 questions on demographics, physical ability, memory and wellbeing. Nursing faculty guided the choice of variables for clinical relevance.
2. A scikit-learn pipeline one-hot encodes the 10 categorical answers and passes the other 4 through as numbers.
3. A logistic regression (L2 penalty) returns a probability, shown as low (under 30%), moderate (30 to 59%) or elevated (60% and over).

Question wording and codes are in [docs/data-dictionary.md](docs/data_dictionary.md).

## Limitations and future work

**Limitations**

- **Sensitivity is low.** At the default 0.5 threshold it was 0.26 to 0.30 across the three models, so most true cases are missed.
- **Outcome labels need refinement.** The current coding overlaps some probable and possible dementia cases, and may miss diagnoses first reported in earlier NHATS rounds. The results above should be read as preliminary.
- **Age is approximate in training.** The model learned mostly from five-year age bands, while the app accepts exact ages from 65 to 97.
- **The sample leans toward people who could complete the cognitive tests.** Rows with missing values were removed, so people represented by a proxy are likely underrepresented.
- **Race and ethnicity is a model input.** Otherwise identical answers can give different estimates, and performance by group was not evaluated.
- **The risk bands are display cut-offs** and were not clinically validated by the technical team.

**Future work**

- Align the outcome labels with the official NHATS classification, then retrain and re-evaluate
- Handle age and missing-answer codes the same way in training and in the app
- Choose a decision threshold suited to the intended use
- Evaluate performance by demographic group
- Add repeated cross-validation and test on an independent sample

## Run locally

```bash
git clone https://github.com/farhatjoyan/Cognitive-Risk-Assessment-App
cd Cognitive-Risk-Assessment-App
pip install -r requirements.txt
streamlit run app.py
```

## Project structure

```text
├── .streamlit/config.toml
├── app.py
├── assets/
├── docs/data-dictionary.md
├── final_log_reg_model_pipeline.pkl
├── requirements.txt
└── README.md
```

NHATS data is not included. Researchers can request it from [nhats.org](https://www.nhats.org).

## Author

**Farhat Joyan**, MS in Data Science and AI, UNC Wilmington · [LinkedIn](https://www.linkedin.com/in/farhat-joyan-7aa7132a2/)
