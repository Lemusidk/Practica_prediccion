# 📦 Predicción de Tasa de Defectos en Manufactura

Este proyecto implementa un modelo de Machine Learning para predecir el porcentaje de defectos en la producción de empaques. El objetivo es transformar datos operativos en **decisiones preventivas** que reduzcan el desperdicio y optimicen la calidad.
---

## 🏭 Contexto
En la industria manufacturera, la calidad del producto es un factor crítico que impacta directamente en costos, eficiencia y satisfacción del cliente.

El análisis de estos datos permite entender patrones y reducir la variabilidad en la producción.

---

## 🎯 Impacto y Objetivos
* **Reducción de Costos:** Identificación de variables críticas (velocidad, humedad, sellado) para minimizar desperdicio.
* **Prevención:** Implementación de un sistema de alerta temprana basado en predicciones de fallas.
* **Optimización:** Definición de rangos operativos ideales mediante el análisis de variables de proceso.

---

## 🛠️ Stack Técnico
| Categoría | Herramientas |
| :--- | :--- |
| **Lenguaje** | Python |
| **Procesamiento** | Pandas, NumPy |
| **Visualización** | Matplotlib, Seaborn |
| **Modelado** | Scikit-learn (Random Forest) |

---

## 🔄 Pipeline del Proyecto

### 1. Preparación y Limpieza
Limpieza de nulos, eliminación de duplicados y tratamiento de **outliers** (IQR/Winsorización) para asegurar la integridad del modelo.

### 2. Análisis (EDA) y Feature Engineering
Estudio de correlaciones y distribuciones. Aplicación de escalado y normalización para preparar las variables de entrada.

### 3. Modelado y Evaluación
Implementación de **Random Forest Regressor** evaluado bajo las métricas:
* **MAE / RMSE:** Para medir el error medio de la tasa de defectos.
* **R² Score:** Para determinar la variabilidad explicada por el modelo.

---

## 📈 Resultados y Próximos Pasos
* ✅ **Insights:** Determinación de los factores que más influyen en la calidad del empaque.
* 🚀 **Mejoras:** Implementación de modelos de Gradient Boosting (XGBoost/LightGBM) y despliegue en dashboards de Power BI.

---

## 📁 Recursos
* **Dataset:** [FabricanteFlex Packaging (Kaggle)](https://www.kaggle.com/datasets/linanataliamoreno/fabricanteflex-packaging/data)

