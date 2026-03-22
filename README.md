
# Saliency‑Guided LIME (ImageNet‑10)

A small and simple project to understand **why a deep learning model makes a prediction** on images.

This project combines **Saliency Maps** and **LIME** with an **InceptionV3** model trained/evaluated on a subset of ImageNet (ImageNet‑10).

---

# What this project does

* Uses **InceptionV3** for image classification
* Applies **Saliency Maps** to highlight important pixels
* Uses **LIME** to explain model predictions
* Combines both ideas to get **clearer and more meaningful explanations**

The main goal is **interpretability**, not just accuracy.

---

 Why this matters

Deep learning models are often black boxes.
This project helps you:

* See *where* the model is looking in an image
* Understand *why* a class was predicted
* Build more **trustworthy AI systems**

---

# Project structure

```
├── Saliency_Guided_LIME_IMAGENET10_InceptionV3.ipynb
├── README.md
```

All experiments and explanations are inside the notebook.


# Requirements

Basic setup required:

* Python 3.x
* TensorFlow / Keras
* NumPy
* Matplotlib
* scikit‑image
* LIME

You can install missing libraries using:

```bash
pip install tensorflow numpy matplotlib scikit-image lime


# How to run

1. Open the notebook:

   ```bash
   jupyter notebook
   ```
2. Run cells step by step
3. Upload or select an image
4. View predictions and explanations

# Output you will see

* Model predicted class
* Saliency heatmap
* LIME explanation
* Combined visual explanation

These visuals make the model’s decision easier to understand.


# Learning outcome

By completing this project, you will learn:

* How CNNs focus on image regions
* How LIME explains predictions
* How to improve explanation quality using saliency guidance


# Future improvements

* Support more datasets
* Compare different CNN models
* Add Grad‑CAM explanations
* Improve visualization quality



# Author

Created for learning and experimentation in **Explainable AI (XAI)**.

Feel free to modify, improve, and use this project for educational purposes.


