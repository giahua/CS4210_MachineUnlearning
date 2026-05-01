# 🧠 Machine Unlearning Demo (PyTorch)

This project demonstrates the **fundamentals of machine unlearning** using a simple PyTorch-based neural network. It compares different strategies for making a trained model “forget” specific data points while preserving overall performance.

---

## 📌 Overview

Machine unlearning is the process of **removing the influence of specific data from a trained model** without retraining from scratch (in the ideal case).

This demo explores:

- Exact Unlearning (retraining-based)
- Approximate Unlearning (gradient-based)
- Trade-offs between **forgetting efficacy** and **model utility**

---

## 🧪 Methods Implemented

### 1. Original Model
- Trained on the full dataset (retain + forget data)
- Serves as the baseline

---

### 2. Exact Unlearning
- Retrains the model **from scratch**
- Uses only retained data (forget data removed)

**Pros:**
- Strong theoretical guarantees

**Cons:**
- Computationally expensive

---

### 3. Approximate Unlearning (Gradient-Based)
- Starts from the original model
- Uses:
  - Gradient **ascent** on forget data
  - Gradient **descent** on retain data

**Pros:**
- Faster and more efficient

**Cons:**
- May degrade overall performance

---

## 📊 Dataset

The dataset is **synthetically generated** and includes:

- Two normal classes (retain data)
- One **distinct cluster** representing the forget group

This design makes it easier to visually observe unlearning behavior.

---

## 🔄 Workflow

1. Generate synthetic dataset  
2. Train original model  
3. Split data into:
   - Retain set
   - Forget set  
4. Apply:
   - Exact unlearning  
   - Approximate unlearning  
5. Evaluate performance  
6. Visualize decision boundaries  

---

## 📈 Evaluation Metrics

The model is evaluated using:

### Forgetting Efficacy
- Accuracy on forget set (lower is better)

### Model Utility
- Accuracy on retain set (higher is better)

### Visual Analysis
- Decision boundary plots

---

## 🧠 Key Insights

- Exact unlearning preserves performance but may not fully remove learned patterns
- Approximate unlearning can strongly reduce memory of data but harms accuracy
- Demonstrates the fundamental trade-off:

> ⚖️ **Forgetting vs. Performance**

---

## 🚀 How to Run

1. Upload the notebook to Colab
2. Run all cells sequentially

