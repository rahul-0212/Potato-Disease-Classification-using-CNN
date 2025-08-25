# 🥔 Potato Disease Classification using CNN

This project uses **Convolutional Neural Networks (CNNs)** to classify diseases in potato plants from leaf images.
It supports three classes:

* **Potato\_\_\_Early\_blight**
* **Potato\_\_\_Late\_blight**
* **Potato\_\_\_healthy**

The project includes a **Flask web app** for real-time predictions — just upload a potato leaf image, and the model will predict the disease along with confidence.

---

## 📌 Features

* Deep Learning model (CNN) trained on potato leaf dataset.
* Achieved **\~99% accuracy** on test data.
* Simple **Flask-based web app** for easy usage.
* Upload any potato leaf image (`.jpg`, `.jpeg`, `.png`) and get predictions instantly.

---

## 📂 Project Structure

```
Potato-Disease-Classification-using-CNN/
│── app.py                     # Flask web application
│── model.h5                   # Trained CNN model
│── Potatoes Disease Classification Training.ipynb  # Training notebook
│── static/                    # Stores uploaded images
│── templates/
│     └── index.html            # Web interface
│── README.md                   # Project documentation
```

---

## 📊 Dataset

We used the **plant-village** from Kaggle:
🔗 [Download here](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)


Dataset includes:

* Potato\_\_\_Early\_blight
* Potato\_\_\_Late\_blight
* Potato\_\_\_healthy

---

## ⚙️ Installation & Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/Potato-Disease-Classification-using-CNN.git
   cd Potato-Disease-Classification-using-CNN
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Make sure `model.h5` is in the project root folder.

---

4. ✅ **requirements.txt** file  

```
flask
tensorflow
numpy
pandas
scikit-learn
joblib
werkzeug
```

## 🚀 Running the Flask App

Run:

```bash
python app.py
```

Open your browser at **[http://127.0.0.1:5000/](http://127.0.0.1:5000/)**

Upload a potato leaf image and view the prediction result with confidence percentage.

---

## 📈 Results

* **Test Accuracy:** \~99%
* Model evaluation metrics and confusion matrix are available in the Jupyter notebook.

---

## 🤝 Contributing

* Fork the repo
* Create a new branch (`feature-xyz`)
* Commit your changes
* Submit a pull request

---

## 📜 License

This project is licensed under the **MIT License (2025)**.

---


