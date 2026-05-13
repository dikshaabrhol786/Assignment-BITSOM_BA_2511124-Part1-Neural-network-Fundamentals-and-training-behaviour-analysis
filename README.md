# Part 1 - Neural Network Analysis

## Project Overview
This project focuses on building a feed-forward neural network model to predict customer churn using a customer churn dataset.

The project includes:
- Dataset exploration
- Data preprocessing
- Neural network model building
- Model training and evaluation
- Hyperparameter experimentation
- Final analysis and reflection

---

# Dataset Information

Dataset Name:
`customer_churn_nn.csv`

Target Variable:
- `churn`
  - 1 = Customer churned
  - 0 = Customer retained

Categorical Features:
- region
- plan_type
- contract_type
- payment_method

Numerical Features:
- tenure
- monthly_charges
- support_tickets
- delay_count
- data_usage
- satisfaction_score
- referral_count

---

# Tasks Performed

## Task 1: Dataset Understanding
- Checked dataset shape
- Checked missing values
- Generated statistical summary
- Visualized target variable distribution

## Task 2: Data Preprocessing
- Removed customer_id column
- Encoded categorical variables
- Scaled numerical features
- Split dataset into training and testing sets

## Task 3: Neural Network Model Building
- Built feed-forward neural network using TensorFlow/Keras
- Used hidden layers with activation functions
- Compiled model using Adam optimizer and binary crossentropy loss

## Task 4: Training and Evaluation
- Trained the model
- Evaluated training and testing accuracy
- Generated confusion matrix and classification report

## Task 5: Hyperparameter Experimentation
Conducted multiple experiments by changing:
- Number of neurons
- Activation functions
- Epochs
- Batch size

Compared performance across different configurations.

## Task 6: Final Reflection
Discussed:
- Role of weights and biases
- Importance of activation functions
- Impact of learning rate
- Underfitting and overfitting

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- Matplotlib
- Jupyter Notebook

---

# Repository Structure

```txt
part-1-neural-network-analysis/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_comparison_table.csv
    └── evaluation_outputs.png