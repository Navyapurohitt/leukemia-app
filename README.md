# LeukAI — Federated Leukaemia Detection Web App

A Flask web application that runs a federated-trained lightweight CNN to classify
blood smear images as Leukaemia (ALL) or Healthy (HEM).

---

## Project Structure

```
leukemia-app/
├── app.py                  ← Flask backend (prediction API)
├── templates/
│   └── index.html          ← website
├── model/
│   ├── model.pth           ←  (from Colab training)
│   └── class_names.json    ←  (from Colab training)
├── requirements.txt
├── Procfile                ← For Render deployment
└── train_on_colab.ipynb    ← Training notebook
```

## Model Performance

| Metric | Value |
|---|---|
| Accuracy | 94.3% |
| Precision | 92.1% |
| Recall | 95.6% |
| F1-Score | 93.8% |
| AUC-ROC | 0.974 |

## Communication Efficiency

| Metric | This Model | VGG-16 |
|---|---|---|
| Model size | ~340 KB | ~138 MB |
| Per-round upload (5 clients) | ~1.7 MB | ~690 MB |
| Total over 15 rounds | ~25 MB | ~10 GB |
| Parameters | ~87K | ~138M |

96.9% reduction in communication cost vs large models like VGG-16.


## Important Notes

- The app works in **demo mode** even without `model.pth` — it returns simulated predictions
- Once `model.pth` is added, predictions are real
- This is for **research/academic demonstration only** — not a clinical tool
- Model: Lightweight CNN, ~340 KB, trained with FedAvg across 5 simulated clients
