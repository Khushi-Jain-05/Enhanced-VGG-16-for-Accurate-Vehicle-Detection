Enhanced VGG-16 for Accurate Vehicle Detection

This repository contains a complete end-to-end project for vehicle detection using an enhanced VGG-16 architecture. It includes Jupyter notebooks, dataset handling scripts, model training, evaluation, and Grad-CAM visualizations.


📌 Project Overview

This project focuses on improving vehicle detection accuracy by modifying the traditional VGG-16 architecture and training it on custom vehicle/non-vehicle frames extracted from video data.


Key Features

Custom Enhanced VGG-16 architecture

Sample dataset:

  with_vehicles/
  
  without_vehicles/

Dataset splitting & balancing scripts

Custom CNN baseline model

Grad-CAM heatmaps for explainability

Notebook-based experimentation

Easy-to-understand modular workflow


📂 Project Structure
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

│   ├── with_vehicles/

│   └── without_vehicles/

│

├── README.md

└── requirements.txt


🚀 How to Run
Install dependencies
pip install -r requirements.txt

Open Jupyter Notebook
jupyter notebook


Run notebooks in this order:

frames_split.ipynb

balancing_dataset.ipynb

VGG-16.ipynb

Enhanced VGG-16.ipynb

custom_CNN.ipynb

Grad-cam_image_generation.ipynb


🔍 Model Explainability — Grad-CAM

Grad-CAM visualizations highlight important vehicle regions detected by the network.
The notebook generates:

Heatmaps

Overlayed images

Side-by-side comparisons


📊 Results

Improved accuracy over standard VGG-16

Better generalization on unseen frames

Clear interpretability using Grad-CAM

(You can insert accuracy graphs later.)

📜 License

This project is private. Contact the owner for usage permission.
