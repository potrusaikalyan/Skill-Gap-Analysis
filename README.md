# 🎓 Skill Graph Clustering & Learner Segmentation using Unsupervised Learning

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


## 🎯 Problem Statement

Modern learning platforms struggle to:
- Understand each student's true skill level across diverse competency areas
- Identify which skill gaps most impact learning outcomes
- Deliver personalized, actionable learning recommendations at scale

This project solves all three using unsupervised and supervised machine learning.


## 🔄 Workflow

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
             
## 📁 Repository Structure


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
