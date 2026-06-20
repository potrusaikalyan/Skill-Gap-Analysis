# 🎓 Skill Graph Clustering & Learner Segmentation using Unsupervised Learning

<p align="center">
  <img src="visualizations/cluster_visualization.png" alt="Cluster Visualization" width="750"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-1.3+-orange?logo=scikit-learn" />
  <img src="https://img.shields.io/badge/Silhouette-0.5245-brightgreen" />
  <img src="https://img.shields.io/badge/R²_Score-0.9623-brightgreen" />
  <img src="https://img.shields.io/badge/Status-Complete-success" />
</p>

---

## 📌 Project Overview

An end-to-end **AI-driven learning analytics platform** that analyzes student skill profiles, identifies learning gaps, segments learners into cohorts, discovers skill co-learning patterns, and predicts future skill proficiency — all to power **personalized learning path recommendations**.

| Metric | Value |
|--------|-------|
| Records | **3,936** |
| Students | **160** |
| Skills | **36** |
| Silhouette Score | **0.5245** |
| RF R² Score | **0.9623** |
| Association Rules | **143,918** |

---

## 🎯 Problem Statement

Modern learning platforms struggle to:
- Understand each student's true skill level across diverse competency areas
- Identify which skill gaps most impact learning outcomes
- Deliver personalized, actionable learning recommendations at scale

This project solves all three using unsupervised and supervised machine learning.

---

## 📊 Dataset

Synthetically generated realistic educational data with correlated skill scores that mirror real-world learning patterns.

| Column | Description |
|--------|-------------|
| `student_id` | Unique student identifier (STU001–STU160) |
| `skill_name` | One of 36 technical/soft skills |
| `skill_score` | Current skill proficiency (0–100) |
| `assessment_score` | Formal assessment result |
| `course_completion_percentage` | % of course completed |
| `learning_hours` | Weekly learning hours |
| `assignment_completion_rate` | Rate of completed assignments |
| `login_frequency` | Monthly platform logins |
| `skill_category` | One of 9 skill domains |
| `proficiency_level` | Beginner / Intermediate / Advanced / Expert |
| `learning_streak` | Consecutive learning days |
| `quiz_score` | Quiz performance |
| `project_score` | Project delivery score |
| `engagement_score` | Composite engagement metric |
| `peer_interaction_score` | Collaboration activity score |
| `mentor_interaction_score` | Mentorship engagement score |
| `future_skill_score` | Target: predicted future skill level |

**Skill Categories:** Programming · Data Science · Machine Learning · AI · Database · Cloud Computing · DevOps · Web Development · Soft Skills

---

## 🔄 Workflow

```
Raw Data Generation
        ↓
Data Cleaning & Preprocessing
  (Missing values · Duplicates · Outlier Detection · Encoding · Scaling)
        ↓
Feature Engineering
  (average_performance · engagement_index · learning_consistency_score
   skill_growth_score · learning_velocity · proficiency_index)
        ↓
┌─────────────────┬────────────────────────┬──────────────────────┐
│  K-Means (K=3)  │  Apriori Association   │  Random Forest       │
│  Segmentation   │  Rule Mining           │  Regression          │
│  Sil=0.5245     │  143,918 rules         │  R²=0.9623           │
└────────┬────────┴────────────┬───────────┴──────────┬───────────┘
         ↓                     ↓                       ↓
  Learner Segments      Skill Co-Learning        Future Score
  (Beginner/Int/Adv)    Dependency Graph         Predictions
         ↓                     ↓                       ↓
         └─────────────────────┴───────────────────────┘
                               ↓
             Personalized Learning Path Engine
```

---

## 🧩 Clustering Approach — K-Means (K=3)

- **Elbow Method** and **Silhouette Analysis** both confirm K=3 as optimal
- Clustering performed on 8 engineered features (scaled with StandardScaler)
- PCA used for 2D visualization

| Segment | Description | Avg Performance |
|---------|-------------|-----------------|
| 🔴 Beginner Learners | Students building foundational skills | ~45 |
| 🟡 Intermediate Learners | Applied practitioners with moderate proficiency | ~62 |
| 🟢 Advanced Learners | High-performers with broad competency | ~79 |

---

## 🔗 Association Rule Mining — Apriori

Key co-learning patterns discovered (lift > 1.5):

| If Student Learns... | They Also Learn... | Lift |
|---------------------|-------------------|------|
| Python | Pandas, NumPy | 1.8+ |
| Machine Learning | Statistics, Scikit-Learn | 1.7+ |
| AWS | Docker, Kubernetes | 1.6+ |
| SQL | MongoDB, PostgreSQL | 1.65+ |
| LLMs | Prompt Engineering, RAG | 1.75+ |

---

## 🔮 Prediction Model — Random Forest Regressor

| Metric | Score |
|--------|-------|
| MAE | 3.097 |
| MSE | 14.46 |
| RMSE | 3.802 |
| R² | **0.9623** |

**Top Predictive Features:** `skill_score`, `quiz_score`, `assessment_score`, `project_score`, `engagement_score`

---

## 🗺️ Personalized Learning Recommendations

### 🔴 Beginner Learners
> Goal: Build solid programming and data literacy foundation

| Priority Skill | Hours |
|----------------|-------|
| Python Basics | 20h |
| SQL Fundamentals | 15h |
| Git Essentials | 10h |
| Statistics 101 | 18h |
| Data Viz Basics | 12h |

### 🟡 Intermediate Learners
> Goal: Develop production-ready ML and engineering capabilities

| Priority Skill | Hours |
|----------------|-------|
| Machine Learning | 30h |
| Data Engineering | 25h |
| Cloud Fundamentals | 20h |
| NumPy/Pandas | 15h |
| REST APIs | 18h |

### 🟢 Advanced Learners
> Goal: Master frontier AI technologies and deployment

| Priority Skill | Hours |
|----------------|-------|
| Deep Learning | 35h |
| MLOps | 28h |
| LLM Applications | 32h |
| Advanced Cloud | 25h |
| RAG Systems | 22h |

---

## 📈 Visualizations

| # | Visualization | File |
|---|---------------|------|
| 1 | Skill Distribution Analysis | `skill_distribution.png` |
| 2 | Skill Gap Heatmap | `skill_gap_heatmap.png` |
| 3 | Cluster Visualization (PCA) | `cluster_visualization.png` |
| 4 | Skill Correlation Matrix | `skill_correlation_matrix.png` |
| 5 | Learning Path Dashboard | `recommendation_dashboard.png` |
| 6 | Future Skill Prediction | `future_skill_prediction.png` |
| 7 | Learner Segments Profile | `learner_segments.png` |
| 8 | Cluster Profile Analysis | `cluster_profile_analysis.png` |
| 9 | Association Rules Network | `association_rules_graph.png` |

---

## 🛠️ Installation

```bash
git clone https://github.com/your-username/Skill-Graph-Learner-Segmentation.git
cd Skill-Graph-Learner-Segmentation
pip install -r requirements.txt
```

## 🚀 Usage

```bash
# Run the full analysis notebook
jupyter notebook skill_gap_analysis.ipynb

# Or execute headlessly
jupyter nbconvert --to notebook --execute skill_gap_analysis.ipynb
```

---

## 🔮 Future Improvements

- [ ] Deploy as an interactive Streamlit / FastAPI web application
- [ ] Integrate real-time student performance data via LMS APIs
- [ ] Add DBSCAN / Hierarchical Clustering for comparison
- [ ] Implement graph neural networks for skill dependency modeling
- [ ] Build a live recommendation API with model versioning (MLflow)
- [ ] Add explainability layer with SHAP values for RF model

---

## 📁 Repository Structure

```
Skill-Graph-Learner-Segmentation/
├── dataset.csv                        ← Generated educational dataset (3,936 records)
├── skill_gap_analysis.ipynb           ← Complete analysis notebook (13 sections)
├── README.md                          ← This file
├── REPORT.md                          ← Business report
├── requirements.txt                   ← Python dependencies
├── .gitignore
└── visualizations/
    ├── skill_distribution.png
    ├── skill_gap_heatmap.png
    ├── cluster_visualization.png
    ├── skill_correlation_matrix.png
    ├── recommendation_dashboard.png
    ├── future_skill_prediction.png
    ├── learner_segments.png
    ├── cluster_profile_analysis.png
    └── association_rules_graph.png
```

---

## 👤 Author

**AI/ML Developer Assessment — Task 11**  
*Altrodav Technologies Technical Assessment*  
*Topic: Skill Graph Clustering & Learner Segmentation using Unsupervised Learning*  
*Difficulty: Intermediate | Duration: 6 Hours*

---

> *"The goal of education is not to fill a bucket but to light a fire."*  
> This system ensures every learner gets the fire lit in exactly the right place.
