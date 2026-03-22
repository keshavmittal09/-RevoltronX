# Error Analysis
**ArvyaX - Keshav Mittal**

All errors below are from out-of-fold CV predictions (the model never trained on these during that fold).

---

## Overall Numbers

- Total errors: 395 / 1200 (32.9%)
- Uncertainty flag caught 377 of those (95%)
- 295 errors came from entries under 8 words
- 0 errors where model was confident (>0.60) and wrong

The uncertainty system is doing its job — it flags almost every wrong prediction.

---

## Most Common Confusion Pairs

- focused -> restless: 21
- calm -> overwhelmed: 20
- calm -> neutral: 19
- restless -> focused: 18
- mixed -> overwhelmed: 17
- restless -> calm: 17

---

## Why These Errors Happen

**Calm/neutral/focused overlap** — These three states use very similar words. They differ more in intent than vocabulary. A hierarchical model (high vs low arousal first, then subclassify) would probably help.

**Mixed is hard** — By definition, "mixed" entries contain signals from multiple states. The model usually picks whichever component is strongest. Stronger weighting on contradiction words (but, however, yet) would help here.

**Short text** — 75% of errors involved entries under 8 words. With barely any text, the model leans heavily on metadata which isn't always enough. The uncertainty flag already catches most of these.

**Noisy labels** — Some of the "errors" are probably correct predictions with wrong training labels. Self-reported wellness labels are inherently noisy.

---

## 10 Failure Cases

### Case 1 — ID 519

Text: "for some reason okay session."

- True: restless, Predicted: calm
- Confidence: 0.5449 (didn't fire uncertain flag)
- Context: stress=3, sleep=6, energy=2, night, reflection=conflicted

"okay session" reads calm, but the actual label is restless. Low energy + conflicted reflection should've been a hint. The text is just too short and ambiguous for the model to catch this.

---

### Case 2 — ID 492

Text: "For some reason okay session."

- True: neutral, Predicted: calm
- Confidence: 0.5405
- Context: stress=5, sleep=5, energy=2, night, reflection=clear

Nearly identical text to Case 1 but with a different true label. This shows how ambiguous these short entries are — even a human would struggle here.

---

### Case 3 — ID 772

Text: "Honestly felt heavy. After some time could focus for a while."

- True: mixed, Predicted: overwhelmed
- Confidence: 0.5322
- Context: stress=4, sleep=6, energy=5, morning, reflection=clear

The "felt heavy" part pulled the model toward overwhelmed, but "could focus for a while" makes it mixed. The model doesn't handle within-sentence contradictions well.

---

### Case 4 — ID 28

Text: "The cafe ambience helped me breathe slower and let go of some pressure."

- True: calm, Predicted: overwhelmed
- Confidence: 0.5141
- Context: stress=1, sleep=6.5, energy=4, early morning, reflection=clear

Words like "pressure" probably triggered the overwhelmed prediction even though the sentence is actually about relaxation. The model focused on individual keywords instead of the overall meaning.

---

### Case 5 — ID 728

Text: "For some reason could focus for a while."

- True: neutral, Predicted: overwhelmed
- Confidence: 0.5097
- Context: stress=2, sleep=4, energy=2, night, reflection=clear

Low energy + poor sleep + nighttime pushed this toward overwhelmed even though the text says "could focus." Metadata overrode the text signal here.

---

### Case 6 — ID 654

Text: "Honestly honestly not much change."

- True: focused, Predicted: restless
- Confidence: 0.5018
- Context: stress=1, sleep=4, energy=4, evening, reflection=clear

Hard to see how this is "focused" from the text alone. "not much change" sounds more neutral. This might be a labeling issue.

---

### Case 7 — ID 969

Text: "bit restless"

- True: calm, Predicted: restless
- Confidence: 0.4937
- Context: stress=1, sleep=5, energy=5, morning, reflection=conflicted

The text literally says "restless" but the true label is calm. The model did the reasonable thing here. This looks like a noisy label.

---

### Case 8 — ID 680

Text: "for some reason breathing slowed down."

- True: neutral, Predicted: calm
- Confidence: 0.4866
- Context: stress=5, sleep=5, energy=2, afternoon, reflection=clear

"breathing slowed down" sounds calming, so predicting calm makes sense. The boundary between calm and neutral is genuinely fuzzy.

---

### Case 9 — ID 515

Text: "At first felt heavy."

- True: mixed, Predicted: overwhelmed
- Confidence: 0.4829
- Context: stress=3, sleep=4, energy=3, evening, reflection=vague

"felt heavy" on its own sounds overwhelmed. The "at first" implies there's more to the story (hence "mixed"), but with only 4 words, the model can't pick up on that temporal shift.

---

### Case 10 — ID 828

Text: "For some reason okay session."

- True: overwhelmed, Predicted: calm
- Confidence: 0.48
- Context: stress=2, sleep=6, energy=3, afternoon, reflection=conflicted

Same text as Cases 1 and 2 but yet another different true label. This really shows the noise in the labels — three identical texts, three different ground truth states.

---

## What Would Help

1. **Hierarchical classification** — split into high/low arousal first, then classify within each group
2. **Better contradiction features** — detect opposing sentiments within the same entry
3. **Dense embeddings** — replace TF-IDF with something like MiniLM that actually understands meaning, especially for short text
4. **Label smoothing** — reduce overconfidence on noisy labels
5. **Interaction features** — things like stress x sleep, energy x time_of_day
6. **Ordinal regression** for intensity instead of treating it as flat classification