# Age and Generation Prediction from Dating Profiles

This project predicts a person's age and generation from anonymized OKCupid dating profiles. Structured attributes are combined with sentence embeddings of the profile texts.

## Dataset

OKCupid profiles (`profiles.csv`, about 60,000 rows).

## Results

| Task | Model | Score |
|---|---|---|
| Age regression | Ridge | R² 0.47, MAE 5.68 |
| Generation classification | Logistic Regression | Accuracy 0.68 |

Note: the models use about 3,400 self-reported profiles, which may limit how precisely age and generation can be predicted.

## Run

```
pip install -r requirements.txt
jupyter notebook generation_prediction.ipynb
```
