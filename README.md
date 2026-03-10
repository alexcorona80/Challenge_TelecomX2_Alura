Predicción de Cancelación de Clientes (Churn) - Telecom X LATAM 🚀

Este proyecto forma parte del Challenge TelecomX LATAM (Grupo G9) y se enfoca en el desarrollo de modelos predictivos de Machine Learning para identificar qué clientes tienen una mayor probabilidad de cancelar sus servicios de telecomunicaciones.
📌 Objetivo del Proyecto

La misión principal es construir un pipeline robusto de análisis y modelado de datos que permita a la empresa anticiparse a la pérdida de clientes. Los objetivos específicos incluyen:

    Tratamiento de Datos: Limpieza, codificación y normalización de variables.

    Análisis Exploratorio (EDA): Identificación de correlaciones y factores clave que influyen en la cancelación.

    Modelado Predictivo: Entrenamiento y evaluación de algoritmos de clasificación para prever el churn.

    Visión Estratégica: Interpretar los resultados para proponer estrategias de retención focalizadas.

📊 El Dataset

El análisis se basa en un conjunto de datos tratado (datos_tratados.csv) que incluye información demográfica, servicios contratados y métricas financieras de los clientes, tales como:

    Tiempo de contrato: Meses de permanencia.

    Tipo de internet: Fibra óptica, DSL o sin servicio.

    Finanzas: Valor mensual cobrado y total acumulado.

    Servicios adicionales: Seguridad online, soporte técnico, streaming, entre otros.

🛠️ Herramientas y Modelos

Para este proyecto se utilizaron las siguientes librerías de Python:

    Manipulación y Visualización: pandas, seaborn, matplotlib.

    Machine Learning: scikit-learn (Regresión Logística, Random Forest) y imbalanced-learn (SMOTE para balanceo de clases).

Se implementaron dos enfoques principales de modelado:

    Regresión Logística Estándar.

    Regresión Logística con Balanceo SMOTE: Diseñada específicamente para mejorar la detección de los casos de cancelación (clase minoritaria).

📈 Resultados y Conclusiones

Tras el análisis y entrenamiento, se obtuvieron las siguientes conclusiones estratégicas:

    Factores Críticos: Los clientes con Fibra Óptica, altos valores mensuales y contratos mes a mes presentan el mayor riesgo de cancelación.

    Rendimiento del Modelo: El modelo balanceado con SMOTE demostró ser superior para los objetivos del negocio, logrando un Recall de 0.69 para la clase "Sí" (cancelación). Esto significa que es capaz de identificar correctamente a una mayor proporción de clientes en riesgo en comparación con el modelo estándar.

    Estrategia Recomendada: Se sugiere que los esfuerzos de retención se centren en clientes con bajo gasto acumulado y servicios de fibra óptica, ya que representan el segmento con mayor probabilidad de abandono inmediato.

Desarrollador: Alejandro Corona

Fecha: Marzo 2026
