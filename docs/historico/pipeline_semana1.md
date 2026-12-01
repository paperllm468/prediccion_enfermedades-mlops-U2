# Parte 1: Pipeline de MLOps para predicción de enfermedades comunes y huérfanas

**Integrantes:** Nicolai Potes y Carlos Villada Neira.

## Contexto del problema

Se necesita un modelo que, a partir de los **síntomas y datos clínicos de un paciente**, estime si es posible que sufra alguna enfermedad. El reto principal es que debe funcionar en dos escenarios muy distintos:

| Escenario | Volumen de datos | Reto principal |
|---|---|---|
| Enfermedades **comunes** | Abundante (miles o millones de registros) | Escalabilidad, calidad y sesgos de los datos |
| Enfermedades **huérfanas** (raras) | Muy escaso (decenas de casos) | Aprender con pocos ejemplos sin sobreajustar |

El modelo es una **herramienta de apoyo a la decisión clínica**: no reemplaza al médico, que siempre tiene la última palabra.

El pipeline sigue las tres fases del ciclo de vida de MLOps (*ml-ops.org*): **1. Diseño, 2. Desarrollo del modelo y 3. Operaciones**. Las fases son iterativas e incrementales y aplican los principios de **automatización, versionado, pruebas, monitoreo, reproducibilidad y entrenamiento continuo (CI/CD/CT/CM)**.

---

## Diagrama general del pipeline

![Diagrama general del pipeline de MLOps](diagrama_pipeline_semana1.png)

**Cómo leer el diagrama.** Las bandas superiores son las tres fases del ciclo de vida y las columnas son sus etapas, que se recorren de izquierda a derecha. Dentro de cada columna, las flechas indican el orden de los pasos. La flecha roja punteada muestra que un modelo que no pasa la validación vuelve a la etapa de modelos. La flecha naranja inferior es el ciclo de re-entrenamiento: lo que se aprende en producción vuelve a alimentar los datos.

El diagrama se genera con `generar_diagrama.py` (también está en formato SVG).

---

## 1. Diseño

### 1.1 Entendimiento del problema
- **Tarea de ML:** clasificación (probabilidad de que el paciente tenga una enfermedad o de que esté en cierto estado: no enfermo, leve, aguda, crónica). Para las enfermedades huérfanas se plantea además como un **ranking**: entregar una lista corta de diagnósticos probables (top-k) que oriente la remisión al especialista.
- **Usuarios:** médicos generales y especialistas, que necesitan una respuesta rápida y **explicable**.
- **Criterio de éxito:** reducir los diagnósticos tardíos, sobre todo de enfermedades raras, que hoy pueden tardar años en diagnosticarse.

### 1.2 Tipos de datos

| Tipo | Ejemplos |
|---|---|
| Numéricos | Temperatura, frecuencia cardíaca, presión arterial, edad, resultados de laboratorio |
| Categóricos / binarios | Presencia de síntomas (sí/no), sexo, antecedentes familiares |
| Temporales | Duración de los síntomas, evolución de signos vitales |
| Texto libre | Notas clínicas, historia de la enfermedad actual |
| Imágenes (opcional) | Radiografías, fotografías dermatológicas |
| Ontologías médicas | Códigos CIE-10, terminología HPO (*Human Phenotype Ontology*) para síntomas de enfermedades raras |

### 1.3 Restricciones y limitaciones
1. **Privacidad y regulación:** son datos sensibles de salud. Hay que anonimizarlos, pedir consentimiento informado y cumplir la normativa de protección de datos (en Colombia, la Ley 1581 de 2012; en otros contextos, HIPAA o GDPR). Esto limita mover los datos fuera de la institución.
2. **Escasez de casos en enfermedades huérfanas:** en Colombia se consideran huérfanas las enfermedades con prevalencia menor de 1 por cada 5.000 personas (Ley 1392 de 2010, modificada por la Ley 1438 de 2011). Un modelo ingenuo las ignoraría.
3. **Costo asimétrico del error:** un **falso negativo** (no detectar una enfermedad) es mucho más grave que un falso positivo, así que se prioriza el *recall*.
4. **Explicabilidad:** el médico necesita saber *por qué* el modelo sugiere algo (variables más influyentes).
5. **Calidad heterogénea de los datos:** distintos hospitales usan formatos, unidades y criterios distintos, y hay valores faltantes.
6. **Sesgo:** los datos pueden sub-representar grupos (edad, sexo, región), lo que daría predicciones injustas.
7. **Infraestructura del usuario:** el médico debe poder ejecutar la solución en su propio equipo, por eso se empaqueta en Docker.

### 1.4 Métricas
- **Métricas de ML:** recall (sensibilidad), precisión, F1 por clase, AUC-PR (más informativa que AUC-ROC con clases desbalanceadas), matriz de confusión y **calibración** de las probabilidades. Para las huérfanas, **top-k**: si el diagnóstico correcto aparece entre las k primeras sugerencias.
- **Métricas de negocio/clínicas:** tiempo hasta el diagnóstico, porcentaje de casos raros detectados y aceptación por parte de los médicos.

---

## 2. Desarrollo del modelo

### 2.1 Fuentes de datos
- Historias clínicas electrónicas (EHR) de hospitales y clínicas aliadas, idealmente con el estándar HL7 FHIR.
- Sistemas de laboratorio clínico.
- **Registros de enfermedades raras:** Orphanet, registros nacionales y asociaciones de pacientes.
- Literatura médica y bases de conocimiento (fenotipos por enfermedad).
- Datasets públicos anonimizados (por ejemplo, MIMIC).

### 2.2 Manejo de los datos (pipeline de datos)
1. **Ingesta automatizada** desde cada fuente (procesos batch programados).
2. **Validación de datos:** esquemas, rangos válidos (por ejemplo, temperatura entre 34 °C y 43 °C), tipos y valores faltantes. Si un lote no pasa la validación, se rechaza y genera una alerta.
3. **Anonimización / seudonimización** antes de que los datos entren al entorno de ML.
4. **Limpieza y estandarización:** unidades, mapeo de síntomas a una terminología común (HPO / CIE-10) e imputación de faltantes.
5. **Feature engineering:** síntomas codificados, duración, combinaciones de síntomas y embeddings de texto clínico.
6. **Versionado de datos** (por ejemplo, DVC) y **feature store**, para que cada modelo sea reproducible con el dataset exacto con el que se entrenó.

### 2.3 Modelos propuestos
Se usa una **estrategia dual** según la cantidad de datos:

**a) Enfermedades comunes (muchos datos)**
- Línea base: regresión logística (simple e interpretable).
- Modelos principales: *gradient boosting* (XGBoost / LightGBM) y Random Forest, que funcionan muy bien con datos tabulares.
- Redes neuronales cuando hay texto clínico o imágenes.

**b) Enfermedades huérfanas (pocos datos)**
- **Transfer learning:** pre-entrenar con las enfermedades comunes y ajustar (*fine-tuning*) con los pocos casos raros.
- **Few-shot learning / redes siamesas:** comparar al paciente con los pocos casos conocidos y con los perfiles de síntomas de Orphanet y HPO, por similitud de fenotipo.
- **Aumento de datos:** SMOTE, datos sintéticos (GANs/VAEs) validados por expertos.
- **Modelos bayesianos** que incorporan conocimiento previo de la literatura médica.
- **Sistemas híbridos:** reglas definidas por expertos combinadas con el modelo, útiles cuando casi no hay datos.
- **Aprendizaje federado:** entrenar con datos de varios hospitales sin que los datos salgan de cada institución, para sumar casos raros respetando la privacidad.

**c) Ensamble final:** un modelo general prioriza el riesgo y los modelos especializados afinan la sospecha de enfermedades específicas. Cada predicción incluye su explicación (SHAP). Si la incertidumbre es alta, el sistema se **abstiene** y responde "remitir a especialista" en lugar de dar un diagnóstico con falsa seguridad.

### 2.4 Validación y pruebas
- **Partición estratificada** (train / validación / test) y **validación cruzada estratificada**. Para las enfermedades huérfanas se usa *leave-one-out* o *k-fold* repetido, por la poca cantidad de casos.
- **Separación por paciente y por hospital**, para evitar fugas de información y medir la generalización a otros centros.
- **Pruebas sobre los datos:** esquema, distribución, duplicados y fugas.
- **Pruebas sobre el modelo:**
  - Métricas por clase contra un umbral mínimo (sobre todo el recall).
  - Comparación contra la línea base y contra el modelo en producción: el modelo nuevo (desafiador) solo reemplaza al vigente (campeón) si lo supera.
  - **Pruebas de equidad:** desempeño por subgrupos (edad, sexo, región).
  - Pruebas de robustez ante valores faltantes o extremos.
- **Validación clínica:** un panel de médicos revisa una muestra de predicciones antes de aprobar el modelo.
- **Seguimiento de experimentos** (por ejemplo, MLflow): parámetros, métricas, versión de datos y código de cada entrenamiento.
- **Registro de modelos:** solo los modelos aprobados pasan a *staging* y luego a *producción*.

---

## 3. Operaciones (Producción)

### 3.1 Despliegue
- **CI/CD:** cada cambio en el código ejecuta pruebas automáticas, construye la **imagen Docker** y la publica en un registro de imágenes.
- **Empaquetado:** el modelo y una API REST (Flask/FastAPI) van en un contenedor Docker (ver Parte 2). Así el médico o el hospital lo ejecuta en su propio equipo con `docker run` o `docker compose up`.
- **Modos de servicio:**
  - **En línea** (tiempo real): el médico ingresa los síntomas en una página web o API y recibe la respuesta en segundos.
  - **Batch:** evaluación periódica de grupos de pacientes para tamizaje.
- **Estrategia de liberación:** despliegue *shadow* (el nuevo modelo predice en paralelo sin afectar a los usuarios) y luego *canary* (un grupo pequeño de médicos) antes de reemplazar al anterior, con posibilidad de *rollback*.
- **Seguridad:** HTTPS, autenticación de usuarios y registros de auditoría de cada consulta.

### 3.2 Monitoreo (sí es necesario)

| Qué se monitorea | Por qué |
|---|---|
| **Data drift** (cambio en la distribución de entradas) | Nuevas poblaciones, epidemias, cambios en los equipos de laboratorio |
| **Concept drift** (cambio en la relación síntoma-enfermedad) | Nuevas variantes, nuevos criterios diagnósticos |
| **Rendimiento real** (predicción vs. diagnóstico confirmado) | Detectar degradación del recall y la precisión |
| **Equidad** por subgrupos | Evitar que el modelo empeore para algún grupo |
| **Salud del servicio:** latencia, errores, disponibilidad | Garantizar que el médico siempre obtenga una respuesta |

Si alguna métrica cruza un umbral, se genera una **alerta** automática.

### 3.3 Nuevos datos y re-entrenamiento
Sí, aparecen nuevos datos continuamente y son **clave para las enfermedades huérfanas**, porque cada caso nuevo confirmado es muy valioso.
1. **Ciclo de retroalimentación:** el médico confirma o corrige el diagnóstico en el sistema, y ese dato etiquetado vuelve al pipeline de datos.
2. **Disparadores del re-entrenamiento (CT):**
   - Programado (por ejemplo, mensual).
   - Por alerta de drift o caída de métricas.
   - Por la llegada de nuevos casos de una enfermedad huérfana.
3. El modelo re-entrenado **vuelve a pasar por la validación y la aprobación clínica** antes de desplegarse, para que nunca llegue a producción sin control humano.

---

## 4. Tecnologías sugeridas por etapa

Son opciones de referencia, mayoritariamente de código abierto, y cualquiera puede reemplazarse por una equivalente.

| Etapa | Herramientas | Para qué |
|---|---|---|
| **Datos** | API HL7 FHIR, Python (pandas o Polars), Microsoft Presidio, Great Expectations, DVC, Feast | Extraer, anonimizar, validar calidad, versionar datos y servir características |
| **Modelos** | scikit-learn, XGBoost o LightGBM, PyTorch, spaCy con modelos clínicos, Flower, MLflow Tracking | Línea base, modelos de ambas ramas, texto clínico, aprendizaje federado y seguimiento de experimentos |
| **Validación** | scikit-learn (métricas), SHAP, Fairlearn, pytest | Métricas por clase, explicabilidad, equidad por subgrupo y pruebas automáticas |
| **Despliegue** | MLflow Model Registry, GitHub Actions, Docker, Flask o FastAPI, gunicorn, Kubernetes o servidor on-premise | Registrar modelos, automatizar pruebas y construcción, empaquetar y exponer el servicio |
| **Monitoreo y re-entrenamiento** | Evidently, Prometheus y Grafana, Apache Airflow | Detectar drift, vigilar la operación y orquestar el re-entrenamiento programado |

---

## 5. Plan de ejecución por fases

El proyecto se ejecuta de forma incremental, para que cada fase entregue algo útil y medible antes de pasar a la siguiente. Las duraciones son orientativas.

| Fase | Duración | Alcance | Hito de salida |
|---|---|---|---|
| **0. Preparación** | Meses 1 y 2 | Acuerdos de uso de datos con un hospital piloto, aval del comité de ética, consentimiento, definición de métricas con los médicos | Datos disponibles y aprobados |
| **1. MVP de enfermedades comunes** | Meses 3 a 5 | Pipeline de datos, línea base y modelo de boosting, validación, servicio en Docker en **modo shadow** | El modelo supera la línea base en modo shadow |
| **2. Enfermedades huérfanas** | Meses 6 a 9 | Conocimiento de Orphanet y HPO, ranking top-k, segundo hospital con aprendizaje federado, validación externa | Validación clínica aprobada por especialistas |
| **3. Producción y operación** | Meses 10 a 12 | Liberación gradual (canary y luego todos los médicos), monitoreo y re-entrenamiento automático | Ciclo completo funcionando con alertas activas |

**Regla de control:** si una fase no alcanza su hito, se recorta alcance (por ejemplo, menos enfermedades en la primera versión) en lugar de saltar a la siguiente fase sin validar.

**Equipo mínimo:**

| Rol | Responsabilidad |
|---|---|
| Líder clínico (médico) | Define el problema, valida etiquetas, explicaciones y resultados |
| Ingeniero de datos | Ingesta, anonimización, calidad y versionado de datos |
| Científico de datos | Modelos, validación, métricas por clase y por subgrupo |
| Ingeniero de MLOps | CI/CD, Docker, despliegue, monitoreo y re-entrenamiento |
| Responsable de privacidad y cumplimiento | Protección de datos, consentimiento y requisitos regulatorios |

---

## 6. Resumen de principios MLOps aplicados

| Principio | Cómo se aplica |
|---|---|
| Iterativo e incremental | Diseño, Desarrollo y Operaciones, con retroalimentación y un plan por fases |
| Automatización | Ingesta, validación, entrenamiento, CI/CD y re-entrenamiento |
| Versionado | Datos (DVC), código (Git), modelos (registro de modelos), imágenes (Docker) |
| Seguimiento de experimentos | Parámetros, métricas y artefactos de cada entrenamiento |
| Pruebas | Datos, modelo, equidad, infraestructura y validación clínica |
| Monitoreo | Drift, rendimiento, equidad y salud del servicio |
| Reproducibilidad | Cualquier modelo se puede reconstruir a partir de su versión de datos y código |

---

## 7. Implementación de referencia (Parte 2)

La Parte 2 implementa una versión reducida de este pipeline para un modelo de 3 variables:

| Etapa del pipeline | Implementación en `parte2_docker/` |
|---|---|
| Ingesta | `src/ingesta.py` (fuente clínica simulada) |
| Validación y limpieza | `src/limpieza.py` |
| Análisis exploratorio | `src/eda.py` |
| Entrenamiento, comparación de modelos y validación | `src/entrenamiento.py` |
| Puertas de calidad | `verificar_calidad()` en `src/entrenamiento.py`: F1 mínimo y 7 casos de referencia, incluidos casos extremos |
| Registro de modelos y versionado de datos | `models/modelo.joblib` + `models/metadatos.json` |
| Pruebas automáticas | `tests/` (pytest) |
| Despliegue | `Dockerfile` multi-etapa + `servicio/app.py` (Flask) |
| Monitoreo | `logs/predicciones.csv`, `/salud`, `/modelo/info` |
| Re-entrenamiento | Reconstruir la imagen re-ejecuta `src/pipeline.py` |

---

## Anexo: glosario de términos

| Término | Significado |
|---|---|
| **Abstención** | Respuesta "remitir a especialista" cuando el modelo no tiene suficiente certeza |
| **Aprendizaje federado** | Entrenar un modelo con datos de varios hospitales sin que los datos salgan de cada uno; solo viajan los parámetros del modelo |
| **AUC-PR** | Área bajo la curva de precisión y sensibilidad; más informativa que la exactitud cuando una clase es muy poco frecuente |
| **Calibración** | Que las probabilidades del modelo sean confiables: si dice 70 %, la enfermedad debe estar presente en cerca del 70 % de esos casos |
| **Campeón y desafiador** | El campeón es el modelo en uso; el desafiador es el nuevo modelo, que solo lo reemplaza si demuestra ser mejor |
| **Canary** | Liberar el modelo primero a un grupo pequeño de usuarios para detectar problemas antes de abrirlo a todos |
| **CI/CD/CT/CM** | Integración, despliegue, entrenamiento y monitoreo continuos: cada cambio se prueba, empaqueta, re-entrena y vigila de forma automática |
| **Concept drift** | Cambio en la relación entre los síntomas y la enfermedad, por ejemplo por nuevos criterios diagnósticos |
| **Data drift** | Cambio en el tipo de datos que llegan al modelo frente a los datos con los que se entrenó |
| **Feature store** | Repositorio central de las variables ya preparadas, para usar las mismas en entrenamiento y en producción |
| **Few-shot learning** | Técnicas para aprender una clase a partir de muy pocos ejemplos |
| **HL7 FHIR** | Estándar internacional para intercambiar información clínica entre sistemas |
| **HPO** | Human Phenotype Ontology: vocabulario estandarizado de signos y síntomas, muy usado en enfermedades raras |
| **Orphanet** | Base de conocimiento de referencia sobre enfermedades raras y sus manifestaciones |
| **Rollback** | Volver rápidamente a la versión anterior del modelo si la nueva falla |
| **SHAP** | Método que explica cuánto aportó cada variable a una predicción concreta |
| **Shadow** | El modelo predice en producción, pero sus resultados no se muestran; solo se comparan con lo que realmente ocurrió |
| **SMOTE** | Técnica que crea ejemplos sintéticos de la clase minoritaria para reducir el desbalance |
| **Top-k** | Métrica que verifica si el diagnóstico correcto aparece entre las k primeras sugerencias del modelo |
| **Transfer learning** | Reutilizar lo aprendido en un problema con muchos datos para resolver otro con pocos datos |
