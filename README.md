# ArvyaX Emotion Intelligence System
### RevoltronX ML Internship - Team ArvyaX
**Keshav Mittal**

---

## How to Run

```bash
pip install -r requirements.txt

# put train.csv and test.csv in same folder, then run:
jupyter notebook arvyax_pipeline.ipynb

# predictions get saved to predictions.csv
```

---

## Files

```
arvyax_pipeline.ipynb   - main notebook (run this)
predictions.csv         - 120 test predictions
README.md               - this file
ERROR_ANALYSIS.md       - failure cases with analysis
EDGE_PLAN.md            - mobile deployment thinking
requirements.txt
```

---

## What I Did

The assignment asked for emotion classification, but I treated it more like a reasoning pipeline — predict state, estimate intensity, decide what the user should do, and flag when the model isn't confident.

Rough flow:
1. Take messy journal text + metadata
2. Predict emotional state and intensity
3. Run it through a decision engine (what action, when)
4. Output a confidence score and uncertainty flag

---

## Features

I used three groups of features:

**TF-IDF** — unigrams + bigrams, capped at 1000 features. Bigrams like "racing thoughts" are way more useful than single words for this kind of text.

**Keyword lexicons** — I manually made word lists per emotion class by going through training samples. TF-IDF doesn't know that "calm" matters more than "the", so the lexicons fill that gap. Used hit counts instead of binary.

**Metadata** — duration, sleep, energy, stress (median-imputed), plus categorical stuff like ambience, time of day, face hint, previous mood, reflection quality. I encoded `previous_day_mood` ordinally by arousal (calm=0 to overwhelmed=5) since the categories have a natural ordering. `face_emotion_hint` had ~10% missing so I just kept that as its own category.

---

## Model

Soft-voting ensemble: RandomForest (300 trees) + XGBoost (250 rounds).

RF is good with feature interactions and noisy text. XGBoost picks up numeric patterns better (like stress x sleep). Soft voting averages probabilities which is useful since I need calibrated confidence scores anyway.

Evaluated with 5-fold stratified CV because a single train/val split on 1200 samples has too much variance.

| Task | CV Accuracy | Notes |
|---|---|---|
| Emotional state (6 classes) | 66.2% +/- 1.4% | Random baseline = 16.7% |
| Intensity (5 levels) | 22.0% +/- 1.5% | MAE = 1.51 |

Intensity accuracy looks bad but it's 5 classes where adjacent levels (3 vs 4) are genuinely hard to tell apart from text. MAE of 1.51 means we're off by ~1-2 levels on average.

---

## Decision Engine

Not pure ML, not pure rules — a lookup table with context overrides.

Why? Because on 1200 samples, a learned decision policy isn't reliable enough for something that's supposed to help people with their wellbeing. So I anchored it to evidence-based rules.

Base recommendations come from a (state, intensity bucket) table. Then overrides kick in:
- stress >= 8 means box breathing immediately, no matter what
- low energy + late in the day = rest
- nighttime = defer deep work to tomorrow
- uncertain predictions = soften timing from "now" to "within 15 min"

---

## Uncertainty

I combined three signals:
1. Top-1 predicted probability
2. Entropy across all classes
3. Margin between top 2 predictions

```
confidence = top_prob * (1 - 0.3 * normalized_entropy)
uncertain_flag = 1  if confidence < 0.45 or margin < 0.15
```

48 out of 120 test predictions got flagged as uncertain. That's actually expected — wellness self-reports are inherently ambiguous.

---

## Ablation

| Features | CV Accuracy |
|---|---|
| Text only | ~62-64% |
| Metadata only | ~45-50% |
| Both | 66.2% |

Text does the heavy lifting. Metadata helps most when text is short or vague.

---

## Robustness

Tested a few edge cases:
- Very short inputs ("ok", "fine") — confidence drops, uncertainty flag fires, recommendation gets softened
- Missing sleep/stress — median imputation handles it
- stress >= 8 but positive text — stress override rule wins
- Nighttime sessions — deep work gets deferred to next morning

---

## Requirements

```
pandas>=1.5
numpy>=1.23
scikit-learn>=1.2
xgboost>=1.7
matplotlib>=3.5
seaborn>=0.12
jupyter
```
