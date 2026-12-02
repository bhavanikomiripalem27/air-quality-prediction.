# Scalable Air Quality Prediction Using Big Data Analytics and Ensemble Machine Learning

## 1. Project Overview

Scalable Air Quality Prediction Using Big Data Analytics and Ensemble Machine Learning is a machine learning-based project developed to predict next-day PM2.5 (Particulate Matter 2.5) concentration using historical air quality measurements and meteorological information.

Air pollution is a major environmental concern that affects human health and the environment. Monitoring and predicting air pollution levels can help people understand pollution patterns and support better environmental decision-making.

This project integrates the Beijing Multi-Site Air Quality Dataset with NASA POWER meteorological data. The collected data is processed, cleaned, integrated and analyzed using Python, Pandas, NumPy and PySpark.

Different machine learning algorithms are trained and evaluated to identify the best-performing prediction model. The final deployed model is Gradient Boosting, selected based on the Root Mean Squared Error (RMSE) comparison.

A Flask-based web application provides an interface where users can enter environmental measurements and obtain next-day PM2.5 predictions. It also provides model performance comparison, prediction history and dashboard statistics.

## 2. Project Objectives

- To analyze historical air quality and meteorological data.
- To integrate air pollution measurements with weather information.
- To identify important factors influencing air pollution.
- To apply Big Data Analytics techniques for processing air quality data.
- To implement and compare multiple machine learning algorithms.
- To develop an ensemble learning approach using a Voting Regressor.
- To predict next-day PM2.5 concentration.
- To develop a user-friendly web application using Flask.
- To display prediction results and model performance information.
- To maintain the history of previously generated predictions.

## 3. Technologies Used

| Component | Technology |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Big Data Processing | Apache Spark (PySpark) |
| Machine Learning | Scikit-learn |
| Machine Learning Algorithms | Random Forest, Decision Tree, SVR, XGBoost, Gradient Boosting |
| Ensemble Learning | Voting Regressor |
| Data Visualization | Matplotlib, Seaborn |
| Web Framework | Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| Model Storage | Joblib |
| Development Environment | Google Colab |
| Deployment Platform | Render |
| Version Control | Git and GitHub |

## 4. Machine Learning Algorithms

The following machine learning algorithms were implemented and evaluated for next-day PM2.5 prediction:

1. **Random Forest Regressor:** Uses multiple decision trees to generate predictions and improve prediction performance.
2. **Decision Tree Regressor:** Predicts PM2.5 values using decision-making rules based on input features.
3. **Support Vector Regression (SVR):** Applies Support Vector Machine techniques for regression-based prediction.
4. **XGBoost Regressor:** Uses gradient boosting techniques to improve prediction performance.
5. **Gradient Boosting Regressor:** Builds an ensemble of decision trees sequentially to reduce prediction errors.
6. **Voting Regressor:** Combines predictions from multiple regression models to generate an ensemble prediction.

### Final Selected Model

The Gradient Boosting Regressor was selected as the final deployed model based on the model comparison results.

**Deployment Model Details:**

- Algorithm: Gradient Boosting Regressor
- Prediction Target: Next-day PM2.5
- Number of Input Features: 15
- Evaluation Metrics: MAE, MSE, RMSE and R² Score
- Model Selection Method: Comparison based on RMSE

### Model Performance Comparison

The following results are taken from the project's saved model comparison file.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Gradient Boosting | 31.737 | 47.609 | 0.537 |
| Random Forest | 31.862 | 48.269 | 0.524 |
| XGBoost | 32.198 | 49.170 | 0.506 |
| Voting Ensemble | 32.361 | 50.275 | 0.484 |
| SVR | 32.089 | 52.859 | 0.429 |
| Decision Tree | 43.687 | 71.195 | -0.036 |

*Note: The values are rounded to three decimal places. Lower MAE and RMSE values indicate smaller prediction errors. A higher R² score indicates a better fit to the test data.*

## 5. Datasets Used

This project uses two main datasets.

### 1. Beijing Multi-Site Air Quality Dataset

The Beijing Multi-Site Air Quality Dataset contains air pollution measurements collected from 12 monitoring stations in Beijing, China.

**Dataset Details:**

- Dataset Name: Beijing Multi-Site Air Quality Dataset
- Data Format: CSV
- Monitoring Stations: 12
- Time Period: 1 March 2013 to 28 February 2017
- Records: 35,064 hourly records per monitoring station
- Total Records Across Stations: 420,768

**Important Attributes:**

- PM2.5
- PM10
- SO2
- NO2
- CO
- O3
- Temperature (TEMP)
- Pressure (PRES)
- Dew Point (DEWP)
- Rainfall (RAIN)
- Wind Speed (WSPM)
- Wind Direction (wd)

**Dataset Source:**

https://archive.ics.uci.edu/ml/machine-learning-databases/00501/PRSA2017_Data_20130301-20170228.zip

### 2. NASA POWER Meteorological Dataset

NASA POWER data provides meteorological information used to improve the analysis of air quality patterns.

**Dataset Details:**

- Dataset Name: NASA POWER Weather Dataset
- File Name: NASA_POWER_Weather_Data.csv
- Data Format: CSV
- Time Period: 1 March 2013 to 28 February 2017
- Total Records: 1,461 daily records

**Important Attributes:**

- T2M – Temperature at 2 Meters
- RH2M – Relative Humidity at 2 Meters
- WS10M – Wind Speed at 10 Meters
- PRECTOTCORR – Corrected Precipitation

These datasets are integrated using matching dates to create a combined dataset for machine learning model development.

**NASA POWER Data Source:**

https://power.larc.nasa.gov/

## 6. Features Used for Prediction

The project uses 15 input features to predict next-day PM2.5 concentration.

**Air Quality and Meteorological Features:**

1. PM25
2. PM10
3. SO2
4. NO2
5. CO
6. O3
7. TEMP
8. PRES
9. DEWP
10. RAIN
11. WSPM
12. NASA_Temperature
13. NASA_Humidity
14. NASA_Wind_Speed
15. NASA_Rainfall

**Prediction Target:**

Target_PM25 – Next-day PM2.5 concentration.

The hourly air quality measurements are aggregated into daily averages. The resulting daily dataset is combined with NASA POWER weather data. The next day's PM2.5 value is created as the prediction target.

## 7. System Modules

### 1. Data Collection Module
Collects air quality data from the Beijing Multi-Site Air Quality Dataset and meteorological data from NASA POWER.

### 2. Data Preprocessing Module
Handles missing values, invalid measurements, data cleaning, date conversion and preparation of the datasets.

### 3. Data Integration Module
Combines air quality measurements and NASA POWER weather information using matching dates.

### 4. Big Data Processing Module
Uses PySpark to create a Spark session, process the air quality records and examine station-wise record counts.

### 5. Feature Selection and Target Creation Module
Selects 15 input features and creates the next-day PM2.5 prediction target.

### 6. Machine Learning Model Training Module
Trains and evaluates Random Forest, Decision Tree, SVR, XGBoost and Gradient Boosting models.

### 7. Ensemble Learning Module
Implements a Voting Regressor by combining predictions from multiple regression algorithms and compares its performance with individual models.

### 8. Prediction Module
Uses the selected trained model to predict next-day PM2.5 concentration from user-provided environmental measurements.

### 9. Web Application Module
Provides a Flask-based interface for entering input values and viewing prediction results.

### 10. Dashboard and History Module
Displays model comparison results, selected model, total predictions and the latest prediction history.

## 8. Project Folder Structure

The following structure represents the deployed GitHub application source code:

```text
air-quality-prediction/
│
├── README.md
├── LICENSE
├── app.py
├── requirements.txt
│
├── best_air_quality_model.pkl
├── model_features.pkl
├── model_comparison.csv
├── model_info.json
├── predictions.db
│
├── templates/
│   └── index.html
│
└── static/
    ├── style.css
    └── script.js
```

### Dataset Folder Structure

The separately provided dataset folder contains:

```text
Datasets/
│
├── Beijing_Air_Quality_Dataset/
│   ├── PRSA2017_Data.zip
│   │
│   └── PRSA_Data_20130301-20170228/
│       ├── PRSA_Data_Aotizhongxin_20130301-20170228.csv
│       ├── PRSA_Data_Changping_20130301-20170228.csv
│       ├── PRSA_Data_Dingling_20130301-20170228.csv
│       ├── PRSA_Data_Dongsi_20130301-20170228.csv
│       ├── PRSA_Data_Guanyuan_20130301-20170228.csv
│       ├── PRSA_Data_Gucheng_20130301-20170228.csv
│       ├── PRSA_Data_Huairou_20130301-20170228.csv
│       ├── PRSA_Data_Nongzhanguan_20130301-20170228.csv
│       ├── PRSA_Data_Shunyi_20130301-20170228.csv
│       ├── PRSA_Data_Tiantan_20130301-20170228.csv
│       ├── PRSA_Data_Wanliu_20130301-20170228.csv
│       └── PRSA_Data_Wanshouxigong_20130301-20170228.csv
│
└── NASA_POWER_Dataset/
    └── NASA_POWER_Weather_Data.csv
```

## 9. Software Requirements

The following software and libraries are required to execute the project.

### Software Requirements

- Python 3
- Google Colab or a Python-supported development environment
- Visual Studio Code or any Python-supported IDE
- Web browser
- Git
- Internet connection for downloading datasets and accessing NASA POWER services

### Python Libraries

| Library | Purpose |
|---|---|
| Flask | Web application development |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Scikit-learn | Machine learning algorithms |
| XGBoost | Gradient boosting algorithm |
| PySpark | Big data processing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Joblib | Saving and loading trained models |
| Requests | Accessing NASA POWER API |

### Deployment Requirements

The deployed Flask application uses the following requirements:

```text
Flask==3.1.3
gunicorn
pandas==2.2.3
numpy==2.4.6
scikit-learn==1.6.1
joblib==1.6.0
```

## 10. Installation and Execution Instructions

Follow the steps below to run the Flask-based web application locally.

### Step 1: Clone the GitHub Repository

Open a terminal and execute:

```bash
git clone https://github.com/bhavanikomiripalem27/air-quality-prediction.git
```

### Step 2: Navigate to the Project Folder

```bash
cd air-quality-prediction
```

### Step 3: Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the virtual environment.

For Windows:

```bash
venv\Scripts\activate
```

### Step 4: Install Required Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Flask Application

```bash
python app.py
```

### Step 6: Open the Application

Open a web browser and enter:

```text
http://127.0.0.1:5000/
```

The Air Quality Prediction System home page will appear.

Enter the required environmental measurements and click the prediction button to obtain the next-day PM2.5 prediction.

**Note:** The GitHub application repository contains the trained model and web application files. The original datasets and complete model-training workflow are provided separately through the project dataset folder and Google Colab notebook.

## 11. Expected Output

The system accepts 15 environmental input measurements and generates a prediction of next-day PM2.5 concentration.

### 1. Air Quality Prediction

The application predicts the next-day PM2.5 concentration using the trained Gradient Boosting model.

The prediction result is displayed in:

µg/m³ (micrograms per cubic metre).

### 2. Model Performance Dashboard

The dashboard displays:

- Selected machine learning model.
- Model comparison results.
- MAE values.
- MSE values.
- RMSE values.
- R² scores.

### 3. Prediction History

The application stores generated predictions in an SQLite database and displays the latest 10 prediction records.

### 4. Prediction Statistics

The dashboard displays the total number of predictions generated by the application.

## 12. GitHub Repository

**GitHub Repository:**

https://github.com/bhavanikomiripalem27/air-quality-prediction

The GitHub repository contains the Flask application source code, trained machine learning model, model feature information, model comparison results, frontend files and required dependencies.

## 13. Live Project Deployment

**Deployment Platform:** Render

**Live Application:**

https://air-quality-prediction-ejvc.onrender.com/

The application is deployed using Render and can be accessed through the above link.

Users can enter environmental measurements and view the predicted next-day PM2.5 concentration through the web interface.

## 14. Future Enhancements

- Integrate additional air quality datasets from different geographical locations.
- Improve prediction accuracy using advanced machine learning and deep learning algorithms.
- Integrate real-time air quality monitoring data.
- Expand the system to predict multiple air pollutants.
- Develop an interactive geographical air quality monitoring dashboard.
- Improve scalability by processing larger datasets using distributed computing.
- Integrate real-time weather information for improved prediction.
- Develop mobile application support for easier accessibility.

## 15. Conclusion

Scalable Air Quality Prediction Using Big Data Analytics and Ensemble Machine Learning is a machine learning-based project developed to predict next-day PM2.5 concentration using historical air quality and meteorological information.

The project integrates the Beijing Multi-Site Air Quality Dataset with NASA POWER weather data and applies data preprocessing, data integration and Big Data Analytics techniques using Python and PySpark.

Different machine learning algorithms, including Random Forest, Decision Tree, SVR, XGBoost and Gradient Boosting, are implemented and evaluated. A Voting Regressor is also developed to examine ensemble learning performance. Based on the saved model comparison results, Gradient Boosting is selected as the final deployed prediction model.

The Flask-based web application provides an easy-to-use interface for generating PM2.5 predictions, viewing model performance and maintaining prediction history.

This project demonstrates the practical application of Big Data Analytics, Machine Learning and web technologies in environmental data analysis and air quality prediction.

## 16. Student Details

**Project Title:** Scalable Air Quality Prediction Using Big Data Analytics and Ensemble Machine Learning

**Student Name:** KOMIRIPALEM DURGA BHAVANI

**Register Number:** Y26MC20037

**Course:** Master of Computer Applications (MCA)

**Project Guide:** Dr. U. SURYA KAMESWARI

**Department:** DEPARTMENT OF COMPUTER SCIENCE AND ENGINEERING

**College Name:** UNIVERSITY COLLEGE OF SCIENCES, ANU

**Academic Year:** 2026–2027



---

## License

This project is licensed under the MIT License. Refer to the LICENSE file in the repository for more information.
