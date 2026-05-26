\# 🌟 Star Type Classifier



A machine learning model that classifies stars into 6 types using 

real stellar data — the same classification system astronomers use.



\## Star Types

\- 0 → Brown Dwarf

\- 1 → Red Dwarf  

\- 2 → White Dwarf

\- 3 → Main Sequence (our Sun!)

\- 4 → Supergiant

\- 5 → Hypergiant



\## Results

| Model | Accuracy |

|-------|----------|

| Random Forest | 100% |

| Gradient Boosting | 97.92% |

| SVM | 93.75% |

| Logistic Regression | 91.67% |

| KNN | 91.67% |



\## HR Diagram

!\[HR Diagram](images/hr\_diagram.png)



\## Confusion Matrix

!\[Confusion Matrix](images/confusion\_matrix.png)



\## Dataset

\- 240 stars, 6 classes, perfectly balanced

\- Source: Kaggle — Star Dataset by Deepraj Baidya



\## Tech Stack

Python, scikit-learn, pandas, matplotlib, seaborn



\## How to Run

pip install -r requirements.txt

jupyter notebook notebooks/star\_classifier.ipynb

Hugging face link: https://huggingface.co/spaces/Kavya987/star_classifier
