Detection of Deceptive Product Reviews Using Deep Learning

---

Overview
This project builds a Fake Review Detection System using Natural Language Processing (NLP) and a Bidirectional LSTM (Bi-LSTM) model.

It classifies product reviews into:

* Fake (Computer Generated)
* Genuine (Human Written)

The system also explains its predictions using LIME.

---

Features

* Deep Learning-based classification (Bi-LSTM)
* Context-aware text understanding
* Evaluation using confusion matrix and metrics
* Explainable AI using LIME
* Real-time prediction using Gradio interface

---

System Pipeline
User Review → Text Cleaning → Tokenization → Padding → Bi-LSTM Model → Prediction

If prediction < 0.6 → Fake
If prediction ≥ 0.6 → Genuine

---

Model Architecture
Input Text
→ Embedding Layer
→ Bidirectional LSTM
→ Dropout (0.5)
→ Dense Layer (ReLU)
→ Dropout (0.3)
→ Sigmoid Output

---

Explainability (LIME)

The system uses LIME to understand model decisions.

Key Insights:

* Repetitive short sentences → Fake
* Human reviews include hesitation words like "probably", "maybe"
* Model learns writing patterns
* Dataset bias affects prediction

---

Results

* Accuracy: ~90%+
* Balanced predictions across classes
* Good performance on unseen data

---

Challenges

* Dataset bias (simple fake patterns)
* Limited vocabulary (10,000 words)
* Difficulty detecting advanced fake reviews

---

Tech Stack

* Python
* TensorFlow / Keras
* Scikit-learn
* LIME
* Gradio
* Pandas, NumPy

---

Project Structure

dataset/
model/
notebook.ipynb
app.py
README.md
requirements.txt

---

How to Run

1. Install dependencies:
   pip install tensorflow pandas numpy scikit-learn matplotlib seaborn gradio lime

2. Run the project:
   python app.py

3. Launch interface:
   demo.launch()

---

Why Bi-LSTM?

* Captures both past and future context
* Better understanding of sentence structure
* More accurate than standard LSTM

---

Future Improvements

* Use advanced models like BERT
* Improve dataset quality
* Add multilingual support
* Deploy as web/mobile app

---

Final Note
This project not only detects fake reviews but also explains why a review is classified as fake, making it both accurate and interpretable.

---
