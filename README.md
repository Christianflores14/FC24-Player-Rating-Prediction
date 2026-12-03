## EA Sports FC 24 Player Rating Prediction

Project Overview

This project uses machine learning to predict soccer player Overall ratings in EA Sports FC 24 based on individual player attributes.

As someone who has played soccer for most of my life, I wanted to combine my interest in the sport with the machine learning concepts I learned throughout my course at UNC Charlotte.

Dataset

The dataset contains 17,326 soccer players and 47 original columns, including player attributes such as pace, shooting, passing, dribbling, defending, physicality, reactions, and position.

Training samples: 13,860

Testing samples: 3,466

Target variable: Overall rating

Train/test split: 80/20

Technologies Used

Python

Jupyter Notebook

Pandas

NumPy

Matplotlib

Scikit-learn

Machine Learning Algorithms

Linear Regression

Linear Regression was used as a baseline model to predict player ratings through linear relationships between player attributes and Overall ratings.

Artificial Neural Network

The Neural Network uses:

Two hidden layers with 64 and 32 neurons

ReLU activation function

Adam optimizer

Standardization

Early stopping

Results

Metric

Linear Regression

Neural Network

MAE

1.4696

0.3909

RMSE

1.8928

0.4951

R-squared

0.9263

0.9950

Within One Rating Point

42.33%

95.73%

Exact Rating Prediction

22.07%

70.25%

The Neural Network outperformed Linear Regression across all evaluation metrics and all 15 player positions.

Ablation Study

An additional experiment was conducted by removing the Reactions attribute, which had the strongest correlation with Overall ratings.

Model

MAE

RMSE

R-squared

Original Neural Network

0.3909

0.4951

0.9950

Without Reactions

0.5003

0.6527

0.9912

Removing Reactions increased MAE by approximately 28%, suggesting that the attribute provides valuable predictive information.

Key Findings

Neural Networks were more effective than Linear Regression for this dataset.

Reactions had the strongest correlation with Overall ratings.

Prediction performance varied across player positions.

The Neural Network predicted approximately 96% of players within one rating point.

Limitations

The dataset represents only one edition of EA Sports FC.

Certain player positions are underrepresented.

Goalkeeper-specific information was excluded.

Potential target leakage requires further investigation.

The project predicts video game ratings rather than real-world soccer performance.

Running the Project

Clone this repository.

Install the required Python libraries using pip install -r requirements.txt.

Download the original EA Sports FC 24 dataset and place it in the project directory.

Open FC24_Player_Rating_Prediction.ipynb in JupyterLab.

Run all cells.

Author

Christian Flores

University of North Carolina at Charlotte

Computer Science — Cybersecurity and Artificial Intelligence

Acknowledgements

This project was developed using concepts covered in my machine learning course. ChatGPT assisted with project planning, code development, debugging, explanations, and documentation. All reported experimental results were obtained from the executed notebook.
