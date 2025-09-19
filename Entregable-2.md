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


# Análisis Exploratorio de Datos (EDA)

<img width="1794" height="1220" alt="image" src="https://github.com/user-attachments/assets/e05a2811-de4a-4129-8e9f-31d22c7a5178" />

Se evidencia que en general, los datos estan distribuidos uniformemente. Los datos que presentan más variabilidad son los de edad, aunque se evidencia que siguen siendo relativamente uniformes. Esto implica que el modelo tendrá aproximadamente la misma cantidad de datos para un rango de categoría por lo que se minimizarán los sesgos en los cuales el modelo se enfoque de manera exagerada en una sola categoría.

<img width="970" height="1404" alt="image" src="https://github.com/user-attachments/assets/02b4d6e4-3304-4894-be1b-5396c8fa530f" />

A diferencia de las variables numéricas, en las variables categóricas y binarias se evidencias ciertos desbalances. Se evidencia que en la variable género hay una división cerca de uniforme, pero en el resto se notan claras diferencias. En las variables categóricas de educación y etnicidad, se ve que predomina una y decae rápidamente, mientras que en las binarias se evidencia que existen más datos de pacientes sin el síntoma asociado que aquellos con el síntoma, a veces por un margen significativo.

Todo esto nos indica que la decisión de diagnóstico de Alzheimer no está basada exclusivamente en una sola categoría, sino que depende de múltiples categrías. Aún asi, si se evidencia que algunas variables son más indicativas que otras de la presencia de la enfermedad. Del análisis 


# Desempeño de Modelos

<img width="836" height="188" alt="image" src="https://github.com/user-attachments/assets/54766ef9-4a7e-4f7d-be91-1e4273fa9508" />

 ¿Cuál modelo tuvo mejor desempeño? 

Se evidencia que el modelo de Random Forest tuvo el mejor desempeño en todas las cateogorías, logrando un accuracy de 94-95% en validación y testing. El siguiente modelo más efectivo fue la red neuronal, con 84% y 85% respectivamente. El kNN fue el que tuvo el menor desempeño, con 76% y 73% en validación y testing. 

¿Alguno presentó overfitting o underfitting? ¿Cómo lo 
detectó? 

El modelo de Random Forest presentó un 100% de accuracy en datos de entrenamiento, lo cual sería indicativo de que hubo overfitting. Aún asi, en los datos de prueba y validación mantuvo un buen desempeño, y no decayó súbitamente como sería esperado si hubiese ocurrido overfitting. Es por esto que no se considera que hubo overfitting. El mismo argumento aplica para la red neuronal, aunque en este caso si se vió un bajón sustancial entre el rendimiento en entrenamiento y en prueba, ya que en entrenamiento logro 97% pero en prueba solo llegó a 84-85%.

El modelo de kNN presenta underfitting, dado que solo logra 83% de precisión en entrenamiento y 73%, 76% en prueba. Debido a que los otros modelos lograron mejor desempeño, se evidencia que el modelo no logra capturar los patrones en los datos, por lo que hay underfitting.

¿Cuál seleccionaría para producción y por qué?

Se seleccionaría el modelo de Random Forest, en primer lugar, porque obtuvo el mejor desempeño, pero adicionalmente porque, a diferencia de la red neuronal, se sabe cómo está llegando a sus decisiones, mientras que la red neuronal obra como caja negra.

# Estrategias de Validación
6. Investigue y explique las siguientes estrategias: 
- K-Fold Cross Validation: 
La Validación Cruzada K-Fold es un procedimiento que evalúa modelos de machine learning en un conjunto de datos limitado. El conjunto se divide en k pliegues o "folds" de igual tamaño. El modelo se entrena en k-1 pliegues y se valida en el pliegue restante. Este proceso se repite k veces, usando un pliegue diferente para la validación en cada iteración. La puntuación de rendimiento final es el promedio de las k puntuaciones de validación.

- Leave-One-Out Cross Validation (LOOCV): 
Leave-One-Out Cross-Validation (LOOCV) es un caso especial de K-Fold donde el número de pliegues k es igual al número de puntos de datos n en el conjunto. Para cada iteración, se utiliza un único punto de dato como conjunto de validación, mientras que los n-1 puntos restantes se usan para el entrenamiento. Este proceso se repite n veces, y la puntuación final es el promedio de las n puntuaciones individuales.


¿Son aplicables estas estrategias al dataset elegido?

Sí, ambas estrategias son aplicables al conjunto de datos elegido (el cual contiene 2149 entradas),pero la K-Fold cross validation (con k=5 o k=10) sería una opción más llamativa para este caso. Aunque es posible aplicar LOOCV, sería costoso computacionalmente porque para hacerlo tendríamos que entrenar el modelo 2149 veces, y esto no es eficiente para un conjunto de datos de este tamaño.

¿Qué beneficios tendrían frente al esquema de validación tradicional (train/val/test)?

- Evaluación robusta: Con una sola divisón se tendremos resultados muy dependientes de la suerte del muestreo, a cambio la validación cruzada utiliza todos los puntos de datos tanto para el entrenamiento como para la validación. Esto proporciona una estimación más estable y fiable de cómo el modelo se comportará frente a datos nuevos.
- Uso eficiente de datos: La validación cruzada asegura que se utilicen todos los datos disponibles para la evaluación del modelo. Con una sola división el conjunto de prueba se usa una sola vez lo cual puede ser un problema si el conjunto de datos es pequeño. Al entrenar en k-1 pliegues el modelo se expone a una mayor cantidad de datos durante la fase de aprendizaje.
- Reducción de la varianza: Al promediar los resultados en varias iteraciones la validación cruzada ayuda a reducir la varianza de la estimación de rendimiento, lo que da una mejor idea de cómo el modelo se comportará en diferentes subconjuntos de datos.



# Referencias
- Rabie El Kharoua. (2024). Alzheimer's Disease Dataset. Kaggle. https://doi.org/10.34740/KAGGLE/DSV/8668279
 