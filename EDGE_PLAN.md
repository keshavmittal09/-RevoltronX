# On-Device / Mobile Deployment Plan
**ArvyaX - RevoltronX ML Internship**
**Keshav Mittal**

---

## Why On-Device?

ArvyaX is a wellness product. People write personal journal entries — they shouldn't have to send that to a server. Ideally everything runs locally, offline, and fast.

---

## Current System Size

| Component | Approx Size | Inference Time |
|---|---|---|
| TF-IDF vectorizer | ~1.5 MB pickled | < 1ms |
| RF + XGBoost ensemble | ~8-15 MB pickled | 5-20ms |
| Decision engine | rule-based, 0 MB | < 1ms |
| **Total** | **~17 MB** | **< 25ms** |

Already pretty small. No GPU needed.

---

## Option 1 — Export Current Pipeline (Quickest)

Convert sklearn models to ONNX format. Run on mobile via ONNX Runtime.

```
journal text -> TF-IDF (ONNX) -> RF/XGBoost (ONNX) -> decision rules (JSON) -> output
```

Android: ONNX Runtime Mobile (~4MB)
iOS: convert to CoreML using coremltools

This works today without retraining. The tricky part is handling the TF-IDF sparse matrix conversion to ONNX correctly.

---

## Option 2 — Replace TF-IDF with a Small Embedding Model

Use a quantized sentence transformer instead of TF-IDF:

| Model | Size | Notes |
|---|---|---|
| all-MiniLM-L6-v2 | 80 MB | best quality for the size |
| all-MiniLM-L6-v2 (INT8) | ~22 MB | 4x smaller, barely any accuracy hit |

Then attach a small MLP classification head (~50KB) on top.

Total: ~25 MB, ~35ms on a mid-range phone. Better than TF-IDF at handling short/vague text.

---

## Option 3 — Future: Small Language Model On-Device

Something like TinyLlama or Phi-1.5, quantized to 4-bit (GGUF). Could generate the supportive message directly on-device instead of using templates.

Size: 150-300 MB. Latency: 200-600ms. Only makes sense if we actually need on-device text generation.

---

## Practical Stuff

**Battery**: Only run inference when the user submits an entry. No background processing. INT8 quantization cuts compute ~3x.

**Memory**: Unload model between sessions. Use sparse representations where possible.

**Latency target**: Under 40ms total (text features + classification + decision lookup). Users won't notice.

**Offline**: All models bundled with the app. Rules stored as JSON. Predictions logged locally in SQLite.

**Updates**: Ship delta weight updates, not full models. Use feature flags for A/B testing new versions.

---

## Privacy

Journal text never leaves the device. Predictions stored locally. Cloud sync optional and opt-in. No analytics SDK touches raw text.

---

## What I'd Recommend for V1

Option 2 — MiniLM (INT8) + MLP. Good balance of accuracy, size, and privacy. Ships in the app bundle, feels instant.

## Rough Timeline

1. Week 1: Export pipeline to ONNX, check accuracy still matches
2. Week 2: Integrate ONNX Runtime in Android/iOS prototype
3. Week 3: Swap TF-IDF for quantized MiniLM, benchmark on devices
4. Week 4: End-to-end offline demo on test phones
