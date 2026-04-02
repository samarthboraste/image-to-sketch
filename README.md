# 🖼️ Image to Pencil Sketch Converter

A simple yet powerful Python project that converts any image into a realistic pencil sketch using computer vision techniques.

---

## 🚀 Features

* Convert images into pencil sketch style
* Fast and lightweight processing
* Uses Gaussian blur + image blending technique
* Supports any standard image format (JPG, PNG, etc.)
* Beginner-friendly and easy to extend

---

## 🧠 How It Works

This project uses a classic image processing pipeline:

1. Convert image to grayscale
2. Invert the grayscale image
3. Apply Gaussian blur
4. Invert the blurred image
5. Blend using division to create sketch effect

This combination highlights edges and creates a natural pencil drawing look.

---

## 🛠️ Tech Stack

* Python
* OpenCV (`cv2`)
* NumPy (internally used by OpenCV)
