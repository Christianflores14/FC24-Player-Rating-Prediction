# ⚽ EA Sports FC 24 Player Rating Prediction

### Predicting Soccer Player Overall Ratings Using Linear Regression and Artificial Neural Networks

**Author:** Christian Flores  
**University:** University of North Carolina at Charlotte  
**Major:** Computer Science — Cybersecurity and Artificial Intelligence

---

## 1. Project Overview

This project explores the application of machine learning to predict soccer player Overall ratings using player attributes from EA Sports FC 24.

Having played competitive soccer for most of my life, I wanted to combine my passion for the sport with the machine learning concepts I learned throughout my coursework at UNC Charlotte.

The main objective is to compare two machine learning algorithms:

- Linear Regression
- Artificial Neural Networks

The project investigates which algorithm produces more accurate predictions, how prediction performance varies across player positions, and which player attributes have strong relationships with Overall ratings.

---

## 2. Project Highlights

| Category | Result |
| :--- | ---: |
| Total Players | 17,326 |
| Original Dataset Columns | 47 |
| Selected Input Features | 40 |
| Player Positions | 15 |
| Machine Learning Algorithms | 2 |
| Best MAE | 0.3909 |
| Best RMSE | 0.4951 |
| Best R² Score | 0.9950 |
| Predictions Within One Rating Point | 95.73% |

---

## 3. Dataset

The dataset contains 17,326 soccer players from EA Sports FC 24, including individual player information, technical attributes, physical attributes, and Overall ratings.

### 3.1 Player Attributes

The dataset includes attributes such as:

- Age
- Pace
- Shooting
- Passing
- Dribbling
- Defending
- Physicality
- Acceleration
- Sprint Speed
- Finishing
- Vision
- Reactions
- Composure
- Strength
- Stamina
- Player Position
- Preferred Foot
- Skill Moves
- Weak Foot

**Target Variable:** Overall player rating

### 3.2 Dataset Statistics

| Statistic | Value |
| :--- | ---: |
| Total Players | 17,326 |
| Minimum Overall Rating | 47 |
| Maximum Overall Rating | 91 |
| Mean Overall Rating | 66.98 |
| Standard Deviation | 6.98 |
| Average Player Age | 25.78 |
| Youngest Player | 17 |
| Oldest Player | 43 |

### 3.3 Training and Testing Split

| Dataset | Samples | Percentage |
| :--- | ---: | ---: |
| Training Set | 13,860 | 80% |
| Testing Set | 3,466 | 20% |
| Total | 17,326 | 100% |

A random state of 42 was used to ensure reproducibility and maintain a consistent comparison between both models.

---

## 4. Exploratory Data Analysis

Exploratory data analysis was performed to better understand the dataset before evaluating the machine learning models.

The analysis included:

- Descriptive statistics
- Distribution of Overall ratings
- Distribution of player ages
- Player position distribution
- Correlation heatmaps
- Correlation analysis between player attributes and Overall ratings

### 4.1 Attributes Most Correlated With Overall Rating

| Rank | Attribute | Correlation |
| :---: | :--- | ---: |
| 1 | Reactions | 0.8864 |
| 2 | Passing | 0.7149 |
| 3 | Composure | 0.6705 |
| 4 | Physicality | 0.5555 |
| 5 | Jumping | 0.5491 |
| 6 | Shot | 0.5307 |
| 7 | Vision | 0.5117 |
| 8 | Long | 0.5106 |
| 9 | Shooting | 0.4752 |
| 10 | Ball | 0.4613 |

Reactions demonstrated the strongest positive correlation with Overall ratings among the numerical attributes analyzed.

However, correlation does not necessarily establish causation or independent feature importance.

---

## 5. Data Preprocessing

Several preprocessing techniques were applied to prepare the dataset for machine learning.

### 5.1 Feature Selection

Unnecessary identifying information was excluded from the model, including:

- Player Name
- Nation
- Club
- URL
- Dataset Index

The goalkeeper-specific GK column was also excluded because it contained missing values for outfield players.

### 5.2 Numerical Feature Standardization

Numerical features were standardized using `StandardScaler`.

The standardization formula is:

$$
z = \frac{x-\mu}{\sigma}
$$

Where:

- $x$ represents the original feature value.
- $\mu$ represents the feature mean.
- $\sigma$ represents the feature standard deviation.
- $z$ represents the standardized feature value.

### 5.3 Categorical Feature Encoding

Categorical features were converted into numerical representations using `OneHotEncoder`.

These features included:

- Position
- Attacking Work Rate
- Defensive Work Rate
- Preferred Foot
- Gender

Preprocessing was performed through machine learning pipelines to prevent test data from influencing the fitted preprocessing transformations.

---

## 6. Machine Learning Algorithms

### 6.1 Linear Regression

Linear Regression was implemented as the baseline model.

The algorithm predicts Overall ratings by learning a weighted linear relationship between player attributes and the target variable.

The hypothesis function is represented as:

$$
h_w(x)=w_0+w_1x_1+w_2x_2+\cdots+w_dx_d
$$

The squared-error cost function is:

$$
J(w)=\frac{1}{2N}\sum_{n=1}^{N}(h_w(x_n)-y_n)^2
$$

Linear Regression provides a relatively simple and interpretable baseline for evaluating the performance of a more complex neural network.

### 6.2 Artificial Neural Network

An Artificial Neural Network was implemented using Scikit-learn's `MLPRegressor`.

Unlike Linear Regression, neural networks can learn nonlinear relationships and interactions between player attributes.

The network uses the Rectified Linear Unit (ReLU) activation function:

$$
ReLU(z)=\max(0,z)
$$

### 6.3 Neural Network Architecture

| Parameter | Configuration |
| :--- | :--- |
| Model | MLPRegressor |
| Hidden Layer 1 | 64 Neurons |
| Hidden Layer 2 | 32 Neurons |
| Output Layer | 1 Neuron |
| Activation Function | ReLU |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Maximum Iterations | 300 |
| Early Stopping | Enabled |
| Random State | 42 |

The architecture consists of an input layer, two hidden layers, and a single output neuron that produces a continuous Overall rating prediction.

---

## 7. Model Evaluation

Both models were evaluated using the same testing dataset and evaluation metrics.

### 7.1 Mean Absolute Error (MAE)

MAE measures the average absolute difference between actual and predicted ratings.

$$
MAE=\frac{1}{N}\sum_{n=1}^{N}|y_n-\hat{y}_n|
$$

### 7.2 Root Mean Squared Error (RMSE)

RMSE measures prediction error while placing greater emphasis on larger errors.

$$
RMSE=\sqrt{\frac{1}{N}\sum_{n=1}^{N}(y_n-\hat{y}_n)^2}
$$

### 7.3 Coefficient of Determination (R²)

R² measures how much of the variation in the target variable is explained by the model.

$$
R^2=1-\frac{\sum_{n=1}^{N}(y_n-\hat{y}_n)^2}{\sum_{n=1}^{N}(y_n-\bar{y})^2}
$$

---

## 8. Experimental Results

### 8.1 Model Performance Comparison

| Evaluation Metric | Linear Regression | Neural Network |
| :--- | ---: | ---: |
| MAE | 1.4696 | **0.3909** |
| RMSE | 1.8928 | **0.4951** |
| R² Score | 0.9263 | **0.9950** |
| Within One Rating Point | 42.33% | **95.73%** |
| Exact Rating After Rounding | 22.07% | **70.25%** |

### 8.2 Performance Improvements

Compared with Linear Regression, the Neural Network achieved:

- Approximately 73.4% reduction in MAE.
- Approximately 73.8% reduction in RMSE.
- A 53.4 percentage-point improvement in predictions within one rating point.
- Lower average absolute prediction errors across all 15 player positions.

The results suggest that the Neural Network was more effective at learning complex relationships between player attributes and Overall ratings.

---

## 9. Position-Specific Analysis

Different soccer positions require different combinations of technical and physical abilities.

Both models were evaluated across all 15 player positions to determine whether prediction performance varied by position.

| Position | Linear Regression MAE | Neural Network MAE |
| :--- | ---: | ---: |
| CAM | 1.6946 | **0.4307** |
| CB | 1.7957 | **0.3204** |
| CDM | 1.2372 | **0.3739** |
| CF | 1.5226 | **0.5871** |
| CM | 1.3377 | **0.3669** |
| GK | 1.3867 | **0.5240** |
| LB | 1.3913 | **0.3990** |
| LM | 1.3368 | **0.4168** |
| LW | 1.4999 | **0.4128** |
| LWB | 1.3229 | **0.3566** |
| RB | 1.4908 | **0.3882** |
| RM | 1.5968 | **0.4235** |
| RW | 1.7473 | **0.3987** |
| RWB | 1.2811 | **0.3053** |
| ST | 1.2691 | **0.3723** |

### Key Observations

- The Neural Network outperformed Linear Regression across every position.
- Right wingbacks had the lowest Neural Network prediction error.
- Center forwards had the highest Neural Network prediction error.
- Goalkeepers presented additional challenges due to their specialized attributes.
- Center forwards had the smallest representation in the original dataset.

---

## 10. Feature Ablation Study

An additional experiment was conducted to investigate the contribution of the Reactions attribute.

Reactions was removed from the input features, and another Neural Network was trained using the remaining attributes.

### 10.1 Ablation Results

| Model | MAE | RMSE | R² |
| :--- | ---: | ---: | ---: |
| Original Neural Network | **0.3909** | **0.4951** | **0.9950** |
| Without Reactions | 0.5003 | 0.6527 | 0.9912 |

Removing Reactions resulted in an approximately 28% increase in Mean Absolute Error.

Although prediction performance decreased, the Neural Network continued to produce accurate predictions. This suggests that other player attributes also provide valuable predictive information.

---

## 11. Limitations

While the models achieved strong predictive performance, several limitations should be considered:

- The dataset represents only one edition of EA Sports FC.
- Certain player positions contain significantly fewer samples than others.
- Goalkeeper-specific information was excluded during preprocessing.
- Some player attributes contain overlapping information.
- Potential target leakage requires further investigation.
- Model performance was evaluated using a single training and testing split.
- The models estimate existing video game ratings rather than real-world soccer performance.

---

## 12. Future Improvements

Potential improvements to this project include:

- Implementing k-fold cross-validation.
- Performing hyperparameter tuning.
- Experimenting with different neural network architectures.
- Developing separate models for goalkeepers and outfield players.
- Evaluating additional machine learning algorithms.
- Incorporating datasets from multiple EA Sports FC editions.
- Investigating feature importance and potential target leakage.
- Developing an interactive player rating prediction application.

---

## 13. Conclusion

This project demonstrated how machine learning algorithms can be applied to soccer player data to estimate Overall ratings.

Although Linear Regression provided a strong baseline, the Artificial Neural Network consistently achieved better predictive performance across all evaluation metrics and player positions.

The Neural Network achieved a Mean Absolute Error of approximately 0.39 rating points, with 95.73% of predictions falling within one point of the actual Overall rating.

Through this project, I gained practical experience with data preprocessing, exploratory data analysis, supervised learning, neural networks, model evaluation, and experimental analysis.

The project also allowed me to combine my personal interest in soccer with my academic interests in computer science and artificial intelligence.

---

## 14. Technologies Used

| Technology | Purpose |
| :--- | :--- |
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Manipulation and Analysis |
| NumPy | Numerical Computations |
| Matplotlib | Data Visualization |
| Scikit-learn | Machine Learning |
| GitHub | Version Control and Documentation |

---

## 15. Installation and Usage

### Step 1: Clone the Repository

Use the GitHub Code button to copy the repository URL.

```bash
git clone YOUR_REPOSITORY_URL
```

### Step 2: Install Dependencies

```bash
pip install pandas numpy matplotlib scikit-learn jupyterlab
```

### Step 3: Prepare the Dataset

Place the EA Sports FC 24 CSV dataset inside the project directory.

Ensure the dataset filename matches the filename used in the Jupyter Notebook.

### Step 4: Launch JupyterLab

```bash
jupyter lab
```

### Step 5: Run the Notebook

Open the project notebook, restart the kernel, and run all cells to reproduce the experiments, results, and visualizations.

---

## 16. References

1. James, Gareth, et al. *An Introduction to Statistical Learning*. Springer.
   - https://www.statlearning.com/

2. Kingma, Diederik P., and Jimmy Ba. "Adam: A Method for Stochastic Optimization."
   - https://arxiv.org/abs/1412.6980

3. Pedregosa, Fabian, et al. "Scikit-learn: Machine Learning in Python." *Journal of Machine Learning Research*, 2011.
   - https://jmlr.org/papers/v12/pedregosa11a.html

4. Scikit-learn. "LinearRegression Documentation."
   - https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LinearRegression.html

5. Scikit-learn. "MLPRegressor Documentation."
   - https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPRegressor.html

6. Scikit-learn. "Common Pitfalls and Recommended Practices."
   - https://scikit-learn.org/stable/common_pitfalls.html

---

## 17. Acknowledgements

This project was developed using machine learning concepts covered throughout my coursework at the University of North Carolina at Charlotte.

ChatGPT was used to assist with project planning, code development, debugging, explanations, and documentation.

The experimental results were obtained through the execution of the project's Jupyter Notebook.

---

## Author

**Christian Flores**

University of North Carolina at Charlotte

Computer Science — Cybersecurity and Artificial Intelligence

**GitHub:** [Christianflores14](https://github.com/Christianflores14)

---

*Combining a passion for soccer with machine learning and artificial intelligence.*
