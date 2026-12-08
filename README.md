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

| Model Version | Model Type | Features Used | Train $R^2$ | Val $R^2$ | Train RMSE | Val RMSE | Key Takeaway / Performance Drivers |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Model V0** | Linear Regression | All Raw Numeric Features | `0.8353` | `0.7638` | `$32,945.53` | `$37,638.75` | Establishes the initial baseline. Suffers from collinearity and lacks any categorical insights. |
| **Model V1** | Linear Regression | 13 High-Correlation Numeric ($|r| \ge 0.40$) | `0.8112` | `0.7315` | `$35,272.16` | `$40,130.34` | Dropping moderate/low correlation features starved the model of signal, leading to poorer performance. |
| **Model V1.1.1** | Linear Regression | Top 6 Numeric Features ($|r| \ge 0.60$) | `0.7888` | `0.7050` | `$37,303.42` | `$42,058.34` | Narrowing the feature set further degraded performance; high individual correlation alone is insufficient. |
| **Model V1.2** | Linear Regression | Top 5 Categorical (ANOVA Selected) | `0.6817` | `0.6214` | `$45,794.70` | `$47,648.66` | Categorical-only baseline. Shows that categorical features are highly descriptive but cannot fully model price alone. |
| **Model V2.1 Hybrid** | Linear Regression | All Numeric + Categorical (Excl. `Alley`/`MiscFeature`) | `0.9362` | `0.7997` | `$20,496.72` | `$34,654.85` | **Best Linear Model.** Simultaneously using both types while selectively retaining informative high-missing features yields a massive gain. |
| **Model V2.2** | Linear Regression | Cleaned Numeric (Dropped redundant pairs) | `0.8343` | `0.7653` | `$33,046.68` | `$37,513.91` | Dropped `Garage Area`, `TotRms AbvGrd`, `1st Flr SF`. Stabilized model coefficients and slightly improved validation $R^2$ over V0. |
| **Model V3** | Linear Regression | 26 Principal Components (PCA 95%) | `0.8200` | `0.7502` | `$34,439.01` | `$38,708.26` | Orthogonal projection successfully eliminated multicollinearity, but validation score is slightly lower than V2.2. |
| **Model V4** | Random Forest | All Raw Numeric Features | `0.9838` | `0.8679` | `$10,329.87` | `$28,143.32` | Tree ensembles capture non-linear trends (e.g., exponential quality curves) beautifully. |
| **Model V5 (Blender)** | Weighted Ensemble | 80% Random Forest + 20% Hybrid Linear | *N/A* | **`0.8751`** | *N/A* | **`$27,367.77`** | **Top Overall Performer.** Successfully minimizes variance by blending powerful non-linear predictions with linear baseline stability. |

*Note: The locked-in Model V5 Blender was evaluated once on the completely unseen holdout **Test Set**, achieving an unbiased **Test $R^2$ of `0.9290`** and a **Test RMSE of `$20,261.61`**.*

