# 🖼️ Pix2Pix Image-to-Image Translation with cGAN

## 📌 Introduction
This project demonstrates **Image-to-Image Translation** using a **Conditional Generative Adversarial Network (cGAN)**, specifically the **Pix2Pix model**.  
The dataset provided contains paired images, where the model learns to translate input images into their corresponding realistic outputs.  
The primary objective is to train a deep learning model that can successfully generate **high-quality, photorealistic images** from structured input images.  

---

## 📂 Dataset Overview
- **Dataset**: Custom paired dataset (uploaded by user)  
- **Content**: Input-Output image pairs  
- **Image Format**: Composite structure with input on one side and target on the other  
- **Size**: Multiple samples for training, validation, and testing  
- **Classes**: Learns the mapping between two image domains (structured → realistic)  

---

## 🎯 Objective
The main goal of this project is to:
- Train a **Pix2Pix cGAN model** for paired image-to-image translation.  
- Generate **realistic target images** that preserve textures, lighting, and fine details.  
- Demonstrate the effectiveness of **adversarial + reconstruction losses** in producing sharp and detailed outputs.  

---

## 🏗️ Models & Architectures Used
### 🔹 Generator (U-Net)
- Encoder-decoder network with **skip connections**  
- Skip connections help preserve low-level features like edges and structure  
- Produces high-quality and consistent image outputs  

### 🔹 Discriminator (PatchGAN)
- Convolutional classifier that evaluates **N×N image patches**  
- Ensures sharp details across the entire image  
- Encourages the generator to avoid producing blurry outputs  

### 🔹 Conditional GAN (cGAN)
- Both **generator and discriminator** are conditioned on the input image  
- Improves alignment between generated output and ground truth target  

---

## 🔄 Project Workflow
### ✅ Step 1: Data Loading & Exploration
- Loaded paired dataset from the uploaded files  
- Split composite images into **input** and **target** halves  

### ✅ Step 2: Data Preprocessing
- Resized and normalized images  
- Applied random flips and crops for data augmentation  
- Pixel normalization to `[-1, 1]`  

### ✅ Step 3: Model Training
- Trained generator and discriminator in adversarial setup  
- Loss Function = **Adversarial Loss (GAN)** + **L1 Loss**  
- The adversarial component makes images realistic, while L1 preserves structural accuracy  

### ✅ Step 4: Evaluation
- Generated images on unseen test inputs  
- Compared **Input | Generated | Ground Truth** images  
- Outputs showed realistic textures and fine details  

---

## 📝 Conclusion
- The **Pix2Pix cGAN** model effectively learns mappings between paired image domains  
- **U-Net Generator** preserved structure with skip connections  
- **PatchGAN Discriminator** ensured sharp details and high-frequency realism  
- Combined **Adversarial + L1 Loss** balanced realism and structural similarity  

---

## 📖 Acknowledgments
- **Original Paper**: [Image-to-Image Translation with Conditional Adversarial Networks](https://arxiv.org/abs/1611.07004) by Isola, Zhu, Zhou, and Efros  
- **Framework**: PyTorch / TensorFlow  
- **Dataset**: Custom paired dataset uploaded by the user  

---
