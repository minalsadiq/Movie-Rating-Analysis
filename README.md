# 🎬 Movie Rating Analysis & Classification System

## 📌 Overview

This project presents an end-to-end **Movie Rating Analysis and Classification Pipeline** built using Python and Machine Learning techniques. The system performs **data preprocessing, exploratory data analysis (EDA), visualization, and predictive modeling** on movie rating data to extract insights and classify movies based on rating performance.

Using the **MovieLens dataset**, the project identifies rating trends, analyzes genre behavior, and predicts whether a movie belongs to a **High-Rated** or **Low-Rated** category.

---

## 🎯 Objectives

* Analyze movie ratings and user behavior
* Discover top-performing movies
* Perform genre-wise rating analysis
* Visualize rating distributions
* Build a machine learning classification model
* Evaluate prediction performance using standard metrics

---

# 📊 Dataset

Dataset Source: **MovieLens Dataset**

| File          | Description                        |
| ------------- | ---------------------------------- |
| `movies.csv`  | Contains movie metadata and genres |
| `ratings.csv` | Contains user ratings information  |

### Dataset Features

| Column    | Description             |
| --------- | ----------------------- |
| Movie ID  | Unique identifier       |
| Title     | Movie title             |
| Genres    | Associated movie genres |
| User ID   | User identifier         |
| Rating    | User rating score       |
| Timestamp | Rating submission time  |

---

# ⚙️ Technologies Used

| Category         | Tools               |
| ---------------- | ------------------- |
| Programming      | Python              |
| Data Processing  | Pandas, NumPy       |
| Visualization    | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn        |

---

# 🏗 Project Workflow

## 1️⃣ Data Preprocessing

Data preparation was performed before analysis and modeling.

### Steps:

* Loaded datasets from CSV files
* Inspected structure and data types
* Checked missing values
* Cleaned unnecessary records
* Merged `movies.csv` and `ratings.csv`
* Prepared final dataset for analysis

---

## 2️⃣ Exploratory Data Analysis (EDA)

Exploratory analysis was performed to understand trends and patterns.

### Analysis Conducted

| Analysis            | Purpose                            |
| ------------------- | ---------------------------------- |
| Top Rated Movies    | Identify highest-performing movies |
| Genre Analysis      | Compare ratings across genres      |
| Rating Distribution | Understand rating patterns         |

### Key Insights

✔ Top 10 highest-rated movies identified
✔ Average rating calculated per genre
✔ Distribution trends explored

---

# 📈 Data Visualization

Multiple visualizations were generated to improve interpretability.

| Visualization         | Purpose                    |
| --------------------- | -------------------------- |
| Bar Chart             | Top rated movies           |
| Genre Rating Analysis | Compare genre performance  |
| Distribution Plot     | Understand rating behavior |

--
## Top 10 Ratted Movies
<img width="1332" height="885" alt="Top 10 ratted Movies" src="https://github.com/user-attachments/assets/5e41911e-6608-4bfe-84e4-dcc70daba810" />

--
## Average Ratting Per Gern
<img width="1264" height="823" alt="Average Ratting Per Gern" src="https://github.com/user-attachments/assets/d2ace458-654d-45c9-a635-24c59b2c6207" />

--
## Distribution Graph
<img width="876" height="674" alt="Ratting Distribution" src="https://github.com/user-attachments/assets/fd2f9a86-d1d2-49e4-9b0b-0e000383a48f" />

---

# 🤖 Machine Learning Model

A supervised classification model was developed to predict movie quality.

## Classification Categories

| Class         | Condition  |
| ------------- | ---------- |
| 👍 High Rated | Rating ≥ 4 |
| 👎 Low Rated  | Rating < 4 |

### Model Used

| Algorithm           |
| ------------------- |
| Logistic Regression |

---

# ⚡ Model Training Pipeline

```text
Data Loading
      ↓
Data Cleaning
      ↓
Feature Preparation
      ↓
Train-Test Split
      ↓
Logistic Regression
      ↓
Prediction
      ↓
Evaluation
```

---

# 📊 Model Evaluation

The trained model was evaluated using standard performance metrics.

| Metric                | Purpose                        |
| --------------------- | ------------------------------ |
| Accuracy Score        | Overall prediction performance |
| Confusion Matrix      | Classification breakdown       |
| Classification Report | Precision, Recall, F1-score    |
| MAE                   | Error measurement              |

---

# 📉 Confusion Matrix

Confusion matrix visualization demonstrates prediction performance.

<img width="824" height="679" alt="Confusion Matrix" src="https://github.com/user-attachments/assets/5ae1b9e1-a2a4-4582-94b5-bf3dda64cb8f" />


---

# 📌 Results

The model successfully classified movies into **High-Rated** and **Low-Rated** categories with reasonable predictive performance.

### Achievements

✅ Completed full EDA workflow
✅ Built classification pipeline
✅ Generated visual insights
✅ Evaluated model performance

---
## Project Workflow Dashboard
<img width="1536" height="1024" alt="Project WorkFlow" src="https://github.com/user-attachments/assets/3268f435-9b73-46b7-8b15-e8a74aa4eac2" />

# 🚀 Future Improvements

| Enhancement             | Benefit                     |
| ----------------------- | --------------------------- |
| Recommendation System   | Personalized suggestions    |
| Collaborative Filtering | Better prediction quality   |
| Feature Engineering     | Improved accuracy           |
| Genre Embeddings        | Richer representations      |
| User Behavior Modeling  | More contextual predictions |

---

# 📂 Project Structure

```bash
Movie-Rating-Analysis/
│
├── dataset/
│   ├── movies.csv
│   └── ratings.csv
│
├── images/
│
├── notebook/
│
├── model/
│
├── README.md
│
└── requirements.txt
```

---

# 👩‍💻 Author

**Minal Sadiq**
Data Science 

---

⭐ If you found this project useful, consider giving it a star.
