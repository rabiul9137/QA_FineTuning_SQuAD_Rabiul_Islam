# Fine-Tuning BERT for Question Answering on SQuAD

## 📌 Project Overview
This repository contains a complete implementation for fine-tuning a **BERT-base-uncased** model on the **Stanford Question Answering Dataset (SQuAD v1.1)**. The model is trained to perform extractive question answering, where it identifies the exact span of text within a given context that answers a specific question.

## 🚀 Key Features
- **Fine-tuning BERT** for QA tasks using the Hugging Face `Trainer` API.
- **Comprehensive Preprocessing:** Handles tokenization, answer span alignment, and context truncation with overflow.
- **Evaluation Metrics:** Computes **Exact Match (EM)** and **F1 Score** using the official SQuAD evaluation script.
- **Custom Testing:** Includes functions to test the fine-tuned model on user-provided questions and contexts.
- **End-to-End Colab Workflow:** Entire code runs seamlessly in Google Colab with GPU support.

## 📊 Results (on SQuAD v1.1 Validation Set)
| Metric | Score |
|--------|-------|
| **Exact Match (EM)** | XX.XX% |
| **F1 Score** | XX.XX% |

*(আপনার প্রশিক্ষণের পর এই মানগুলি আপডেট করুন)*

## 🛠️ Technologies Used
- **Python 3.10+**
- **PyTorch** (Deep Learning Framework)
- **Hugging Face Transformers** (Pre-trained Models & Tokenizers)
- **Hugging Face Datasets** (SQuAD Loading)
- **Evaluate** (Metric Computation)
- **Google Colab** (Development Environment)

## 📂 Dataset
- **Name:** Stanford Question Answering Dataset (SQuAD) v1.1
- **Description:** A popular reading comprehension dataset consisting of questions posed on a set of Wikipedia articles.
- **Loading:** The dataset is loaded directly using the `datasets` library.

## 📝 How to Run the Notebook
1. Open the `.ipynb` notebook in **Google Colab**.
2. Ensure the runtime is set to **GPU** (Runtime > Change runtime type > GPU).
3. Run all cells sequentially (**Runtime > Run all**).
4. The notebook will:
   - Install dependencies.
   - Load and preprocess the SQuAD dataset.
   - Fine-tune BERT (2 epochs).
   - Evaluate on the validation set.
   - Test on custom examples.

## 🧪 Custom Testing Examples
After fine-tuning, the model can be tested with custom inputs:
```python
question = "Who developed the theory of relativity?"
context = "Albert Einstein developed the theory of relativity in the early 20th century."
# Output: "Albert Einstein"
