# Heart Disease Classification: Perceptron & Neural Networks

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-2.0%2B-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/NumPy-1.24%2B-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge" alt="Status" />
  <a href="[https](https://)://https://colab.research.google.com/drive/1hy0tNu_5oBbT9oP6ECvnlzehym9avJp9" target="_blank">
    <img src="https://img.shields.io/badge/Open_in_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open in Colab" />
  </a>

</p>

An end-to-end exploration of neural network fundamentals applied to binary classification on the **UCI Heart Disease dataset (ID = 45)**. This project progresses from building a classic **Perceptron from scratch** in NumPy to implementing manual backpropagation and training deep feedforward networks in **PyTorch**.

---

## Project Roadmap & Key Concepts

* **Part 1: Perceptron & Linear Separability (Completed)**
  * Custom NumPy implementation of the classic Perceptron learning rule.
  * Validation on linearly separable 2D synthetic data.
  * Empirical demonstration of linear decision boundary limitations on real-world clinical features (`thalach` vs. `oldpeak`).
* **Part 2: Manual Forward & Backward Pass **
  * Implementing multi-layer perceptrons (MLPs) and non-linear activation functions from scratch.
  * Computing exact gradients manually via the chain rule and applying weight updates without autograd.
* **Part 3: Deep Learning with PyTorch **
  * Training and evaluating neural networks using `torch.nn`, `BCEWithLogitsLoss`, and optimizers (`SGD`, `Adam`).
  * Analyzing model complexity, generalization, and overfitting on the full 13-feature clinical dataset.

---

## Dataset & Automated Fetching

To ensure full reproducibility without relying on local CSV files, the notebook fetches the public **Heart Disease dataset** directly from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/45/heart+disease) via `ucimlrepo` (`id=45`):

* **Samples:** 303 patient records (297 after removing rows with missing values).
* **Target Transformation:** Converted from multi-class (`0–4`) to binary classification (`0` = No heart disease, `1` = Presence of heart disease).
* **2D Visualization Features:** `thalach` (maximum heart rate achieved) and `oldpeak` (ST depression induced by exercise).

---

## Repository Structure

```text
heart-disease-neural-networks-pytorch/
├── heart_disease_perceptron_nn.ipynb   # Interactive notebook executable in Google Colab
├── requirements.txt                    # Project dependencies
├── .gitignore                          # Excludes local datasets and temporary files
└── README.md                           # Project documentation
```

---

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/chimchng/heart-disease-neural-networks-pytorch.git
   cd heart-disease-neural-networks-pytorch
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run in Google Colab:** Click the **Open in Colab** badge at the top of this page to execute the notebook interactively in the cloud.

---

## Academic Context & Acknowledgments

This project was adapted from an academic coursework assignment on Neural Network fundamentals. To ensure full reproducibility and comply with data-sharing guidelines, the original local dataset was replaced with the public **UCI Heart Disease dataset (ID = 45)** via `ucimlrepo`.




