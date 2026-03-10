# 📡 Predicción de Fuga de Clientes (Churn) - Telecom X

Este proyecto aplica técnicas de **Ciencia de Datos** y **Machine Learning** para identificar patrones de cancelación en una empresa de telecomunicaciones. El objetivo es predecir qué clientes tienen mayor probabilidad de abandonar el servicio y proponer estrategias de retención basadas en evidencia.

## 📋 Resumen del Proyecto
El análisis se centra en un dataset de 7,043 clientes, evaluando variables demográficas, tipos de servicios contratados y métricas financieras. Se implementó un flujo completo de datos que incluye:
* **Limpieza y Selección:** Eliminación de identificadores no predictivos (como IDs).
* **Ingeniería de Características:** Transformación de variables categóricas mediante *One-Hot Encoding*.
* **Balanceo de Clases:** Aplicación de técnicas de sobremuestreo para corregir el desbalanceo del 26% de Churn original.
* **Estandarización:** Normalización de variables numéricas para modelos basados en distancia.

## 🧪 Modelos Evaluados
Se compararon dos enfoques distintos para garantizar robustez en los resultados:

1. **Random Forest (Modelo Final):**
   - **Exactitud (Accuracy):** 89.52%
   - **Sensibilidad (Recall):** 94.78% (Alta capacidad para detectar fugas reales)
2. **Regresión Logística:**
   - **Exactitud:** 77.73%
   - Utilizado principalmente para la interpretación de coeficientes y dirección de impacto.

## 🔍 Hallazgos Principales
Tras analizar la **Variación Explicada** y la importancia de variables, se determinaron los siguientes factores clave:

* **Factores de Riesgo:** Clientes con menos de 6 meses de antigüedad y usuarios del servicio de Fibra Óptica.
* **Factores de Retención:** Contratos a largo plazo (2 años) y la adopción de métodos de pago automáticos.



## 🛠️ Tecnologías Utilizadas
* **Python 3.x**
* **Pandas & Numpy:** Manipulación y limpieza de datos.
* **Scikit-Learn:** Preprocesamiento y modelado predictivo.
* **Matplotlib & Seaborn:** Visualización estadística y matrices de correlación.
* **Scipy:** Análisis de distribuciones (Binomial y Normal).

## 📈 Estrategias de Negocio Propuestas
1. **Programa de Onboarding:** Atención prioritaria a clientes en sus primeros 180 días.
2. **Incentivo a la Automatización:** Campañas para migrar a clientes de pago manual hacia métodos automáticos.
3. **Conversión de Contratos:** Ofertas para mover clientes de planes mensuales a planes anuales basándose en su gasto total.

---
**Autor:** Matías Riveros  
**LinkedIn:** [matiasriveross](https://www.linkedin.com/in/matiasriveross/)  
**GitHub:** [matiasriveross](https://github.com/matata1985)