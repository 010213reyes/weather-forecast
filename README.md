# 🌤️ Predicción de Temperatura con Machine Learning

## 📖 Descripción
Este proyecto utiliza datos históricos de la API de **Open-Meteo** para predecir la temperatura máxima del día siguiente en la Ciudad de México. Se aplican técnicas de **ciencia de datos** y **machine learning** siguiendo el proceso clásico: adquisición, análisis exploratorio (EDA), modelado y evaluación.

## 🎯 Objetivos
### General
Desarrollar un modelo de regresión que prediga la temperatura máxima del día siguiente con un error absoluto medio (MAE) inferior a 2°C.

### Específicos
1. Obtener datos meteorológicos históricos mediante la API de Open-Meteo.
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
- **API:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api)
- **Endpoint:** `https://archive-api.open-meteo.com/v1/archive`
- **Ciudad objetivo:** Ciudad de México (coordenadas: 19.4326° N, 99.1332° O)
- **Variables:** Temperatura, precipitación, radiación, evapotranspiración y viento.

## ⚙️ Metodología
1. **Adquisición de datos:** Consumo de la API de Open-Meteo.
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
└── data/ # Datos generados y modelos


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


## Ejecución

Abre los notebooks desde la carpeta raíz del proyecto y ejecútalos en orden. No se requiere una API key: Open-Meteo permite consultar este endpoint sin credenciales.