# ENGR 418 Final Project: Advanced Housing Price Prediction Pipeline

An end-to-end machine learning pipeline for residential property valuation, modeled after the classic 80-feature Ames Housing dataset. This project demonstrates rigorous data preprocessing, informative missingness analysis, feature engineering, and regression modeling to predict home sale prices accurately.

---

## 👥 Team Members & Responsibilities
- **Denis Rotaru - Team Lead**: End-to-end Python pipeline development, data cleaning, feature engineering, model training architecture, maintenance of the GitHub repository, and using technical background to guide project deliverables. 
- **Michael Janzen - Technical Reporting**: Professional academic documentation and reporting of full design process and key findings. 
- **Geyser Amani - Course Theory Validator**: Ensuring alignment with course theory and highlighting key concepts to implement in the project.

---

## 🎯 Project Goals & Scope
- **Objective:** Build a housing price prediction model by taking a machine learning engineering path of data preparation, analysis and model training/validation. 
- **Key Challenges Addressed:** Handling high-dimensional data (80 columns), analyzing informative missingness in data, and mitigating multicollinearity, and ultimately testing various models to come 
- **Deliverables:** A complete machine learning model to predict housing prices. Complete with engineering analysis and decision making documentation to improve and develop final model. 

---

## 📊 Project Architecture & Pipeline
```mermaid
flowchart TD
    %% Styling
    classDef data fill:#e1f5fe,stroke:#039be5,stroke-width:2px,color:#01579b;
    classDef process fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px,color:#4a148c;
    classDef model fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#1b5e20;
    classDef ensemble fill:#fff3e0,stroke:#fb8c00,stroke-width:3px,color:#e65100;

    subgraph Ingestion["Part 0: Data Ingestion & Splitting"]
        A["Ames Housing Dataset<br>(Unified from GitHub)"] --> B["Profile Columns<br>(Numeric & Categorical)"]
        B --> C["Data Splitting<br>(70% Train, 15% Val, 15% Test)"]
    end

    subgraph Exploratory["Part 1: Preprocessing & Exploratory Analysis"]
        C --> D["Explore Missing Values<br>(KDE Density Plots)"]
        C --> E["Feature Correlation Analysis"]
        E --> E1["Pearson Correlation (r)<br>(Numeric Features vs Price)"]
        E --> E2["One-Way ANOVA (F-Statistic)<br>(Categorical Features vs Price)"]
    end

    subgraph Experimental_Models["Part 1 to Part 4: Experimental Model Sandbox"]
        %% Numeric Linear Baseline Tracks
        E1 --> V0["Model V0 Baseline<br>(All Raw Numeric Features)"]
        E1 --> V1["Model V1 Baseline<br>(13 High-Correlation Numeric Features)"]
        E1 --> V1_1_1["Model V1.1.1 Baseline<br>(Top 6 Numeric Features)"]

        %% Categorical Baseline Track
        E2 --> V1_2["Model V1.2 Baseline<br>(Top 5 ANOVA Categorical Features)"]

        %% Cleaned Linear Modeling Tracks
        D --> V2_1_Hybrid["Model V2.1 Hybrid Linear<br>(All Numeric + Categorical, Drop High-Missing)"]
        E1 --> V2_2["Model V2.2 Cleaned Numeric<br>(Multicollinerarity Removal)"]

        %% Advanced Dimension Reduction Track
        E1 --> V3["Model V3 PCA Regression<br>(26 Components: 95% Var)"]

        %% Non-Linear Modeling Track
        E1 --> V4["Model V4 Random Forest<br>(All Raw Numeric Features)"]
    end

    subgraph Blended_Ensemble["Part 5: Combined Recommendation"]
        V4 -->|"80% Strength"| V5[["Model V5 (Weighted Blender)<br>(Ensembled Prediction Engine)"]]
        V2_1_Hybrid -->|"20% Strength"| V5
    end

    subgraph Application["Part X: Interactive Dashboard"]
        V5 --> J["Real-Time Sandbox<br>(ipywidgets sliders)"]
    end

    %% Apply Styles
    class A,B,C data;
    class D,E,E1,E2 process;
    class V0,V1,V1_1_1,V1_2,V2_1_Hybrid,V2_2,V3,V4 model;
    class V5,J ensemble;
```

## ▶️ Running Instructions
- **Step 0 (Optional):** Downloading the Dataset 
- **Step 1:** Download the Google Colab Model File
- **Step 2:** Run all the required steps
- **Step 3:** Play around with the interactive price predictor

## 📝 Summary of Results and Reflection
Summaries to be added 

