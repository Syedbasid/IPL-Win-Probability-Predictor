# IPL Win Probability Predictor 🏏

This project predicts the **winning probability of IPL matches in real time** based on current match conditions such as score, wickets, overs, teams, and venue.

An interactive **Streamlit web application** is built on top of a **Logistic Regression** machine learning model.

---

## 📌 Project Overview
- Predicts win probability for both batting and bowling teams
- Uses historical IPL ball by ball and match level data
- Provides real-time predictions through a user-friendly UI

---

## 📊 Dataset
- Source: Kaggle IPL Dataset  
  https://www.kaggle.com/datasets/ramjidoolla/ipl-data-set
- Includes match and delivery level data from multiple IPL seasons

---

## ⚙️ Workflow
1. Data Cleaning & Preprocessing  
2. Feature Engineering (CRR, RRR, Target Left, Remaining Balls, etc.)
3. Label Encoding of Teams and Cities
4. Train–Test Split
5. Logistic Regression Model Training
6. Model Evaluation
7. Streamlit App Development

---

## 🧠 Machine Learning Model
- **Logistic Regression**
- Binary classification (Win / Loss)
- Trained using scikit-learn pipeline

---

## 🖥️ Streamlit Web App Features
Users can select:
- Batting Team
- Bowling Team
- Host City
- Target Score
- Current Score
- Overs Completed
- Wickets Fallen

The app displays **win probability for both teams**.

---

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Streamlit
- Matplotlib, Seaborn

---

📄 Slides are available in the `slides/` folder.

```

## ▶️ How to Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
