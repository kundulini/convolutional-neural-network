# 🧠 Neural Networks Course Project: A Deep Dive into CNN Behavior

This is an academic project for a Neural Networks course, designed to practically and deeply analyze the impact of three fundamental components—**Normalization**, **Weight Initialization**, and **Regularization**—on the training process of a Convolutional Neural Network (CNN).

The experiments focus on training speed, convergence, stability, and the critical problem of **overfitting**. All models were implemented in **PyTorch** and trained on the **FashionMNIST** dataset.

---

## 🔬 Project Experiments and Concepts Explored

The repository is divided into three major experiments and a final analysis.

### 1. Normalization Analysis

This experiment investigates how different normalization layers affect model stability and convergence speed.
* **Mode 1:** No Normalization (Baseline)
* **Mode 2:** **Batch Normalization** (Applied after each Conv layer)
* **Mode 3:** **Layer Normalization** (Applied after each Conv layer)



### 2. Weight Initialization Analysis

This section analyzes how the training's "starting point" (weight initialization) impacts convergence and remedies the vanishing/exploding gradient problem.
* **Mode 1:** **Random Normal** (A simple, naive initialization)
* **Mode 2:** **Xavier (Glorot) Initialization**
* **Mode 3:** **He (Kaiming) Initialization**



### 3. Regularization Analysis

This experiment compares various techniques for combating overfitting.
* **Mode 1:** No Regularization (Baseline Overfit Model)
* **Mode 2:** **L2 Regularization** (Weight Decay)
* **Mode 3:** **Dropout** (with p=0.3 and p=0.5)
* **Mode 4:** **Data Augmentation** (Rotation, Translation, Flip)
* **Mode 5:** **Combined** (L2 + Dropout + Augmentation)



---

## 📈 Key Findings and Analysis

After running all experiments, the following key insights were gathered:

1.  **Speed and Stability (Initialization & Normalization):**
    * **He (Kaiming) Initialization** provided the fastest convergence. This is due to its mathematical design, which specifically accounts for the **ReLU** activation function (compensating for its halving effect on signal variance).
    * **Xavier Initialization**, being designed for symmetric activations like `tanh`, was suboptimal for `ReLU`, leading to a mild vanishing gradient and slower learning.
    * **Batch Normalization** effectively accelerated training and acted as a regularizer. In contrast, **Layer Normalization** proved incompatible with this CNN architecture, causing severe instability.

2.  **Overfitting (Regularization):**
    * The most surprising finding was that **Dropout** was the clear winner, while L2 and Augmentation actually performed *worse* than the baseline.
    * **Final Analysis:** The model was not suffering from a simple overfitting problem. The root cause was identified as **co-adaptation** in the final **Fully Connected (FC) layer**. Dropout acted as a "surgical" solution, breaking these complex dependencies and forcing the network to learn more robust, generalizable features.

---

## 🛠 Technologies Used

* **Python 3**
* **PyTorch** (Model creation, training, and evaluation)
* **Matplotlib** (Plotting all analysis graphs)
* **Numpy**
* **Scikit-learn** (For confusion matrices)
* **Google Colab** (Execution environment)

## 🚀 How to Run

All code is contained within the `.ipynb` notebook. To run the experiments, simply open the notebook in Google Colab and execute the cells in order. The FashionMNIST dataset will be downloaded automatically.
