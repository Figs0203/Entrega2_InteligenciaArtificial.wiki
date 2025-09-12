1) Análisis preliminar del problema
a) Tipo de problema y target

Tipo de problema: Clasificación binaria supervisada.

Target (variable objetivo): Diagnosis (0 = sano / 1 = con Alzheimer). Distribución del target en el dataset: 1389 casos 0 y 760 casos 1 (desequilibrio moderado).

Justificación: Diagnosis toma valores discretos binarios; objetivo del proyecto es predecir presencia/ausencia de Alzheimer.

b) Clasificación de características (columnas principales)

(Se listan tipos propuestos; validar con una revisión de df.dtypes)

Numéricas continuas: Age, BMI, MMSE, FunctionalAssessment, ADL, Cholesterol, Glucose, etc.

Categóricas nominales: Gender, Ethnicity, DoctorInCharge (alto cardinalidad), Smoking (si es "Yes/No"), AlcoholConsumption (categorías), PhysicalActivity (niveles), DietQuality.

Binarias (0/1): FamilyHistoryAlzheimers, CardiovascularDisease, Diabetes, Depression, MemoryComplaints, BehavioralProblems, Confusion, Disorientation, PersonalityChanges, Forgetfulness, etc.

Ordinales: EducationLevel (si está codificada por niveles educacionales), SleepQuality (si tiene orden Low/Medium/High).

Nota: confirmar tipos exactos con df.info() y revisar valores únicos para cada columna.

c) Protocolo de adquisición / generación de datos

Según la descripción del dataset en Kaggle, los datos provienen de registros clínicos y pruebas cognitivas: entrevistas, evaluaciones neuropsicológicas (p.ej. MMSE), mediciones biométricas y cuestionarios.

Es importante documentar: periodo de recolección, criterios de inclusión/exclusión, consentimiento informado, si hubo muestreo estratificado, y si existen valores sintéticos o imputaciones previas. Si el CSV no trae esa metadata, referenciar la página del dataset en Kaggle y citar la descripción del autor.