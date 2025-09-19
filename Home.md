# Análisis preliminar del problema

Se evidencia un dataset con datos clínicos, de estilo de vida y de desempeño en pruebas neurológicas, asi como si el paciente es o no es diagnosticado con Alzheimer. Parece que la mayoría de las categorías ya están en un formato óptimo para realizar machine learning sobre ellas, dado a que son númericas y no hay casi datos faltantes.

Se definió la variable objetivo como (*Diagnosis*). Debido a que el objetivo es determinar si un determinado paciente, con distintos factores médicos tiene o no la enfermedad. Dado que "diagnosis" puede ser 1 o 0 dependiendo de si tiene o no Alzheimer, este será un problema de clasificación.

Parece que el dataset ya está preprocesado para Machine Learning y todas las características son númericas, hasta aquellas categóricas. Aún asi, es importante distinguir entre las que corresponden a un número o a una categoría.

#### Numéricas
- Age (Edad)
- BMI (Body Mass Index)
- AlcoholConsumption
- PhysicalActivity
- DietQuality
- SleepQuality
- SystolicBP
- DiastolicBP 
- CholesterolTotal
- CholesterolLDL
- CholesterolHDL
- CholesterolTriglycerides
- MMSE
- FunctionalAssessment
- ADL

#### Binarias
- Gender
- Smoking
- FamilyHistoryAlzheimers
- CardiovascularDisease
- Diabetes
- Depression
- HeadInjury
- Hypertension
- MemoryComplaints
- BehavioralProblems
- Confusion
- Disorientation
- PersonalityChanges
- DifficultyCompletingTasks
- Forgetfulness
- Diagnosis

#### Ordinales
- EducationLevel (0: None, 1: High School, 2: Bachelor's, 3: Higher)


#### Categóricas
- Ethnicity (0: Caucasian, 1: African American, 2: Asian, 3: Other)
- DoctorInCharge (Por confidencialidad no aparece, entonces se elimina)

#### Otro
- PatientID (Uno por paciente, no es útil para entrenamiento)

De acuerdo a la  [página de Kaggle del dataset](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset/data) los datos son sintéticos, generados por el autor, y puestos a disposición de quien los requiera para estudios en Machine Learning. El autor no especifica la manera en que los generó.





# Desempeño de Modelos
 ¿Cuál modelo tuvo mejor desempeño? 
¿Alguno presentó overfitting o underfitting? ¿Cómo lo 
detectó? 
¿Cuál seleccionaría para producción y por qué?

# Estrategias de Validación
6. Investigue y explique las siguientes estrategias: 
▪ K-Fold Cross Validation. 
▪ Leave-One-Out Cross Validation (LOOCV). 
Responda: 
¿Son aplicables estas estrategias al dataset elegido? 
¿Qué beneficios tendrían frente al esquema de validación 
tradicional (train/val/test)? 



# Referencias
- Rabie El Kharoua. (2024). Alzheimer's Disease Dataset. Kaggle. https://doi.org/10.34740/KAGGLE/DSV/8668279
 