# EA Sports FC 24 Player Rating Prediction

## Project Overview

This project was developed for ITCS 3156: Introduction to Machine Learning
at the University of North Carolina at Charlotte.

The objective is to predict soccer player overall ratings using player
attributes from EA Sports FC 24 and compare the performance of two
supervised machine learning algorithms.

## Dataset

- Dataset: EA Sports FC 24 Full Players Database and Stats
- Total samples: 17,326 players
- Original features: 47 columns
- Selected input features: 40
- Target variable: Overall Rating
- Dataset file: `fc24_players.csv`

## Machine Learning Algorithms

- Linear Regression
- Artificial Neural Network (Multilayer Perceptron)

Both models are evaluated using Mean Absolute Error (MAE),
Root Mean Squared Error (RMSE), and R².

## Repository Contents

| File | Description |
| --- | --- |
| `FC24_Player_Rating_Prediction.ipynb` | Complete source code and experimental results |
| `fc24_players.csv` | Dataset used for training and testing |
| `README.md` | Project documentation |

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

Install the required libraries using:

```bash
pip install pandas numpy matplotlib scikit-learn jupyterlab
```

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Ensure the CSV dataset and Jupyter Notebook are in the same directory.
4. Launch JupyterLab:

   ```bash
   jupyter lab
   ```

5. Open `FC24_Player_Rating_Prediction.ipynb`.
6. Select **Run All Cells** to reproduce the experiments and visualizations.

## Author

Christian Flores

University of North Carolina at Charlotte

College of Computing and Informatics

ITCS 3156: Introduction to Machine Learning

December 2026

## Acknowledgements

This project was developed using relevant coursework, lecture slides,
class notes, and programming assignments from ITCS 3156.
ChatGPT was used as a supplementary tool for technical guidance,
debugging, corrections, and improving clarity.
