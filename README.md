 Cardiovascular Disease Prediction using Explainable AI (XAI)

An Explainable AI (XAI)-based machine learning application that predicts the likelihood of cardiovascular disease using patient health parameters. The project not only provides accurate predictions but also explains the factors influencing the model’s decisions, making the results more transparent and interpretable.

⸻

📌 Features

* Predicts the risk of cardiovascular disease using a trained Machine Learning model.
* Interactive and user-friendly Streamlit web application.
* Explainable AI (XAI) integration for transparent predictions.
* Displays prediction confidence and important contributing features.
* Simple interface for entering patient health information.
* Fast and lightweight deployment.

⸻

🛠️ Tech Stack

* Programming Language: Python
* Machine Learning: Scikit-learn
* Web Framework: Streamlit
* Data Processing: Pandas, NumPy
* Visualization: Matplotlib
* Explainable AI: SHAP / LIME

⸻

📂 Project Structure
Cardiovascular-Disease-Prediction-XAI/
│
├── app.py
├── train_and_save_model.py
├── requirements.txt
├── README.md
├── LICENSE
├── .gitignore
│
├── models/
│   ├── heart_disease_model.pkl
│   ├── feature_columns.pkl
│   ├── model_metadata.pkl
│   └── X_train_scaled_sample.pkl
│
├── data/
│   └── feature_importance.csv
│
├── screenshots/
│
└── assets/

🚀 Installation

Clone the repository: git clone https://github.com/your-username/Cardiovascular-Disease-Prediction-XAI.git

📊 Input Features

The model predicts cardiovascular disease based on clinical and demographic information such as:

* Age
* Gender
* Chest Pain Type
* Resting Blood Pressure
* Cholesterol
* Fasting Blood Sugar
* Resting ECG
* Maximum Heart Rate
* Exercise-Induced Angina
* ST Depression (Oldpeak)
* Slope of ST Segment
* Number of Major Vessels
* Thalassemia

⸻

🧠 Explainable AI (XAI)

This project integrates Explainable AI techniques to make machine learning predictions easier to understand.

The explanations help users identify:

* The most influential features contributing to each prediction.
* Whether a feature increased or decreased the predicted risk.
* How different patient attributes affect the final prediction.

🎯 Future Improvements

* Support multiple machine learning models.
* Improve model accuracy through hyperparameter tuning.
* Deploy the application to the cloud.
* Add PDF report generation.
* Integrate electronic health record (EHR) support.
* Enhance visual explanations for end users.

⸻

🤝 Contributing

Contributions are welcome.

If you’d like to improve the project, feel free to fork the repository, make your changes, and submit a pull request.

⸻

📄 License

This project is licensed under the MIT License.

⸻

👩‍💻 Author

Meemansa Anand

If you found this project useful, consider giving it a ⭐ on GitHub.
