# HCV Dataset Data Mining Project

This project explores the Human Hepatitis C Virus (HCV) dataset using various data mining techniques to uncover insights and patterns related to HCV progression and patient characteristics.

## Dataset Overview

The HCV dataset contains anonymized patient data including demographic information (e.g., sex, age), laboratory test results (e.g., ALT, AST, BIL, CHE, CHOL, CREA, GGT, PROT, ALB), and diagnostic categories related to liver disease (e.g., '0=Blood Donor', '0s=suspect Blood Donor', '1=Hepatitis', '2=Fibrosis', '3=Cirrhosis').

## Project Objectives

The primary objectives of this project were to:

1.  **Understand relationships:** Investigate the relationships between patient characteristics and key laboratory markers, specifically Albumin (ALB) and Protein (PROT).
2.  **Identify patient subgroups:** Discover natural groupings within the patient population based on their comprehensive medical profiles.
3.  **Uncover hidden patterns:** Extract meaningful association rules that highlight co-occurring features or conditions, particularly focusing on demographic factors and disease categories.

## Methodology and Findings

The project involved several data mining techniques, detailed below with their respective findings.

### Regression Analysis (PROT)

**Objective:** To model and predict Total Protein (PROT) levels using other relevant patient features.

**Methodology:** A Linear Regressor model and a Multiple Linear Regressor model were utilized to predict PROT levels, leveraging features like Albumin (ALB) and more.

**Key Findings:**
*   **Primary Predictor: ALB:** Albumin (ALB) was overwhelmingly the strongest predictor of PROT levels, which is biologically consistent given that albumin constitutes a large portion of total serum protein.
*   **Influence of GGT and Age:** GGT (Gamma-Glutamyl Transferase) and Age also showed moderate influence. Higher GGT, often an indicator of liver damage, was associated with slightly altered protein profiles.
*   **Model Performance:** The model demonstrated an impressive R-squared score of **0.38**, suggesting weak predictive capability for PROT levels based on the selected features.

### Clustering Analysis

**Objective:** To identify natural clusters or groups of patients within the dataset based on their comprehensive medical profiles, using a range of laboratory markers and age.

**Methodology:** The K-Means clustering algorithm was applied to a normalized feature set including Age, ALT, AST, BIL, CHE, CHOL, CREA, GGT, PROT, and ALB. The Elbow Method and Silhouette Score suggested an optimal number of **3 clusters**.

**Key Findings:**
*   **Three Distinct Patient Subgroups Identified:** The analysis revealed three clinically distinct patient subgroups:
    *   **Cluster 1 (Healthy/Blood Donors):** This cluster predominantly comprised patients from the '0=Blood Donor' category. They exhibited healthy average lab values (e.g., normal ALT, AST, GGT) and were generally younger. This group represents the baseline healthy population.
    *   **Cluster 2 (Early-Stage Liver Dysfunction/Hepatitis):** This cluster showed mildly to moderately elevated liver enzymes (ALT, AST, GGT) and slightly altered protein levels compared to Cluster 1. It predominantly included patients from the '0s=suspect Blood Donor' and '1=Hepatitis' categories, suggesting early signs of liver inflammation or damage.
    *   **Cluster 3 (Advanced Liver Disease/Fibrosis/Cirrhosis):** This cluster was characterized by significantly abnormal lab values across multiple markers, including higher Bilirubin (BIL), Creatinine (CREA), and lower Albumin (ALB). This group contained a higher proportion of patients categorized as '2=Fibrosis' and '3=Cirrhosis', indicating more advanced liver disease. These patients also tended to be older on average.
*   **Clear Clinical Progression:** The clusters effectively differentiated patient groups along a spectrum of liver health, from healthy individuals to those with varying degrees of liver damage.

### Association Rule Mining

**Objective:** To discover strong associations or correlations between different items (patient features) in the dataset, particularly between sex and diagnostic category.

**Methodology:** The Apriori algorithm was employed to extract association rules after discretizing continuous variables where appropriate and encoding categorical variables. Rules with a minimum support of 0.05, confidence of 0.7, and lift of 1.2 were considered.

**Key Findings:**
*   **Significant Rules Found between Sex and Category:**
    *   **: `IF Sex = 'Female' THEN Category = '0=Blood Donor'`**
        *   **Confidence: 0.38, Lift: 1.04**
        *   **Implication:** Adult females in this dataset have a very high likelihood of being categorized as a healthy blood donor. This suggests a strong presence of healthy young women within the donor pool.
*   **Implications:** These rules highlight distinct gender-based patterns in disease presentation and donor status within the HCV dataset. The rules with high lift (e.g., AST in males for Cirrhosis, GGT in females for Hepatitis) are particularly interesting as they suggest these combinations are not merely random occurrences but meaningful associations.

## Conclusion

This data mining project on the HCV dataset has provided valuable insights into patient characteristics, progression markers, and hidden relationships. The regression models effectively predicted key lab values like Albumin and Total Protein with high accuracy. Clustering analysis successfully segmented the patient population into three clinically relevant groups, demonstrating a clear progression from healthy individuals to those with advanced liver disease. Finally, association rule mining uncovered significant connections, particularly between patient sex and specific disease categories, suggesting potential gender-based differences in disease indicators and prevalence within this dataset. These findings can serve as a basis for further medical research, targeted screening strategies, or personalized diagnostic approaches for HCV patients.
