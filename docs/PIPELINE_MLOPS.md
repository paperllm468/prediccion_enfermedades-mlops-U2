# Propuesta de pipeline de MLOps (versión 2.0, reestructurada)

**Integrantes:** Nicolai Potes y Carlos Villada Neira.

Este documento reemplaza como propuesta vigente a la presentada en la semana 1 ([versión original](historico/pipeline_semana1.md)). Los cambios entre ambas versiones están en el [CHANGELOG](../CHANGELOG.md). Está escrito para que un equipo de ML pueda ponerlo en marcha sin tener que interpretar nada: cada etapa indica su objetivo, sus suposiciones y las implicaciones de cada una, la tecnología elegida con las alternativas descartadas, las entradas y salidas, el criterio para pasar a la siguiente etapa y qué parte ya está implementada en este repositorio.

## Contenido

1. [Problema y alcance](#1-problema-y-alcance)
2. [Diagrama general](#2-diagrama-general)
3. [Etapas del pipeline](#3-etapas-del-pipeline)
4. [Decisión de despliegue: local o nube](#4-decisión-de-despliegue-local-o-nube)
   - [4.1 Evidencia: despliegue en Google Cloud Run](#41-evidencia-despliegue-en-google-cloud-run)
5. [Gestión de cambios de requisitos](#5-gestión-de-cambios-de-requisitos)
6. [Seguridad, privacidad y cumplimiento](#6-seguridad-privacidad-y-cumplimiento)
7. [Riesgos y mitigaciones](#7-riesgos-y-mitigaciones)
8. [Plan de ejecución, equipo y roles](#8-plan-de-ejecución-equipo-y-roles)
9. [Qué está implementado y qué es propuesta](#9-qué-está-implementado-y-qué-es-propuesta)
10. [Glosario](#10-glosario)

---

## 1. Problema y alcance

Se necesita un modelo que, a partir de los síntomas y datos clínicos de un paciente, estime si es posible que sufra una enfermedad, tanto para enfermedades **comunes** (muchos datos) como **huérfanas** (pocos datos). El modelo es una herramienta de apoyo a la decisión clínica. La decisión final es siempre del médico.

| Escenario | Volumen de datos | Reto principal | Estrategia general |
|---|---|---|---|
| Enfermedades comunes | Miles o millones de registros | Calidad, sesgos y escala | Modelos de aprendizaje supervisado sobre datos tabulares |
| Enfermedades huérfanas | Decenas de casos por enfermedad | Aprender sin sobreajustar | Conocimiento externo (Orphanet, HPO), transferencia, ranking top-k y abstención |

**Salida del modelo.** En esta versión el servicio entrega uno de cinco estados: NO ENFERMO, ENFERMEDAD LEVE, ENFERMEDAD AGUDA, ENFERMEDAD CRÓNICA y ENFERMEDAD TERMINAL. Para enfermedades huérfanas, la propuesta añade una lista corta de diagnósticos probables (top-k), que orienta la remisión a un especialista.

**Suposiciones de alcance (aplican a todo el documento):**

| Suposición | Implicación si no se cumple |
|---|---|
| Existe al menos un hospital piloto dispuesto a compartir datos anonimizados | Sin datos reales, el prototipo solo puede usar datos simulados, como este repositorio, y no puede declararse válido clínicamente |
| El médico dispone de un computador con Docker instalado, o de acceso a internet para consultar un servicio | Si no hay ninguno de los dos, habría que ofrecer otra forma de acceso (ver sección 4) |
| Los síntomas llegan como variables estructuradas (números, sí/no, códigos) | Si llegan como texto libre, se necesita una etapa adicional de procesamiento de lenguaje natural |
| El diagnóstico confirmado por el médico puede volver al sistema | Sin esa retroalimentación no se puede medir el desempeño real ni re-entrenar de forma útil |

---

## 2. Diagrama general

El diagrama se visualiza directamente en GitHub (usa Mermaid). Cada recuadro indica la etapa y la tecnología propuesta. Las etapas con borde punteado son propuesta aún no implementada en el repositorio (ver sección 9).

```mermaid
flowchart TB
    subgraph DISENO["Fase 1. Diseño"]
        E0["E0. Requisitos y métricas<br/>Reunión con médicos, documento de requisitos"]
    end

    subgraph DESARROLLO["Fase 2. Desarrollo del modelo"]
        E1["E1. Ingesta<br/>Python, API HL7 FHIR"]
        E2["E2. Validación, anonimización y limpieza<br/>Great Expectations, Presidio, pandas"]
        E3["E3. EDA y variables<br/>pandas, matplotlib"]
        E4["E4. Modelado<br/>scikit-learn, XGBoost, ranking top-k"]
        E5{"E5. Validación y<br/>puertas de calidad<br/>pytest, Fairlearn, SHAP"}
        E6["E6. Registro y versionado<br/>MLflow, DVC, Git"]
    end

    subgraph ENTREGA["Fase 3. Entrega y operaciones"]
        E7["E7. CI/CD<br/>GitHub Actions"]
        E8["E8. Despliegue<br/>Docker, ghcr.io, Flask, gunicorn"]
        E9["E9. Monitoreo<br/>logs, /estadisticas, Evidently, Prometheus"]
        E10["E10. Retroalimentación y re-entrenamiento<br/>GitHub Actions programado, Airflow"]
    end

    MEDICO(("Médico"))

    E0 --> E1 --> E2 --> E3 --> E4 --> E5
    E5 -->|"No pasa"| E4
    E5 -->|"Pasa"| E6 --> E7 --> E8 --> MEDICO
    MEDICO -->|"Consulta"| E9
    MEDICO -->|"Diagnóstico confirmado"| E10
    E9 -->|"Alerta de drift o caída de métrica"| E10
    E10 -->|"Datos nuevos"| E1

    classDef impl fill:#e6f4ea,stroke:#2e7d32,color:#111
    classDef prop fill:#fff8e1,stroke:#b8860b,stroke-dasharray:5 3,color:#111
    class E1,E2,E3,E4,E5,E6,E7,E8,E9 impl
    class E0,E10 prop
```

Lectura del diagrama:
- Verde: etapa implementada, total o parcialmente, en este repositorio. El detalle de lo que falta dentro de cada etapa está en su ficha y en la sección 9.
- Amarillo con borde punteado: propuesta sin implementar.
- Un modelo que no pasa las puertas de calidad (E5) vuelve a modelado y **nunca** llega a CI/CD ni al médico.
- El ciclo de la derecha (E9, E10 hacia E1) es el entrenamiento continuo: lo que se aprende en producción alimenta de nuevo los datos.

---

## 3. Etapas del pipeline

Cada etapa sigue la misma estructura para que no quede nada a interpretación: objetivo, suposiciones con su implicación, tecnología (elegida, alternativas y razón), entradas y salidas, criterio de salida y estado actual.

### E0. Requisitos y métricas (Diseño)

**Objetivo.** Acordar con los médicos qué se predice, con qué datos, con qué métricas se acepta el modelo y quién lo usa.

**Suposiciones.**
- Un médico líder participa en la definición. *Implicación:* sin él, las métricas pueden optimizar algo que no sirve clínicamente.
- Un falso negativo (no detectar enfermedad) es más grave que un falso positivo. *Implicación:* se prioriza el recall por clase, aun si baja la precisión.
- Las clases del servicio pueden cambiar (ya ocurrió con ENFERMEDAD TERMINAL). *Implicación:* el diseño debe tolerar cambios de clases (sección 5).

**Métricas propuestas.** F1 macro y recall por clase, AUC-PR (más informativa que AUC-ROC con clases desbalanceadas), calibración de probabilidades, top-k para huérfanas, y métricas clínicas (tiempo hasta el diagnóstico y aceptación por los médicos).

**Tecnología.** Documento de requisitos versionado en Git. *Alternativa:* wiki o herramienta de gestión de tareas. *Razón:* lo que está en el repositorio se versiona junto al código y queda trazable.

**Salida.** Requisitos y métricas aprobados. **Criterio de salida.** Firma del líder clínico sobre las métricas y los umbrales mínimos.

**Estado.** Propuesta. En el repositorio, el umbral F1 macro mayor o igual a 0.80 está en `src/config.py` como valor de ejemplo, no como valor acordado con médicos.

### E1. Ingesta de datos

**Objetivo.** Obtener de forma automática y repetible los registros de pacientes con su diagnóstico.

**Suposiciones.**
- Las fuentes son historias clínicas electrónicas, laboratorio y registros de enfermedades raras (Orphanet). *Implicación:* cada fuente tiene formato propio y necesita su propio conector.
- Los datos reales no están disponibles para el ejercicio. *Implicación:* el repositorio **simula** pacientes con reglas clínicas y errores intencionales. El modelo aprende esas reglas, por lo que sus métricas no demuestran desempeño clínico real.
- La ingesta es por lotes programados, no en tiempo real. *Implicación:* un diagnóstico nuevo tarda hasta un ciclo en estar disponible para el modelo.

**Tecnología.**
| Elegida | Alternativas | Razón |
|---|---|---|
| Python con conectores por fuente; estándar HL7 FHIR para historias clínicas | Pipelines de ETL comerciales; carga manual de CSV | FHIR es el estándar de intercambio clínico, lo que evita conectores a la medida por cada hospital. Python se integra con el resto del pipeline |

**Salida.** Datos crudos inmutables (`data/raw/`). **Criterio de salida.** El lote llegó completo y se registró su fecha y origen.

**Estado.** Implementado con datos simulados en `src/ingesta.py` (5 000 pacientes, con ruido, faltantes, duplicados y errores de unidad).

### E2. Validación, anonimización y limpieza

**Objetivo.** Garantizar que solo datos válidos y anonimizados entren al entorno de ML.

**Suposiciones.**
- Los rangos clínicos válidos están definidos (temperatura entre 34 y 43 °C, dolor entre 0 y 10, días entre 0 y 3650). *Implicación:* un rango mal definido elimina casos reales extremos, que justamente son los más informativos.
- Las temperaturas mayores a 45 son °F. *Implicación:* se convierten en lugar de descartarse. Si otra fuente usa otra unidad, hay que ampliar la regla.
- Los faltantes se imputan con la mediana dentro del pipeline del modelo. *Implicación:* entrenamiento y producción tratan los faltantes igual, pero la mediana puede ocultar el patrón de por qué falta el dato.

**Tecnología.**
| Elegida | Alternativas | Razón |
|---|---|---|
| Great Expectations (reglas de calidad como pruebas), Microsoft Presidio (anonimización), pandas | Validación escrita a mano; pandera | Great Expectations genera reportes legibles por personas no técnicas y se integra con CI. Presidio detecta identificadores personales también en texto libre |

**Salida.** `data/processed/` y un reporte de cuántos registros se eliminaron o corrigieron por regla. **Criterio de salida.** Si un lote supera un porcentaje máximo de rechazo (a definir con el hospital), se detiene y genera una alerta.

**Estado.** Limpieza implementada en `src/limpieza.py` con reporte en `reports/limpieza_reporte.json`. La anonimización no aplica a datos simulados y queda como propuesta.

### E3. Análisis exploratorio y variables

**Objetivo.** Entender la distribución de los datos y decidir cómo modelarlos.

**Suposiciones.**
- El desbalance de clases es esperable y es mayor en enfermedades huérfanas. *Implicación:* no se usa accuracy como métrica principal.
- Las fronteras entre estados son umbrales sobre las variables. *Implicación:* favorece modelos de árboles.

**Tecnología.** pandas y matplotlib. *Alternativas:* ydata-profiling, notebooks. *Razón:* los scripts de EDA se ejecutan dentro del pipeline y dejan evidencia en `reports/`, mientras que un notebook no es repetible de forma automática.

**Para huérfanas (propuesta).** Codificar síntomas con terminología HPO y CIE-10, de modo que enfermedades distintas se comparen por fenotipo.

**Salida.** `reports/eda_resumen.txt` y figuras. **Criterio de salida.** Se documenta el desbalance y se eligen las estrategias de modelado.

**Estado.** Implementado en `src/eda.py`.

### E4. Modelado

**Objetivo.** Entrenar modelos candidatos y elegir el mejor con evidencia.

**Estrategia dual según volumen de datos:**

| Caso | Modelos | Razón |
|---|---|---|
| Comunes | Regresión logística (línea base), árbol de decisión, Random Forest, gradient boosting (XGBoost o LightGBM) | Rinden bien en datos tabulares y son explicables con SHAP |
| Huérfanas | Transferencia de aprendizaje desde las comunes, similitud de fenotipo con perfiles de Orphanet y HPO, sobremuestreo (SMOTE) con revisión experta, reglas expertas combinadas con el modelo | Con decenas de casos, un modelo entrenado solo con esos datos sobreajusta |
| Ensamble | Un modelo general prioriza riesgo y modelos especializados afinan la sospecha. Si la incertidumbre es alta, el sistema responde "remitir a especialista" | Evita dar un diagnóstico con falsa seguridad |

**Suposiciones.**
- Se pueden obtener perfiles de síntomas por enfermedad desde Orphanet y HPO con licencia compatible. *Implicación:* si no, se pierde la principal fuente de conocimiento para huérfanas.
- Se usa `class_weight="balanced"` para compensar el desbalance. *Implicación:* mejora el recall de clases minoritarias a costa de algo de precisión.
- Los hiperparámetros se buscan con validación cruzada, nunca con el conjunto de prueba. *Implicación:* el conjunto de prueba solo se usa una vez, al final.

**Tecnología.**
| Elegida | Alternativas | Razón |
|---|---|---|
| scikit-learn para línea base y modelos de árboles; XGBoost o LightGBM si hay suficientes datos; PyTorch solo para transferencia o few-shot | AutoML (por ejemplo PyCaret) | scikit-learn permite empaquetar el preprocesamiento y el modelo en un solo `Pipeline`, que es lo que se sirve en producción. AutoML sirve para explorar candidatos, pero el modelo final debe quedar reproducible y auditable |

**Salida.** Modelos candidatos con sus métricas. **Criterio de salida.** Se elige el de mejor F1 macro en validación cruzada y se pasa a E5.

**Estado.** Implementado parcialmente: tres candidatos (regresión logística, árbol, Random Forest) con validación cruzada estratificada de 5 particiones en `src/entrenamiento.py`. Las estrategias para huérfanas son propuesta.

### E5. Validación y puertas de calidad

**Objetivo.** Impedir que un modelo malo llegue al médico.

**Suposiciones.**
- Los casos de referencia representan casos clínicos reales aprobados por un médico. *Implicación:* si los casos de referencia son incorrectos, la puerta aprueba modelos equivocados.
- Hay datos suficientes para separar por paciente y por hospital. *Implicación:* si no, hay riesgo de fuga de información entre entrenamiento y prueba.

**Controles propuestos (todos deben pasar):**

| Control | Umbral |
|---|---|
| F1 macro en prueba | Mayor o igual a 0.80 (valor de ejemplo, a acordar en E0) |
| Recall por clase | Mínimo por clase, a acordar con los médicos |
| Prueba de humo | Los casos de referencia, uno por cada estado, deben dar el estado esperado |
| Equidad | Desempeño por subgrupos (edad, sexo, región) sin brechas mayores a un límite acordado |
| Campeón y desafiador | El modelo nuevo solo reemplaza al vigente si lo supera |
| Validación clínica | Un panel de médicos revisa una muestra de predicciones |

**Tecnología.** scikit-learn (métricas), pytest, Fairlearn, SHAP. *Razón:* pytest ya es el ejecutor de pruebas del CI/CD, por lo que las puertas de calidad se ejecutan en cada cambio.

**Salida.** `reports/metricas.json`, o error que detiene el pipeline. **Criterio de salida.** Todos los controles en verde.

**Estado.** Implementado: F1 macro mayor o igual a 0.80 y los 5 casos de referencia (`verificar_calidad` en `src/entrenamiento.py`). Pendientes: recall por clase, equidad, campeón y desafiador, validación clínica.

### E6. Seguimiento de experimentos, registro y versionado

**Objetivo.** Poder reconstruir cualquier modelo: con qué datos, código y parámetros se entrenó.

**Suposiciones.**
- Habrá varios entrenamientos y varias personas. *Implicación:* sin registro central se pierde la trazabilidad.
- El almacenamiento de datos versionados cumple la política de privacidad de la institución. *Implicación:* el almacenamiento remoto de DVC debe estar dentro de la infraestructura aprobada.

**Tecnología.**
| Qué se versiona | Elegida | Alternativas | Razón |
|---|---|---|---|
| Código | Git y GitHub | GitLab | Es lo que usa el equipo y el CI/CD |
| Datos | DVC | Git LFS; hash del archivo | DVC enlaza cada versión de datos con un commit de Git |
| Experimentos y modelos | MLflow (Tracking y Model Registry) | Weights and Biases | Código abierto, se puede alojar en la propia institución |
| Imágenes | ghcr.io (GitHub Packages) | Docker Hub | Se publica desde el mismo CI/CD, con etiquetas `latest` y `sha-<commit>` |

**Salida.** Modelo en estado *staging* con su versión, métricas y versión de datos. **Criterio de salida.** Solo un modelo aprobado en E5 pasa a *producción*.

**Estado.** Versión simple implementada: `models/modelo.joblib` y `models/metadatos.json` (versión, métricas, hash MD5 de los datos, versión de scikit-learn y semilla). MLflow y DVC son propuesta.

### E7. Integración y entrega continuas (CI/CD)

**Objetivo.** Que cada cambio se pruebe y publique de forma automática y trazable.

**Suposiciones.**
- La rama `main` está protegida: solo se cambia mediante pull request. *Implicación:* ningún cambio llega a producción sin pasar por el flujo definido.
- Los ejecutores de GitHub Actions bastan para entrenar y probar. *Implicación:* con datos grandes habría que usar ejecutores propios.

**Flujo (definido en `.github/workflows/workflow.yaml`):**

| Evento | Pasos |
|---|---|
| Pull request contra `main` | 1. Comenta "CI/CD en acción. Ejecutando tareas …" 2. Entrena el modelo (con puertas de calidad) y ejecuta `pytest` 3. Si todo pasa, comenta "CI/CD terminado con éxito." |
| Commit en `main` (merge de un PR) | 1. Vuelve a ejecutar las pruebas 2. Construye la imagen Docker (etapa `servicio`) y la publica en ghcr.io con las etiquetas `latest` y `sha-<commit>` |

**Tecnología.** GitHub Actions. *Alternativas:* Jenkins, GitLab CI. *Razón:* el código ya está en GitHub, no requiere servidor propio y se integra con GitHub Packages y con la protección de ramas.

**Salida.** Imagen publicada y lista para usar. **Criterio de salida.** Pruebas en verde.

**Estado.** Implementado.

### E8. Despliegue y servicio al médico

**Objetivo.** Que el médico obtenga una respuesta con el menor esfuerzo posible.

**Suposiciones.** Ver la decisión completa en la sección 4.

**Diseño.**
- Contenedor Docker multi-etapa: la etapa de entrenamiento genera el modelo y la etapa final solo lleva el modelo y el código de inferencia (más liviana y con menos superficie de ataque).
- API REST y página web con Flask servidos por gunicorn, usuario sin privilegios y `HEALTHCHECK`.
- Dependencias con versión fija, para que el modelo se cargue con la misma versión de scikit-learn con la que se entrenó.

| Ruta | Uso |
|---|---|
| `POST /predecir` | Predicción a partir de los tres valores clínicos |
| `GET /salud` | Servicio activo y modelo cargado |
| `GET /modelo/info` | Versión, algoritmo, métricas y hash de datos |
| `GET /estadisticas` y `GET /reporte` | Total por categoría, últimas 5 predicciones y fecha de la última |

**Estrategia de liberación (propuesta).** Modo *shadow* (el modelo nuevo predice en paralelo sin que el médico vea el resultado), luego *canary* (grupo pequeño de médicos) y después todos, con *rollback* a la imagen anterior (las etiquetas `sha-<commit>` lo permiten).

**Tecnología.** Docker, Flask, gunicorn. *Alternativas:* FastAPI (validación automática y documentación OpenAPI), Kubernetes para varios hospitales. *Razón:* Flask es suficiente para un servicio de una sola ruta de predicción. FastAPI es una mejora razonable si crece el número de rutas.

**Estado.** Implementado, excepto *shadow*, *canary* y autenticación. Probado en la nube con Cloud Run (sección 4.1).

### E9. Monitoreo

**Objetivo.** Detectar a tiempo que el servicio o el modelo dejaron de funcionar bien.

**Suposiciones.**
- Se guarda cada consulta (entradas, estado predicho, versión del modelo, fecha). *Implicación:* esos registros son datos clínicos y deben protegerse como tales.
- El diagnóstico confirmado llega con retraso, a veces de semanas. *Implicación:* el desempeño real se mide con retraso, y mientras tanto se vigila el drift como señal temprana.

| Qué se monitorea | Cómo | Alerta cuando |
|---|---|---|
| Data drift | Comparar la distribución de las entradas reales con la de entrenamiento (Evidently) | La divergencia supera un umbral acordado |
| Concept drift y desempeño real | Cruzar predicciones con diagnósticos confirmados | El recall o el F1 cae bajo el umbral de E5 |
| Equidad | Métricas por subgrupo | Una brecha supera el límite |
| Salud del servicio | `/salud`, latencia, errores (Prometheus y Grafana) | Servicio caído o latencia alta |
| Uso | `/estadisticas` y `/reporte` | Sirve para los médicos, no es una alerta |

**Estado.** Implementado: `logs/predicciones.csv`, `/estadisticas`, `/reporte`, `/salud`, `/modelo/info` y el `HEALTHCHECK`. Limitación conocida: el registro es un archivo CSV en un volumen, adecuado para un solo contenedor. Con varios contenedores o varios médicos usando el mismo servicio habría que migrar a una base de datos. Detección automática de drift y alertas son propuesta.

### E10. Retroalimentación y re-entrenamiento continuo (CT)

**Objetivo.** Que el modelo mejore con los casos nuevos, sobre todo los de enfermedades huérfanas, donde cada caso confirmado es muy valioso.

**Suposiciones.**
- Existe en el servicio una forma de que el médico confirme o corrija el diagnóstico. *Implicación:* hoy no existe en el repositorio y es la pieza que cierra el ciclo.
- Los casos nuevos pasan por E2 (validación y anonimización) igual que los demás.

**Disparadores del re-entrenamiento:**
1. Programado (por ejemplo, mensual).
2. Alerta de drift o caída de métricas (E9).
3. Llegada de nuevos casos de una enfermedad huérfana, o un cambio de clases (sección 5).

**Regla de control.** Un modelo re-entrenado vuelve a pasar por E5 y E6. Nunca llega a producción sin esa validación ni sin aprobación humana.

**Tecnología.** Para el piloto, un flujo de GitHub Actions con programación (`schedule`) que ejecuta el pipeline. *Alternativa:* Apache Airflow. *Razón:* con un solo hospital y una sola fuente, Airflow añade mantenimiento sin beneficio. Se justifica cuando haya varias fuentes con dependencias entre tareas.

**Estado.** Re-entrenamiento manual (`docker compose up -d --build`). El resto es propuesta.

---

## 4. Decisión de despliegue: local o nube

El enunciado permite dos modalidades: que el médico ejecute la solución en su computador, o que haga peticiones a un servicio alojado en la nube o en un servidor.

| Criterio | Local (Docker en el equipo del médico) | Servicio en la nube o servidor institucional |
|---|---|---|
| Privacidad | Los datos del paciente no salen del equipo | Los datos viajan por la red y se almacenan fuera del equipo, por lo que exigen cifrado, autenticación y acuerdos de tratamiento de datos |
| Recursos necesarios | Bajos para árboles y Random Forest. Pueden ser insuficientes para modelos de transferencia o few-shot | Escalables |
| Actualización del modelo | Cada médico debe descargar la nueva imagen | Se actualiza en un solo lugar |
| Consistencia | Puede haber médicos con versiones distintas | Todos usan la misma versión |
| Monitoreo central | Difícil: cada equipo guarda su propio registro | Sencillo: un solo punto de registro |
| Conectividad | No requiere internet para predecir | Requiere conexión estable |
| Costo | Prácticamente cero | Costo de infraestructura y operación |

**Decisión propuesta: modelo híbrido con una sola imagen.**
- La **misma imagen Docker** se publica en ghcr.io (E7). Quien tenga recursos y restricciones de privacidad la ejecuta localmente.
- Para una institución que quiera un punto único con monitoreo central, esa misma imagen se despliega en un servidor institucional o en un servicio de contenedores en la nube, detrás de HTTPS y con autenticación, y los médicos la consultan por API.
- Para los modelos más pesados de enfermedades huérfanas (E4), se propone alojarlos solo en la modalidad de servidor, y que el servicio local siga entregando la predicción básica.

**Razón.** Con la misma imagen no se mantienen dos desarrollos distintos, y se deja la decisión sobre dónde residen los datos en manos de cada institución. Esta recomendación depende de supuestos que se deben confirmar con el hospital piloto: el tamaño del modelo final, la conectividad disponible y la política de la institución sobre datos de pacientes.

### 4.1 Evidencia: despliegue en Google Cloud Run

Para comprobar la modalidad de servidor se desplegó la misma imagen Docker en Cloud Run (Google Cloud), con despliegue continuo desde GitHub. Las capturas están en [`docs/evidencias/`](evidencias/).

**Configuración utilizada**

| Parámetro | Valor |
|---|---|
| Servicio | `prediccion-enfermedades-mlops-u2` |
| Región | `europe-west1` (Bélgica) |
| Origen | Despliegue continuo desde un repositorio de GitHub, con Cloud Build |
| Repositorio conectado | `NickyDark1/prediccion_enfermedades-mlops-U2` |
| Rama que dispara el despliegue | `main` (expresión regular `^main$`) |
| Tipo de compilación | Dockerfile, ubicado en `/Dockerfile` |
| Puerto del contenedor | 5000, el mismo del `Dockerfile` |
| Autenticación | Acceso público, sin autenticación |
| Facturación | Basada en solicitudes, dentro del nivel gratuito |

**Pasos realizados**

1. En Cloud Run, sección Servicios, elegir **Implementar contenedor** y la opción **Implementar continuamente a partir de un repositorio**, con **Cloud Build** y proveedor **GitHub** (captura 01).
2. Pulsar **Configuración con Cloud Build**, autorizar a GitHub y seleccionar el repositorio (captura 02).
3. En la configuración de compilación indicar la rama `^main$`, el tipo **Dockerfile** y la ubicación `/Dockerfile`, y pulsar **Guardar** (captura 03).
4. Escribir el nombre del servicio, dejar la región `europe-west1`, permitir el acceso público y pulsar **Crear**.
5. Esperar a que los tres pasos del estado (creando servicio, creando activador de Cloud Build y compilando e implementando) aparezcan como completados (capturas 04 y 05).
6. Abrir la URL del servicio y probar el formulario y la ruta `/reporte` (capturas 06 y 07).

**Cómo funciona el flujo.** Cada push a `main` activa Cloud Build, que ejecuta el `Dockerfile` completo: entrena el modelo, aplica las puertas de calidad y construye la imagen de la última etapa (`servicio`). Luego Cloud Run crea una revisión nueva y le asigna el 100 % del tráfico cuando está lista. Mientras se compila, la primera revisión usa una imagen de relleno (`placeholder`) de Google, y por eso en la captura 04 aparece una imagen que no es la del proyecto.

**Resultado verificado.** El formulario predijo ENFERMEDAD CRÓNICA para 42 °C, 60 días de síntomas y dolor 8, con probabilidad de 76,7 %. El reporte registró esa predicción. La versión del modelo (`20261201041019`) coincide con la fecha del build, lo que confirma que el entrenamiento ocurrió dentro de Cloud Build.

| Captura | Contenido |
|---|---|
| [01](evidencias/01_crear_servicio.png) | Creación del servicio con despliegue continuo desde GitHub |
| [02](evidencias/02_seleccion_repositorio.png) | Selección del repositorio |
| [03](evidencias/03_configuracion_compilacion.png) | Rama, tipo de compilación y Dockerfile |
| [04](evidencias/04_creando_servicio.png) | Servicio en creación, con la compilación activa y la imagen de relleno |
| [05](evidencias/05_servicio_desplegado.png) | Build completado, URL pública y revisión con el 100 % del tráfico |
| [06](evidencias/06_formulario_prediccion.png) | Predicción desde el formulario web |
| [07](evidencias/07_reporte_predicciones.png) | Reporte de predicciones |
| [08](evidencias/08_lista_servicios.png) | Servicio en estado correcto en la lista de Cloud Run |

**Limitaciones observadas, con su implicación**

| Limitación | Implicación | Mejora propuesta |
|---|---|---|
| El sistema de archivos de Cloud Run es temporal. El servicio escala a cero cuando no hay uso, y puede haber varias instancias | El archivo `logs/predicciones.csv` se pierde al reiniciar o apagarse la instancia, y cada instancia tendría su propio registro. El reporte puede mostrar menos predicciones de las reales | Guardar el registro en una base de datos (por ejemplo Firestore o Cloud SQL) |
| El acceso es público | Cualquier persona con la URL puede consultar el modelo y ver el reporte | Exigir autenticación antes de usar datos clínicos reales |
| La región es `europe-west1` | Mayor latencia desde Colombia y posibles restricciones de residencia de datos | Elegir una región más cercana o la que exija la institución |
| Cloud Build construye su propia imagen | Es independiente de la imagen que publica GitHub Actions en ghcr.io | Ver la nota siguiente |
| El despliegue sigue al repositorio conectado, que es el de la cuenta `NickyDark1` | Los cambios en otro repositorio no activan un despliegue | Mantener un solo repositorio como fuente oficial |

**Relación con el CI/CD de GitHub Actions.** Hay dos caminos de entrega que no se conocen entre sí. GitHub Actions ejecuta las pruebas y publica la imagen en ghcr.io para quien quiera usarla de forma local. Cloud Build construye otra imagen desde el código para el servicio en la nube. Si se quiere un único flujo, el paso final de GitHub Actions puede desplegar en Cloud Run la imagen ya probada y publicada, en lugar de compilar de nuevo.

---

## 5. Gestión de cambios de requisitos

El proyecto ya vivió un cambio real: los médicos pidieron una quinta categoría, ENFERMEDAD TERMINAL. En un entorno de producción, agregar una clase implica:

| Qué se afecta | Qué hay que hacer |
|---|---|
| Datos | Etiquetar casos de la nueva clase. Si no hay casos, la clase no se puede entrenar |
| Modelo | Re-entrenar y volver a pasar E5 |
| Pruebas y casos de referencia | Añadir un caso para la nueva clase, para que la prueba de humo cubra las cinco |
| API | Mantener compatibilidad: quien consuma `/predecir` recibe un estado nuevo. Se recomienda versionar la API si el cambio rompe a los consumidores |
| Estadísticas | El reporte debe incluir la nueva categoría con valor 0 si no hay predicciones |
| Documentación | Actualizar README, `PROCESO_ML.md` y CHANGELOG |

El cambio se hace en una rama, con pull request, pasa por el CI/CD y queda registrado en el CHANGELOG. Esa es la trazabilidad que busca la protección de la rama `main`.

---

## 6. Seguridad, privacidad y cumplimiento

| Tema | Medida propuesta |
|---|---|
| Normativa | Ley 1581 de 2012 de protección de datos personales en Colombia (habeas data). Si hay datos de otros países, HIPAA o GDPR según el caso |
| Anonimización | Antes de entrar al entorno de ML (E2). Los datos de sesión de los médicos (`logs/`) también se tratan como sensibles |
| Consentimiento y ética | Aval del comité de ética del hospital piloto y consentimiento informado, antes de cualquier uso de datos reales |
| Acceso | Autenticación en el servicio, usuario sin privilegios dentro del contenedor, secretos en variables de CI/CD y nunca en el repositorio |
| Transporte | HTTPS en la modalidad de servidor |
| Trazabilidad | Registro de auditoría de cada consulta (quién, cuándo, qué versión del modelo) |
| Responsabilidad clínica | La herramienta es de apoyo. La interfaz debe mostrar siempre ese aviso |

---

## 7. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Resultados optimistas por usar datos simulados | Declararlo (ya está en el README) y no presentar las métricas como desempeño clínico |
| Sobreajuste en enfermedades huérfanas | Transferencia, conocimiento externo, validación leave-one-out y abstención |
| Sesgo contra grupos poco representados | Pruebas de equidad en E5 y vigilancia en E9 |
| Imagen publicada con un modelo defectuoso | Puertas de calidad y pruebas obligatorias antes de construir la imagen |
| Pérdida del registro de predicciones | Volumen persistente hoy. Base de datos si crece el uso |
| Médicos con versiones distintas del modelo (modalidad local) | Mostrar la versión en cada respuesta y en `/modelo/info`, y avisar cuando haya una imagen nueva |
| Dependencia de pocas personas | Documentación completa, flujo por pull requests y roles definidos |

---

## 8. Plan de ejecución, equipo y roles

El plan por fases de la propuesta original se mantiene. Las duraciones son orientativas.

| Fase | Duración | Alcance | Hito de salida |
|---|---|---|---|
| 0. Preparación | Meses 1 y 2 | Acuerdos de datos con un hospital piloto, aval ético, consentimiento, métricas acordadas (E0) | Datos disponibles y aprobados |
| 1. MVP de enfermedades comunes | Meses 3 a 5 | E1 a E8 con datos reales, servicio en modo *shadow* | El modelo supera la línea base en *shadow* |
| 2. Enfermedades huérfanas | Meses 6 a 9 | Orphanet y HPO, ranking top-k, segundo hospital, validación externa | Validación clínica aprobada |
| 3. Producción y operación | Meses 10 a 12 | *Canary*, monitoreo con alertas, re-entrenamiento automático (E9 y E10) | Ciclo completo funcionando |

**Regla de control.** Si una fase no alcanza su hito, se recorta alcance (por ejemplo, menos enfermedades) en lugar de avanzar sin validar.

| Rol | Responsabilidad |
|---|---|
| Líder clínico (médico) | Define el problema, valida etiquetas y resultados |
| Ingeniero de datos | E1 y E2: ingesta, anonimización, calidad y versionado |
| Científico de datos | E3 a E5: modelos, validación y métricas por clase y subgrupo |
| Ingeniero de MLOps | E6 a E10: CI/CD, despliegue, monitoreo y re-entrenamiento |
| Responsable de privacidad y cumplimiento | Sección 6 |

---

## 9. Qué está implementado y qué es propuesta

| Etapa | Estado en este repositorio | Dónde |
|---|---|---|
| E0 Requisitos | Propuesta | Este documento |
| E1 Ingesta | Implementada con datos simulados | `src/ingesta.py` |
| E2 Validación y limpieza | Limpieza implementada. Anonimización propuesta | `src/limpieza.py` |
| E3 EDA | Implementada | `src/eda.py` |
| E4 Modelado | Implementado para tres candidatos. Estrategias de huérfanas propuestas | `src/entrenamiento.py` |
| E5 Puertas de calidad | Implementadas parcialmente (F1 y casos de referencia) | `src/entrenamiento.py` |
| E6 Registro y versionado | Versión simple con JSON y hash MD5. MLflow y DVC propuestos | `models/metadatos.json` |
| E7 CI/CD | Implementada | `.github/workflows/workflow.yaml` |
| E8 Despliegue | Implementado y probado en Cloud Run (sección 4.1). *Shadow*, *canary* y autenticación propuestos | `Dockerfile`, `servicio/app.py`, `docs/evidencias/` |
| E9 Monitoreo | Implementado en uso y salud. Drift y alertas propuestos | `src/estadisticas.py`, `/estadisticas`, `/reporte` |
| E10 Re-entrenamiento | Manual. Automatización propuesta | `docker compose up -d --build` |

---

## 10. Glosario

| Término | Significado |
|---|---|
| Abstención | Respuesta "remitir a especialista" cuando el modelo no tiene suficiente certeza |
| AUC-PR | Área bajo la curva de precisión y sensibilidad, más informativa que la exactitud con clases poco frecuentes |
| Calibración | Que las probabilidades del modelo sean confiables: si dice 70 %, ocurre cerca del 70 % de las veces |
| Campeón y desafiador | El campeón es el modelo en uso. El desafiador solo lo reemplaza si demuestra ser mejor |
| *Canary* | Liberar primero a un grupo pequeño de usuarios para detectar problemas |
| CI/CD/CT/CM | Integración, entrega, entrenamiento y monitoreo continuos |
| Concept drift | Cambio en la relación entre síntomas y enfermedad |
| Data drift | Cambio en la distribución de los datos que llegan al modelo frente a los de entrenamiento |
| HL7 FHIR | Estándar internacional de intercambio de información clínica |
| HPO | *Human Phenotype Ontology*, vocabulario estandarizado de signos y síntomas |
| Orphanet | Base de conocimiento de referencia sobre enfermedades raras |
| *Rollback* | Volver a la versión anterior si la nueva falla |
| SHAP | Método que explica cuánto aportó cada variable a una predicción |
| *Shadow* | El modelo predice en producción, pero su resultado no se muestra al usuario |
| SMOTE | Técnica que crea ejemplos sintéticos de la clase minoritaria |
| Top-k | Verifica si el diagnóstico correcto aparece entre las k primeras sugerencias |
| Transferencia de aprendizaje | Reutilizar lo aprendido con muchos datos para un problema con pocos |
