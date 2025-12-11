# Cat vs Dog Classification — VGG16 Transfer Learning

A deep-learning project that uses VGG16 transfer learning to classify images of cats and dogs.

---

## 🐶🐱 What This Project Does

* Loads the Dogs vs Cats training dataset
* Prepares image data and labels
* Uses VGG16 (pretrained on ImageNet) as a feature extractor
* Builds a custom classifier on top
* Trains and evaluates a binary image classification model

---

## 📁 Files

* `cat-dog-vg16.ipynb` — full notebook
* `dogs-vs-cats/` — image dataset (expected structure: `/train/train`)

---

## 🔧 Requirements

```bash
pip install tensorflow keras numpy pandas
```

You also need a GPU runtime for faster training.

---

## ▶️ How to Run

```bash
jupyter notebook "cat-dog-vg16.ipynb"
```

Make sure your dataset folder has this structure:

```
dogs-vs-cats/
   └── train/
         └── train/
               ├── cat001.jpg
               ├── dog001.jpg
               └── ...
```

---

## 📊 Summary

This notebook demonstrates:

* Transfer learning with VGG16
* Image preprocessing
* Feature extraction
* Binary classification (Cat vs Dog)

Great for learning CNNs and transfer learning basics.

---
