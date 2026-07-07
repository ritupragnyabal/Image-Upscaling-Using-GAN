# 🖼️ Image Upscaling with Generative Adversarial Networks

## 📌 Overview

This project implements a **Generative Adversarial Network (GAN)** using **PyTorch** to enhance the resolution of low-quality images. The model is trained to generate high-resolution images from low-resolution inputs while preserving fine details, textures, and overall visual quality.

The Generator learns to reconstruct detailed high-resolution images, while the Discriminator learns to distinguish between real and generated high-resolution images. Through adversarial training, the Generator progressively improves its ability to produce visually realistic upscaled images.

---

## 🚀 Features

* Image upscaling using GAN
* Implemented completely in PyTorch
* Deep learning-based super-resolution
* Generator and Discriminator architectures
* Model checkpoint saving
* Output image generation
* Training visualization

---

## 🛠️ Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* OpenCV
* Pillow (PIL)
* Matplotlib
* Kaggle Notebook

---

## 📂 Dataset

This project uses a custom dataset consisting of paired low-resolution and high-resolution images for training the GAN model.

The dataset is loaded into the Kaggle Notebook environment and preprocessed before training.

---

## 🧠 Model Architecture

### Generator

* Accepts low-resolution images as input
* Deep Convolutional Layers
* Residual Learning for feature extraction
* Upsampling Layers
* Generates high-resolution images

### Discriminator

* Convolutional Neural Network (CNN)
* Batch Normalization
* LeakyReLU Activation
* Binary Classification (Real vs Generated)

---

## ⚙️ Training Configuration

| Parameter | Value |
|-----------|-------|
| Framework | PyTorch |
| Optimizer | Adam |
| Loss Function | Adversarial Loss |
| Epochs | 20 |
| Device | Kaggle GPU |
| Image Format | JPG |

> **Note:** The training parameters can be modified depending on the dataset and hardware configuration.

---

## 📁 Project Structure

```
GAN-Image-Upscaling/
│
├── images/
├── outputs/
│   └── generator_epoch_20.png
├── image-upscaling-using-gan.ipynb
├── README.md
└── requirements.txt
```

---

## 🖼️ Generated Results

The trained GAN successfully reconstructs higher-resolution images from low-resolution inputs while preserving image details and textures.

Example output:

```
Low Resolution Image
          ↓
      GAN Model
          ↓
High Resolution Image
```

Generated sample images are available inside the **outputs/** directory.

---

## ▶️ How to Run

1. Clone this repository.

```bash
git clone https://github.com/YOUR_USERNAME/GAN-Image-Upscaling.git
```

2. Navigate to the project directory.

```bash
cd GAN-Image-Upscaling
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the notebook in Kaggle, Google Colab, or Jupyter Notebook.

5. Run all the cells.

6. Train the GAN model and generate high-resolution images.

---

## 📈 Future Improvements

* Train on larger and more diverse datasets
* Improve image quality using ESRGAN architecture
* Support multiple upscaling factors (2×, 4×, 8×)
* Reduce training time with optimized architectures
* Deploy as a web application using Streamlit

---

## 👩‍💻 Author

**Ritupragnya Bal**

---

## ⭐ Acknowledgements

* PyTorch
* Kaggle
* Torchvision
* OpenCV
* Open Source Deep Learning Community