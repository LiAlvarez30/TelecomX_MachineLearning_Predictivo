
# 📞 Predicción de Cancelación de Clientes (Churn) - Telecom X

Este proyecto forma parte del desafío **Telecom X**, enfocado en la creación de un modelo de Machine Learning capaz de predecir la evasión de clientes. Se aplicaron técnicas avanzadas de preparación de datos, balanceo de clases y comparación de modelos para obtener una solución robusta.

## 📂 Origen de los Datos
El conjunto de datos utilizado en este proyecto es el **Telco Customer Churn**, originalmente proporcionado por **IBM Sample Data Sets**. Este dataset es el estándar utilizado en el desafío **Telecom X** de Alura.

* **Fuente Original (Kaggle):** [Telco Customer Churn - IBM](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
* **Enlace para carga directa (GitHub Raw):** [IBM Raw Dataset](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv)

## 🛠️ Tecnologías Utilizadas
* **Python** (Pandas, NumPy)
* **Visualización:** Matplotlib y Seaborn
* **Machine Learning:** Scikit-learn
* **Balanceo de Datos:** Imbalanced-learn (SMOTE)

## 📋 Fases del Proyecto

### 1. Preparación de los Datos
* **Limpieza:** Eliminación de identificadores irrelevantes.
* **Encoding:** Transformación de variables categóricas a numéricas (Get Dummies).
* **Escalado:** Uso de `StandardScaler` para normalizar las magnitudes de las variables.
* **Balanceo:** Aplicación de **SMOTE** para equilibrar la proporción de clientes (pasando de un 26% a un 50% de representación de la clase evasión).

### 2. Modelado y Evaluación
Se evaluaron tres algoritmos distintos para encontrar el mejor desempeño:
* **Regresión Logística:** Modelo base con gran estabilidad.
* **Árbol de Decisión:** Modelo de reglas simples (presentó ligero underfitting).
* **Random Forest:** Modelo ganador gracias a su capacidad de ensamble.

### 🏆 Resultados Finales (Modelo Campeón)
El **Random Forest** logró los mejores resultados en el conjunto de prueba:
* **Exactitud (Accuracy):** 86%
* **Recall (Clase 1):** 85%
* **F1-Score:** 86%

## 📈 Insights de Negocio
A través del análisis de **Importancia de Variables**, se identificaron los 3 factores que más impulsan la fuga de clientes:
1. **Tipo de Contrato:** Los contratos mensuales (Month-to-month) son el mayor disparador de evasión.
2. **Gasto Total:** El comportamiento de gasto acumulado es un predictor crítico.
3. **Antigüedad (Tenure):** Los clientes nuevos tienen una probabilidad significativamente mayor de cancelar el servicio.

---
*Proyecto realizado como parte de la formación en Ciencia de Datos.*
