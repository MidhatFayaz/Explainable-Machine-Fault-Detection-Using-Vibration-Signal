# Explainable Machine Fault Detection Using Vibration Signals

This project detects bearing faults in an electric motor from vibration signals and explains each decision.

**Dataset:** CWRU Bearing Dataset (12 kHz drive-end, 10 classes: normal + ball, inner-race and outer-race faults of three sizes)

**Models:** ELCNN (lightweight 1D-CNN from the base paper) and a proposed ELCNN + BiLSTM + Attention model. Decisions are explained with attention weights and Gradient SHAP.

## Results

Trained on 0–2 hp, tested on an unseen 3 hp motor load:

| Model | Accuracy |
|---|---|
| ELCNN (base paper) | 82.73% |
| ELCNN + BiLSTM + Attention (proposed) | 99.80% |

## Base paper

P. Pang et al., "An Explainable and Lightweight Improved 1-D CNN Model for Vibration Signals of Rotating Machinery," IEEE Sensors Journal, vol. 24, no. 5, 2024.

The paper reports 100% accuracy for ELCNN on a single load (0 hp) with a random split. This project tests it on an unseen load with a leak-free split instead.
