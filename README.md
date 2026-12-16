Explainable Machine Fault Detection Using Vibration Signals:
This project detects bearing faults in an electric motor from vibration signals and explains each decision.
Dataset used : CWRU Bearing Dataset (12 kHz drive-end, 10 classes: normal + ball, inner-race and outer-race faults of three sizes).
Models: ELCNN (lightweight 1D-CNN from the base paper) and a proposed ELCNN + BiLSTM + Attention model; decisions explained with attention weights and Gradient SHAP.
Results on an unseen motor load (trained on 0–2 hp, tested on 3 hp): ELCNN 82.73%, proposed model 99.80%.
