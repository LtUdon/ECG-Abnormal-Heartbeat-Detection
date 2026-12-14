# ECG Abnormal Heartbeat Detection

## Research question
Can a Support Vector Machine (SVM) and a Multilayer Perceptron (MLP) identify irregular
heartbeats in ECG recordings from patients never seen during training? We classified
individual beats as normal or premature ventricular contraction (PVC) and compared both
models on the same patient-separated training, validation, and test partitions. Expert beat
annotations served as the ground-truth labels.

## Team responsibilities
| Team member | Responsibility |
| --- | --- |
| Justin | Data cleaning and preparation |
| Gian | MLP model developer and analyst |
| Anaya | SVM model developer and analyst |

## Data
- Splits are **patient-separated**: no patient appears in more than one of train, validation, or test.
- Test set: **15,334 beats**, of which **863 (5.6%)** are PVC. Because of this class imbalance,
  accuracy alone is misleading, so recall, precision, F1, and ROC-AUC are reported too.

## Results (unseen test patients)
| Model | Accuracy | ROC-AUC | PVC recall | PVC precision | PVC F1 |
|---|---|---|---|---|---|
| MLP (252 → 32 ReLU → 2) | 85.2% | 0.850 | 60.5% | 21.3% | 0.315 |
| SVM (RBF, 8 features) | 96.8% | 0.969 | 59.6% | 79.2% | 0.680 |

## Takeaways
- The **SVM generalized better** to unseen patients. Both models caught about 60% of PVCs, but
  the MLP raised 1,926 false alarms against the SVM's 135.
- The MLP's PVC F1 fell from **0.62 on validation to 0.32 on test**. Its decision behavior
  did not transfer well to new patients.
- One validation record (203) heavily affected scores. Excluding it raised the MLP's validation
  F1 to 0.97, so per-patient variation is a major factor in this task.

## Repo guide
| Path | Contents |
|---|---|
| `Data_Preparation.ipynb` | Data cleaning and patient-separated splits |
| `MLP_Gian/` | MLP development: manual run, hyperparameter search, test evaluation, report notebook |
| `SVM_Anaya/` | SVM development and feature extraction |
| `Showcase_Justin/final_results/` | Locked predictions and summary metrics for both models |
| [Final report (PDF)](Showcase_Justin/report/Can%20AI%20Detect%20Abnormal%20Heartbeats%20in%20Unseen%20Patients%20Final%20Report.pdf) | Full write-up |

MLP work starts at [`MLP_Gian/Final_Project_Report.ipynb`](MLP_Gian/Final_Project_Report.ipynb).
