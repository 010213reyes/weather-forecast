# 🌤️ Predicción de Temperatura con Machine Learning

## 📖 Descripción
Este proyecto utiliza datos históricos y actuales de la API de **OpenWeatherMap** para predecir la temperatura máxima del día siguiente en una ciudad específica (Ciudad de México). Se aplican técnicas de **ciencia de datos** y **machine learning** siguiendo el proceso clásico: desde la adquisición de datos, pasando por el análisis exploratorio (EDA), hasta el modelado y la evaluación.

## 🎯 Objetivos
### General
Desarrollar un modelo de regresión que prediga la temperatura máxima del día siguiente con un error absoluto medio (MAE) inferior a 2°C.

### Específicos
1. Obtener datos meteorológicos históricos mediante la API de OpenWeatherMap.
2. Realizar un análisis exploratorio de los datos (EDA) para identificar patrones y relaciones.
3. Entrenar y comparar tres algoritmos de regresión:
   - **Regresión Lineal** (baseline)
   - **Random Forest Regressor**
   - **XGBoost Regressor**
4. Evaluar los modelos con métricas: MAE, RMSE, R².
5. Extraer conclusiones y generar un informe final.

## 🧪 Hipótesis
- **H0 (Hipótesis nula):** Las variables meteorológicas históricas (temperatura, humedad, presión, etc.) no tienen una relación significativa con la temperatura del día siguiente; el modelo no supera a un predictor ingenuo (por ejemplo, usar la temperatura del día anterior).
- **H1 (Hipótesis alternativa):** Existe una relación significativa; al menos un modelo puede predecir la temperatura del día siguiente con un MAE < 2°C.

## 📊 Fuente de datos
- **API:** [OpenWeatherMap](https://openweathermap.org/api) (plan gratuito)
- **Endpoint:** `https://api.openweathermap.org/data/2.5/forecast`
- **Ciudad objetivo:** Ciudad de México (coordenadas: 19.4326° N, 99.1332° O)
- **Variables:** Temperatura, humedad, presión, velocidad del viento, nubosidad, etc.

## ⚙️ Metodología
1. **Adquisición de datos:** Consumo de la API de OpenWeatherMap.
2. **Preparación de datos:** Limpieza, manejo de valores atípicos, creación de variables derivadas (medias móviles, día de la semana, etc.).
3. **Análisis exploratorio:** Visualización de tendencias, estacionalidad, correlaciones.
4. **Modelado:** Entrenamiento con validación cruzada y ajuste de hiperparámetros.
5. **Evaluación:** Comparación de métricas y selección del mejor modelo.

## 📁 Estructura del proyecto

weather-forecast/
├── README.md
├── requirements.txt
├── notebooks/
│ ├── 01_Data_Acquisition_and_EDA.ipynb
│ ├── 02_Modeling_and_Evaluation.ipynb
│ └── 03_Results_and_Conclusions.ipynb
├── data/ # Datos guardados (no subidos a GitHub)
└── src/ # Código auxiliar 


## 🔧 Instalación y uso
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/010213reyes/weather-forecast.git
   cd weather-forecast

## Crear y activar un entorno virtual:
   python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows

pip install -r requirements.txt


echo "OPENWEATHER_API_KEY=tu_api_key" > .env



---

## 5. Crear el archivo requirements.txt

Crea el archivo `requirements.txt` con las siguientes dependencias:

```txt
pandas==2.2.3
numpy==1.26.4
matplotlib==3.10.0
seaborn==0.13.2
scikit-learn==1.6.1
xgboost==2.1.0
jupyter==1.0.0
requests==2.32.0
python-dotenv==1.0.1
openpyxl==3.1.5
joblib==1.4.2