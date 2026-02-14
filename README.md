#  Animals classifier

This project focuses on animals classification problem using Animals-10 dataset. The dataset contain 10 classes (10 type of animals), and
totally 26.2k images. It explores various convolutional neural network architectures, from simple CNN to deeper and more efficient models.


---


## 📌 Objectives


- Build a baseline CNN for animal classifier
- Compare performance of multiple deep learning models
- Understand how different architectures impact to results


---


## 🧠 Models Implemented


| Model            | Accuracy | Parameters | Notes                      |
|------------------|----------|------------|----------------------------|
| Simple CNN       | 79.5%    | ~13M       | Baseline model             |
| ResNet-34        | 96.4%    | ~21M       | Deeper network with skip connections  |
| ResNet-50        | 96.3%    | ~8M        | More optimized residual blocks  |
| MobileNetV2      | 96.0%    | ~2M        | Lightweight and efficient             |
| InceptionV1      | 98.7%    | ~11M       | Deep network with multi-scale filters |


---


## 🧰 Tools & Libraries


- Python, Tensorflow 2.18
- Keras (for API usage)
- Numpy, Pandas, Matplotlib
- Google Colab (for GPU training)


---


## 📊 Results

- From among these networks, the best result was obtained ~98.7% accuracy with Google InceptionV1.
- Lightweight models like **MobileNetV2** also performed well with fewer parameters, making them ideal for deployment on resource-constrained devices.


---



## Dataset

- Dataset: [Animals-10](https://www.kaggle.com/datasets/alessiocorrado99/animals10) (Kaggle)


---


## 📌 Conclusion


This project demonstrates effectiveness of modern CNN architectures for multi-class image classification problems. It shows the trade-offs between performance, complexity and efficiency.
