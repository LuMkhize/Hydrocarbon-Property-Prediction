# Hydrocarbon Property Prediction

This project demonstrates a machine learning workflow using **RDKit** and **scikit-learn** to predict the **melting** and **boiling points** of hydrocarbons based on molecular features.

📄 Dataset  
Hydrocarbon dataset (CSV) containing SMILES representations and physical properties.  

💡 Objective  
Predict melting and boiling points of hydrocarbons using molecular descriptors extracted from SMILES.  

⚙️ Technologies Used  
- RDKit (for molecular feature extraction)  
- Python (pandas, numpy, matplotlib, seaborn)  
- scikit-learn (RandomForestRegressor, preprocessing, evaluation)  

🧪 Pipeline Steps  
**Data Loading and Cleaning**  
- Read CSV dataset  
- Remove unnecessary or null-heavy columns  

**Feature Engineering**  
- Extract molecular weight and aromatic ring count from SMILES using RDKit  

**Modeling**  
- Random Forest Regressor for both melting and boiling point prediction  

**Evaluation**  
- Metrics: MSE, RMSE, R²  
- Visualizations: Predicted vs. Actual plots  

📊 Results  
- **Melting Point Model**: R² ≈ 0.70 (moderate performance, room for improvement)  
- **Boiling Point Model**: R² ≈ 0.99 (excellent performance)  
