# 🚗 **Enhanced VGG-16 for Accurate Vehicle Detection**

This repository contains a complete end-to-end project for **vehicle detection** using an **enhanced VGG-16 deep learning model**.  
It includes Jupyter notebooks, dataset preparation scripts, training pipelines, evaluation, and **Grad-CAM visualizations** for explainability.

---

## 📌 **Project Overview**

This project improves the classical **VGG-16 architecture** to achieve better accuracy on a custom dataset of vehicle and non-vehicle images.

The dataset is created from extracted video frames and contains:

- `with_vehicles/`  
- `without_vehicles/`  

The project also provides:

- Dataset splitting & balancing  
- Custom CNN baseline  
- Grad-CAM heatmaps  
- Easy-to-run notebook workflow  

---

## ⭐ **Key Features**

- ✔ Custom **Enhanced VGG-16** architecture  
- ✔ Small **sample dataset** included  
- ✔ Notebook-based modular workflow  
- ✔ Dataset balancing and splitting  
- ✔ Grad-CAM heatmaps for explainability  
- ✔ Custom CNN model for comparison  
- ✔ End-to-end training and evaluation  

---

## 📂 **Project Structure**

```

Enhanced-VGG-16-for-Accurate-Vehicle-Detection/
│
├── balancing_dataset.ipynb
├── custom_CNN.ipynb
├── Enhanced VGG-16.ipynb
├── frames_split.ipynb
├── Grad-cam_image_generation.ipynb
├── VGG-16.ipynb
│
├── dataset/
│   ├── README.md
│   ├── with_vehicles/
│   └── without_vehicles/
│
├── README.md
├── requirements.txt            
├── LICENSE                     
├── project_info.json              
└── .gitignore  
````

---

## 🚀 **How to Run the Project**

### **1️⃣ Install dependencies**
```bash
pip install -r requirements.txt
````

### **2️⃣ Launch Jupyter Notebook**

```bash
jupyter notebook
```

### **3️⃣ Run the notebooks in this order**

1. `frames_split.ipynb`
2. `balancing_dataset.ipynb`
3. `VGG-16.ipynb`
4. `Enhanced VGG-16.ipynb`
5. `custom_CNN.ipynb`
6. `Grad-cam_image_generation.ipynb`

---

## 🔍 **Model Explainability — Grad-CAM**

Grad-CAM visualizations help identify **where the model is looking** when detecting vehicles.

This notebook generates:

* 🔥 Heatmaps
* 🖼 Overlayed images
* 📊 Side-by-side comparisons

---

## 📊 **Results (Summary)**

* 🚀 Higher accuracy than standard VGG-16
* 📈 Better generalization to unseen frames
* 🎯 More interpretable predictions via Grad-CAM

---

## 📜 **License**

This project is **private**.
Contact the owner for usage permissions.

---

