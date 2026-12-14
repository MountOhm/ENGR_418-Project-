# ENGR 418 Final Project: Advanced Housing Price Prediction Pipeline

<img width="1920" height="1218" alt="image" src="https://github.com/user-attachments/assets/2ba09212-3404-41bf-a3a2-06ac57fd0286" />
Image source: https://cre.org/real-estate-issues/a-brief-review-of-house-price-forecasting-methods/

---

An end-to-end machine learning pipeline for residential property valuation, modeled after the classic 80-feature Ames Housing dataset. This project demonstrates rigorous data preprocessing, informative missingness analysis, feature engineering, and regression modeling to predict home sale prices accurately.

[![Machine Learning Hosuing Price Prediction Model Video ](https://youtube.com)]([https://www.youtube.com/watch?v=VIDEO_ID](https://youtu.be/iv_vQ6FVdHg))

!Please note, QR code has been deactivated!
Video drawings were rendered using AI as well as having a proffesional AI Narrator. All content, ideas and script were designed by our team. 

---
## Dataset Overview: Ames Housing
The **Ames Housing dataset** (compiled by Dean De Cock) contains 2,930 residential home sales in Ames, Iowa from 2006 to 2010 across roughly 80 features describing property size, quality, condition, and location. It is a staple machine learning benchmark because it mixes numerical and categorical variables, has plenty of real-world quirks (like missing values that indicate the absence of a feature rather than bad data), and still reflects core pricing relationships even though raw dollar values reflect a past market.

## How to Run
1. **Get the files:** Make sure you have the notebook **`ENGR_418_Project`** (e.g., `ENGR_418_Project.ipynb`) and the dataset **`AmesHousing.csv`**.
2. **Open in Google Colab:**
   - Upload `ENGR_418_Project` to [Google Colab](https://colab.research.google.com/) (or open it directly from Google Drive).
3. **Load `AmesHousing.csv`:**
   - If your notebook uses Google Drive, place `AmesHousing.csv` in the expected Drive folder and run the Drive mount/path cell.
   - Otherwise, click the **Files** icon (folder) on the left sidebar in Colab, upload `AmesHousing.csv` into the session working directory, and make sure the file path in the data-loading cell points to `AmesHousing.csv`.
4. **Run the notebook:** Execute the cells from top to bottom (**Runtime > Run all**) to reproduce the data exploration, preprocessing pipelines, model training, and evaluation results.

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

## 📝 Summary of Results and Reflection

| Version | Type | Features | Train $R^2$ | Val $R^2$ | Train RMSE | Val RMSE | Key Takeaway |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **V0** | Linear | All Raw Numeric | `0.8353` | `0.7638` | `$32,945.53` | `$37,638.75` | Raw numeric baseline; collinear, no categoricals |
| **V1** | Linear | 13 Numeric (`\|r\| >= 0.40`) | `0.8112` | `0.7315` | `$35,272.16` | `$40,130.34` | Dropping moderate features lost useful signal |
| **V1.1.1** | Linear | Top 6 Numeric (`\|r\| >= 0.60`) | `0.7888` | `0.7050` | `$37,303.42` | `$42,058.34` | Over-pruning degraded fit; high `r` alone isn't enough |
| **V1.2** | Linear | Top 5 Categorical (ANOVA) | `0.6817` | `0.6214` | `$45,794.70` | `$47,648.66` | Categorical baseline; descriptive, incomplete alone |
| **V2.1** | Linear | Numeric + Cat (Excl. `Alley`/`MiscFeature`) | `0.9362` | `0.7997` | `$20,496.72` | `$34,654.85` | **Best Linear Model**; combining types gave big jump |
| **V2.2** | Linear | Cleaned Numeric (Dropped redundant) | `0.8343` | `0.7653` | `$33,046.68` | `$37,513.91` | Stabilized weights; slight Val $R^2$ gain over V0 |
| **V3** | Linear | 26 PCA Components (95% var) | `0.8200` | `0.7502` | `$34,439.01` | `$38,708.26` | Removed collinearity, slightly below V2.2 on Val |
| **V4** | Random Forest | All Raw Numeric | `0.9838` | `0.8679` | `$10,329.87` | `$28,143.32` | Captures non-linear price/quality curves well |
| **V5 (Blend)** | Ensemble | 80% Random Forest + 20% V2.1 | *N/A* | **`0.8751`** | *N/A* | **`$27,367.77`** | **Top Model**; lowers variance with linear stability |

*Note: The locked-in Model V5 Blender was evaluated once on the completely unseen holdout **Test Set**, achieving an unbiased **Test $R^2$ of `0.9290`** and a **Test RMSE of `$20,261.61`**.*

## Key Findings & Engineering Takeaways

### 1. Combining Numeric and Categorical Data Made the Biggest Difference
Early on, we saw that relying on only one type of feature created clear limits:
- **Numeric-only (Model V0, Val $R^2 = 0.7638$):** Captured house size and age, but missed important context like neighborhood, exterior material, and overall finish quality.
- **Categorical-only (Model V1.2, Val $R^2 = 0.6214$):** Captured location and property style, but had no way to scale prices based on actual square footage or room counts.
- **What we learned:** Combining both into our **Model V2.1 Hybrid** pipeline bumped validation $R^2$ up to **`0.7997`** which was our biggest jump across all linear models. You really need both physical measurements and descriptive categories to price a house well.

### 2. Missing Data Isn't Always Useless Noise
Normally, it's tempting to just drop columns that are mostly empty (like anything over 40% missing). However, plotting the distributions showed that missing values often carry real meaning in housing data:
- Features like `Pool QC` (99.5% missing), `Fence` (80.4% missing), and `Fireplace Qu` (48.5% missing) aren't just random gaps, they usually mean the house simply doesn't have that feature.
- Houses that *do* have them sit in noticeably higher price ranges.
- **What we learned:** Dropping these columns would have thrown away useful pricing clues. Filling missing categories with a `"missing"` label and numeric gaps with the median let the model use that presence/absence signal instead of losing it.

### 3. Fixing Collinearity Helped, but Non-Linear Models Handled the Data Better
Linear regression struggles when two features tell the same story, like `Garage Cars` and `Garage Area` ($r = 0.89$) or `Gr Liv Area` and `TotRms AbvGrd` ($r = 0.81$):
- **Dropping redundant features (Model V2.2):** Cleaned up unstable weights and nudged validation $R^2$ slightly up from `0.7638` to `0.7653`.
- **PCA (Model V3):** Removed correlation using 26 principal components (95% variance), though validation $R^2$ dipped slightly to `0.7502`.
- **Switching to Random Forest (Model V4):** Moving away from straight-line assumptions jumped validation $R^2$ to **`0.8679`**. Housing prices don't scale completely linearly, especially for features like `Overall Qual`, where top-tier homes jump sharply in price and tree-based splits picked up those curves naturally.

### 4. Blending Our Top Models Gave the Best Overall Result
Our best setup, **Model V5 (Blender)**, reached a validation $R^2$ of **`0.8751`** (`$27,367.77` RMSE) by combining **80% Random Forest** and **20% Hybrid Linear Regression**:
- **Why it worked:** Random Forest is great at capturing complex non-linear patterns, while Linear Regression makes smoother, steadier baseline predictions.
- **What we learned:** Mixing the two helped balance out small swings in the Random Forest predictions, giving us lower validation error than either model achieved on its own.

## Potential Implementations & Future Work

### Related Work & Why Transparency Matters
Most existing automated valuation models (AVMs) on major real estate websites act as black boxes. They bundle neighborhood trends, listing history, and hidden proprietary adjustments together, often weighing features a buyer or seller might not actually care about. In contrast, our pipeline keeps every preprocessing step, feature weight, and model assumption completely transparent while still capturing the complex, non-linear relationships in housing data through our Random Forest and linear blend.

### Future Improvements: Fixed Baseline + Custom User Weights
A practical next step for this project would be turning the model into an interactive pricing tool with a two-tier weighting system:
- **Locked Structural Baselines:** Keep core physical drivers, such as square footage, overall build quality, and structural condition, locked down to proven, data-backed weights (with full disclosure to the user) so estimates remain grounded in real market behavior.
- **User-Controlled Preference Sliders:** Expose secondary amenity weights (such as garage capacity, basement finish, deck/porch space, or specific neighborhood factors) as adjustable sliders or input variables.

This setup would allow buyers and homeowners to view both an **objective market estimate** and a **personalized valuation** tailored to what they actually value in a home.

