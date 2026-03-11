# Challenge: Telecom X Parte 1:  Análisis de Evasión de Clientes (Churn)

Este proyecto tiene como objetivo analizar, procesar y entender los factores que llevan a los clientes de **Telecom X** a cancelar su suscripción. A través de técnicas de Ciencia de Datos, se transforman los datos crudos en información estratégica para reducir la tasa de evasión (Churn).

## Tecnologías Utilizadas
- **Lenguaje:** Python
- **Bibliotecas:** 
  - `Pandas` (Manipulación y análisis de datos)
  - `Seaborn` & `Matplotlib` (Visualización de datos)
  - `Requests` (Consumo de API)

## Fases del Proyecto
1. **Extracción (E):** Consumo de datos desde una API externa y normalización de estructuras JSON anidadas.
2. **Transformación (T):** 
   - Limpieza de datos faltantes y errores de formato.
   - Ingeniería de características: Creación de la métrica `Cuentas_Diarias`.
   - Estandarización de categorías y codificación binaria para modelos analíticos.
3. **Análisis (L/EDA):** 
   - Análisis descriptivo y estadístico.
   - Visualización de la distribución de Churn.
   - Correlación de variables para identificar los principales inductores de evasión.

## 📊 Insights Principales
- **Factor crítico de permanencia:** El campo `Meses_Contrato` posee la mayor correlación negativa con la evasión (-0.35), indicando que los clientes nuevos son los más vulnerables.
- **Sensibilidad al precio:** Los cargos mensuales y diarios presentan correlación positiva con la evasión, sugiriendo que la sensibilidad al precio es un factor determinante.
- **Canales de riesgo:** Los clientes con facturación electrónica y contratos mensuales son grupos clave para estrategias de retención proactiva.

## Recomendaciones Estratégicas
- Implementar un programa de *Onboarding* personalizado durante los primeros 3 meses.
- Incentivar la migración de contratos mensuales a contratos anuales mediante beneficios exclusivos.
- Fomentar la automatización de pagos para reducir la fricción operativa.
