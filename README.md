EU Sustainability Performance Tier Classification

*** Project Overview

This project was developed as part of the "Applied AI" Program to analyze and classify EU countries into performance tiers based on their sustainability indicators.  
The goal was to identify policy pathways for countries to advance between tiers and provide data-driven recommendations for EU decision-makers.

The project consists of:
1. Data Preparation & Feature Engineering
2. Model Training & Evaluation (Logistic Regression & Random Forest)  
3. Policy Insights & Use Case Documentation  

*** Project Structure

eu_project/
│
├── data/ # Raw datasets
│ └── eu_sdg_performance_data.csv
│
├── policy_analysis/ # Policy recommendations and tier roadmaps
│ └── EU Sustainability Performance Tier Classification.pdf
│
├── use_case_documentation/ # AppliedAI use case template screenshots
│ └── UseCase1.jpg
│ └── UseCase2.jpg
│ └── UseCase3.jpg
│ └── UseCase4.jpg
│ └── UseCaseDocumentation_Olena_Danilevych.pdf
│
├── EU_project.ipynb
├── README.md # Project documentation
└── requirements.txt (optional) # Python dependencies

*** Workflow
Part 1: Data Exploration & Understanding
- Loaded and cleaned the dataset.
- Explored target variable `performance_tier`.
- Analyzed features and correlations.
- Visualized patterns across tiers.

Part 2: Model Training & Evaluation
- Preprocessed data and handled missing values.
- Trained Logistic Regression and Random Forest classifiers.
- Identified most important features (e.g., digitalization, governance, renewables).

Part 3: Policy Insights & Documentation
- Defined tier profiles and upgrade pathways.
- Developed country-specific recommendations.
- Completed appliedAI Use Case documentation template.

*** Methods & Models
- Data scaling with `StandardScaler`  
- Classification models:
  - Logistic Regression (solver = newton-cg) - Accuracy ≈ 0.92  
  - Random Forest - Accuracy ≈ 0.95  
- Feature importance analysis to identify key sustainability drivers:
  - Digital infrastructure (SDG9)
  - Governance (SDG16)
  - Renewable energy (SDG7)
  - Education (SDG4)
  - Income equality (SDG10)

*** Key Findings
- Random Forest achieved the highest performance with ~95% accuracy.  
- Both models highlighted digitalization, governance, and renewables as the strongest predictors of higher-tier placement.  
- Clear advancement pathways were identified for candidate countries close to the next tier.

*** Policy Insights
- Tier profiles were defined to characterize strengths of leaders, followers, and laggards.  
- Advancement roadmaps were created to guide candidate countries (e.g., Hungary, Romania, France, UK) in improving their performance.  
- Recommendations are available in `/policy_analysis/`.

*** Value Gain
- Provides EU policymakers with data-driven, actionable insights.  
- Helps allocate resources efficiently by targeting the most impactful improvement areas.  
- Supports long-term monitoring of sustainability performance across the EU.

*** Tech Stack
- Python 3.13.5  
- Libraries: `pandas`, `numpy`, `scikit-learn`, `matplotlib`  
- Jupyter Notebook for exploration and visualization  

*** How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/da-lena/EU_project.git
   cd eu_project

2. Open Jupyter Notebook:
   jupyter notebook notebooks/analysis.ipynb

*** Author
Project developed by Olena Danilevych as a part of Applied AI Program (Kiron)