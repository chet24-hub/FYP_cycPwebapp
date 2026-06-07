# FYP_cycPwebapp
# CycloneAI - Cyclone Trajectory Prediction System

## Overview

CycloneAI is a web-based cyclone prediction system that uses Deep Learning models to forecast cyclone trajectories and intensity in the Indian Ocean region.

The application allows users to enter cyclone parameters such as location, wind speed, pressure, and movement direction, then predicts future cyclone positions and characteristics using trained machine learning models.

## Features

* Cyclone trajectory prediction
* Wind speed forecasting
* Pressure forecasting
* Cyclone category prediction
* Interactive cyclone visualization using Windy Maps
* Historical cyclone track visualization
* Comparison of multiple Deep Learning models
* REST API integration

---

## Technologies Used

### Frontend

* React
* Vite
* Axios
* Windy API
* Leaflet

### Backend

* Django
* Django REST Framework

### Machine Learning

* TensorFlow / Keras
* LSTM
* GRU
* Transformer

### Data Processing

* Pandas
* NumPy
* Scikit-learn

---

## Dataset

The project uses the IBTrACS (International Best Track Archive for Climate Stewardship) dataset, which contains historical tropical cyclone records from multiple meteorological agencies worldwide.

The dataset includes:

* Latitude
* Longitude
* Wind Speed
* Atmospheric Pressure
* Observation Time
* Cyclone Identification Information

---

## Project Architecture

Dataset → Data Cleaning → Feature Engineering → Model Training → Django API → React Frontend

---

## Machine Learning Models

### LSTM

Long Short-Term Memory network used for sequential cyclone forecasting.

### GRU

Gated Recurrent Unit network providing faster training with fewer parameters.

### Transformer

Attention-based model capable of capturing long-range temporal dependencies and achieving the best prediction performance.

---

## Input Features

The models use the following features:

* Latitude
* Longitude
* Wind Speed
* Pressure
* Speed (km/h)
* Heading (Sin)
* Heading (Cos)
* Month (Sin)
* Month (Cos)
* Distance Travelled
* Time Difference
* Wind Rolling Mean
* Wind Rolling Standard Deviation
* Pressure Rolling Mean
* Pressure Rolling Standard Deviation

---

## Installation

### 1. Clone Repository

```bash
git clone <repository-url>
cd WebApp
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate

pip install -r requirements.txt
```

### Run Django Server

```bash
python manage.py migrate
python manage.py runserver
```

Backend runs on:

```text
http://127.0.0.1:8000
```

---

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend

npm install
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

## API Endpoints

### Predict Cyclone Trajectory

```http
POST /api/predict/trajectory/
```

### Predict Cyclone Formation

```http
POST /api/predict/formation/
```

### Retrieve Cyclone List

```http
GET /api/cyclones/
```

### Retrieve Cyclone Track

```http
GET /api/cyclones/<sid>/
```

### Get Live Conditions

```http
GET /api/cyclones/live-conditions/
```

---

## Project Objectives

* Predict cyclone movement using historical data
* Improve cyclone monitoring and forecasting
* Compare different Deep Learning architectures
* Provide an easy-to-use web interface for cyclone prediction

---

## Future Improvements

* Integration of ERA5 weather data
* Satellite image-based prediction
* Real-time cyclone tracking
* Multi-step forecasting improvements
* Mobile application support

---

## Author

Final Year Data Science Project

University of Mauritius
