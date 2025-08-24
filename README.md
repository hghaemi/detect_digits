# Handwritten Digit Classification 🔢

This project applies multiple **machine learning models** to the Handwritten Digits dataset (from `sklearn.datasets`) and compares their performance using **Accuracy, Precision, and Recall**.
The models included are:

* Random Forest (RF)
* Support Vector Machine (SVM)
* Artificial Neural Network (ANN with MLPClassifier)
* K-Nearest Neighbors (KNN)

The results are visualized using bar plots for each metric.

---

## 📊 Dataset

The dataset is included in **scikit-learn**:

* **Features**: 64 (8x8 image pixels, flattened).
* **Target**: Multi-class classification (Digits 0 through 9).
* **Samples**: 1,797 handwritten digit images.

Reference: [Digits Dataset](https://scikit-learn.org/stable/datasets/toy_dataset.html#optical-recognition-of-handwritten-digits-dataset)

---

## ⚙️ Installation

Clone this repository:

```bash
git clone https://github.com/hghaemi/detect_digits.git
cd detect_digits
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate   # Linux / Mac
.venv\Scripts\activate      # Windows
```

Install requirements:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the notebook:

```bash
jupyter notebook detect_digits.ipynb
```

The notebook will:

1. Load the Digits dataset.
2. Split into train/test sets.
3. Train multiple classifiers.
4. Print performance metrics (Accuracy, Precision, Recall).
5. Generate bar plots to compare models.

---

## 📈 Results

The notebook outputs bar charts comparing:

* **Training Accuracy**
* **Testing Accuracy**
* **Precision**
* **Recall**

Example (may vary depending on hyperparameters):

| Model         | Accuracy (Test) | Precision | Recall |
| ------------- | --------------- | --------- | ------ |
| Random Forest | 97%             | 97%       | 97%    |
| SVM           | 98%             | 98%       | 98%    |
| ANN           | 96%             | 96%       | 96%    |
| KNN           | 95%             | 95%       | 95%    |

---

## 📦 Requirements

See [requirements.txt](requirements.txt).

---

## 🧑‍💻 Author

* Hossein ([@hghaemi](https://github.com/hghaemi/))

---

## 📜 License

This project is licensed under the MIT License.
