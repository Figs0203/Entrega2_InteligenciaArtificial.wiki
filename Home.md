# 📊 Análisis preliminar del problema

## a) Tipo de problema y target

- **Tipo de problema:** Clasificación binaria supervisada.  
- **Target (variable objetivo):** `Diagnosis`  
  - 0 = sano  
  - 1 = con Alzheimer  
  - Distribución del target en el dataset: **1389 casos 0** y **760 casos 1** (desequilibrio moderado).  

**Justificación:**  
`Diagnosis` toma valores discretos binarios. El objetivo del proyecto es predecir la **presencia/ausencia de Alzheimer**.

---

## b) Clasificación de características (columnas principales)

> (Se listan tipos propuestos; validar con `df.dtypes` y `df.info()`)

- **Numéricas continuas:**  
  `Age`, `BMI`, `MMSE`, `FunctionalAssessment`, `ADL`, `Cholesterol`, `Glucose`, etc.

- **Categóricas nominales:**  
  `Gender`, `Ethnicity`, `DoctorInCharge` (alta cardinalidad), `Smoking` (Yes/No),  
  `AlcoholConsumption` (categorías), `PhysicalActivity` (niveles), `DietQuality`.

- **Binarias (0/1):**  
  `FamilyHistoryAlzheimers`, `CardiovascularDisease`, `Diabetes`, `Depression`,  
  `MemoryComplaints`, `BehavioralProblems`, `Confusion`, `Disorientation`,  
  `PersonalityChanges`, `Forgetfulness`, etc.

- **Ordinales:**  
  `EducationLevel` (si está codificada por niveles educacionales),  
  `SleepQuality` (si tiene orden Low/Medium/High).  

**Nota:** Confirmar tipos exactos con `df.info()` y revisar valores únicos para cada columna.

---

## c) Protocolo de adquisición / generación de datos

Según la descripción del dataset en Kaggle, los datos provienen de **registros clínicos y pruebas cognitivas**:  
- Entrevistas  
- Evaluaciones neuropsicológicas (ej. MMSE)  
- Mediciones biométricas  
- Cuestionarios  

**Recomendación:** documentar:  
- Periodo de recolección  
- Criterios de inclusión/exclusión  
- Consentimiento informado  
- Si hubo muestreo estratificado  
- Si existen valores sintéticos o imputaciones previas  

👉 Si el CSV no trae esta metadata, referenciar la **página del dataset en Kaggle** y citar la descripción del autor.

---

# 🔍 Análisis exploratorio de datos (EDA)

El informe incluirá un **EDA** con las siguientes secciones (cada gráfico con su interpretación):

- **Distribución del target:**  
  Gráfico de barras con conteos y porcentajes. Interpretar balance y clase minoritaria.  

- **Histogramas / densidades:**  
  Variables numéricas principales (`Age`, `MMSE`, `ADL`, `BMI`, `Cholesterol`).  

- **Boxplots por `Diagnosis`:**  
  Identificar desplazamientos de medianas y presencia de outliers.  

- **Valores faltantes:**  
  - Heatmap de nulos  
  - Tabla con porcentaje de valores faltantes  
  - Decisiones sobre eliminación o imputación  

- **Correlación:**  
  - Matriz de correlación entre variables numéricas  
  - Destacar correlaciones altas (>|0.7|)  
  - Identificar multicolinealidad  

- **Gráficos categóricos:**  
  Conteos y proporciones por `Gender`, `EducationLevel`, `Ethnicity`  
  Relación con `Diagnosis` (ej: barras apiladas, violin plots).  

- **Análisis univariado y bivariado:**  
  Ejemplo: relación `Age` vs `MMSE` coloreada por `Diagnosis`.  

- **Feature importance preliminar:**  
  RandomForest simple para guiar la selección de variables.  

---

## 🛠️ Librerías a usar

- `pandas`  
- `numpy`  
- `matplotlib`  
- `seaborn`  
- `scikit-learn`
