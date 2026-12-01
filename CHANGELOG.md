# CHANGELOG

Registro de los cambios de la propuesta de pipeline de MLOps y de la solución asociada, desde la propuesta original de la semana 1 hasta la reestructuración actual. Sigue el formato de [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Cada cambio indica la etapa afectada y el motivo.

Versiones:

| Versión | Corresponde a | Documento de referencia |
|---|---|---|
| 1.0.0 | Semanas 1 y 2: propuesta original de pipeline e imagen de Docker | [`docs/historico/pipeline_semana1.md`](docs/historico/pipeline_semana1.md) |
| 1.1.0 | Semanas 3 y 4: repositorio en GitHub, nuevos requerimientos y GitHub Actions | Historial de ramas y pull requests (README, sección "Ramas y pull requests") |
| 2.0.0 | Reestructuración del pipeline (esta entrega) | [`docs/PIPELINE_MLOPS.md`](docs/PIPELINE_MLOPS.md) |

---

## [2.0.0] - Reestructuración del pipeline

### Resumen

La propuesta original describía el pipeline en tres fases (Diseño, Desarrollo, Operaciones) con tecnologías sugeridas. La versión 2.0.0 conserva esa base y la ajusta con lo aprendido en las unidades posteriores: control de versiones con ramas y pull requests, CI/CD con GitHub Actions, publicación de la imagen en un registro, y los dos requerimientos nuevos de los médicos. Además, agrega lo que la propuesta original no detallaba: suposiciones por etapa, justificación de tecnologías, decisión de despliegue y estado de implementación.

### Comparación por etapa

| Etapa | Propuesta original (1.0.0) | Propuesta actual (2.0.0) | Motivo del cambio |
|---|---|---|---|
| Estructura | 3 fases con 6 columnas: Diseño, Datos, Modelos, Validación, Despliegue, Monitoreo | 11 etapas numeradas (E0 a E10), cada una con la misma ficha: objetivo, suposiciones, tecnología, entradas y salidas, criterio de salida y estado | Que cada etapa se pueda ejecutar sin interpretación, como pide la rúbrica |
| Salida del modelo | 4 estados: NO ENFERMO, LEVE, AGUDA, CRÓNICA | 5 estados: se agrega ENFERMEDAD TERMINAL, y para huérfanas una lista top-k | Requerimiento de los médicos de la semana 3 |
| Suposiciones | Mencionadas de forma dispersa en las restricciones | Tabla de suposiciones por etapa, con la implicación de que no se cumplan | Pedido explícito de la reestructuración |
| Tecnologías | Lista por etapa sin comparación | Cada tecnología con alternativas descartadas y razón de la elección | Pedido explícito de la reestructuración |
| Despliegue | "Docker, con opción de Kubernetes o servidor on-premise". El médico lo ejecuta localmente | Decisión argumentada local vs nube (sección 4): una sola imagen, modalidad local por defecto y modalidad de servidor para instituciones | La restricción del enunciado permite ambas modalidades |
| CI/CD | "Pruebas automáticas, construir y publicar imagen" de forma general | Flujo concreto con dos eventos: pull request contra `main` (comentario de inicio, pruebas, comentario de cierre) y commit en `main` (pruebas, construcción y publicación en ghcr.io con etiquetas `latest` y `sha-<commit>`) | Implementado en la semana 4 en `.github/workflows/workflow.yaml` |
| Control de versiones | Git mencionado como versionado de código | Rama `main` protegida, cambios solo por pull request, una rama por requerimiento | Buena práctica aplicada en la semana 3, da trazabilidad |
| Registro de imágenes | "Registro de imágenes" sin nombre | GitHub Packages (ghcr.io) | Elegido por integrarse con el mismo CI/CD |
| Monitoreo | Drift, rendimiento real, equidad y salud del servicio | Se agrega el reporte de uso para médicos (`/estadisticas` y `/reporte`: total por categoría, últimas 5 predicciones, fecha de la última) y se aclara qué está implementado y qué no | Requerimiento de los médicos de la semana 3 |
| Pruebas | Pruebas de datos, de modelo, de equidad y validación clínica, descritas de forma general | Se distingue lo implementado (6 pruebas con pytest, puertas de calidad) de lo propuesto (equidad, campeón y desafiador, validación clínica) | Evitar presentar como hecho lo que es propuesta |
| Cambios de requisitos | No contemplado | Sección 5: qué se afecta al agregar una categoría y cómo se gestiona por rama, pull request y CHANGELOG | Se vivió en el proyecto con ENFERMEDAD TERMINAL |
| Seguridad y cumplimiento | Restricciones y seguridad en secciones separadas | Sección 6 única, con medida propuesta por tema | Mayor claridad |
| Riesgos | No incluido | Sección 7: riesgos y mitigaciones | Que un equipo de ML pueda decidir con información completa |
| Re-entrenamiento | Disparadores programado, por alerta y por casos nuevos, con Airflow | Se mantienen los disparadores y se propone un flujo programado de GitHub Actions para el piloto, dejando Airflow para cuando haya varias fuentes | Evitar infraestructura innecesaria con una sola fuente |
| Plan por fases y roles | 4 fases y 5 roles | Se mantienen | Sin cambios |
| Estado de implementación | Sección "Implementación de referencia" con la tabla de la Parte 2 | Sección 9, con estado por etapa (implementada, parcial o propuesta) | Transparencia sobre el alcance real del repositorio |

### Added
- `docs/PIPELINE_MLOPS.md`: propuesta reestructurada con diagrama Mermaid, fichas por etapa, decisión local vs nube, gestión de cambios, seguridad, riesgos y estado de implementación.
- `docs/historico/`: propuesta original de la semana 1 y su diagrama, para poder comparar.
- `CHANGELOG.md`: este archivo.
- Sección "Propuesta de pipeline de MLOps" en el `README.md`.
- `docs/evidencias/`: 8 capturas del despliegue en Google Cloud Run.
- Sección 4.1 de `docs/PIPELINE_MLOPS.md` y sección 15 del `README.md`: despliegue en Cloud Run con despliegue continuo desde GitHub, configuración, pasos, resultado verificado y limitaciones.

### Changed
- `README.md`: se agrega la sección de la propuesta de pipeline y se actualiza el árbol de archivos.
- `PROCESO_ML.md`: las referencias a "la Parte 1" ahora enlazan a `docs/PIPELINE_MLOPS.md`, y se corrige la cantidad de casos de referencia (decía 4 y son 5).
- `docs/PIPELINE_MLOPS.md`: la etapa E8 y la tabla de la sección 9 indican que el servicio fue probado en Cloud Run.

### Not changed (a propósito)
- El código de `src/`, `servicio/`, `tests/`, el `Dockerfile` y el flujo de GitHub Actions no se modificaron en esta versión. La reestructuración es de la propuesta y su documentación.

### Pendiente (propuesto, no implementado)
- Estrategias para enfermedades huérfanas (transferencia, similitud de fenotipo, SMOTE con revisión experta, abstención).
- MLflow y DVC para experimentos, modelos y datos.
- Puertas de calidad de recall por clase y equidad.
- Detección de drift y alertas.
- Confirmación del diagnóstico por el médico dentro del servicio.
- Persistir el registro de predicciones fuera del contenedor (base de datos) y exigir autenticación en el servicio desplegado en la nube.
- Unificar el CI/CD: que GitHub Actions despliegue en Cloud Run la imagen ya probada, en lugar de que Cloud Build compile por separado.
- Restituir en `src/config.py` los tres casos de referencia extremos de la versión 1.0.0 (ver "Observaciones" en 1.1.0).

---

## [1.1.0] - Semanas 3 y 4: repositorio, nuevos requerimientos y CI/CD

### Added
- Repositorio en GitHub con la rama `main` protegida, ramas por requerimiento y pull requests (#1 a #7).
- **ENFERMEDAD TERMINAL** como quinta categoría (más de 180 días con síntomas y dolor mayor o igual a 8). Rama `nueva-categoria-terminal`.
- **Reporte de estadísticas** de las predicciones: total por categoría, últimas 5 y fecha de la última. Incluye `src/estadisticas.py`, las rutas `/estadisticas` y `/reporte` y la plantilla `reporte.html`. Rama `reporte-estadisticas`.
- **GitHub Actions** (`.github/workflows/workflow.yaml`): flujo para pull requests y para commits en `main`, con publicación de la imagen en ghcr.io. Rama `añadir-github-actions`.
- Pruebas unitarias en `tests/test_modelo.py` (6 pruebas) y `pytest.ini`.
- `requirements-test.txt`.

### Changed
- `README.md` unificado con el de la semana 2 y con la descripción del problema, el propósito del repositorio y la tabla de ramas.
- `src/config.py`: los casos de referencia pasan a ser 5, uno por estado.
- Integrantes agregados al README.

### Fixed
- Corrección de la publicación de la imagen en `main` (rama `corregir-publicacion-imagen`).
- Rutas corregidas en el README (rama `actualizar-readme`).

### Observaciones
- La versión 1.0.0 tenía 7 casos de referencia: 4 estados más 3 casos extremos. En 1.1.0 quedaron 5 casos (uno por estado, incluido TERMINAL) y los 3 casos extremos no se conservaron. Se recomienda restituirlos.
- Las pruebas de la versión 1.0.0 (`test_prediccion.py` y `test_servicio.py`) fueron sustituidas por `tests/test_modelo.py`.
- `requirements-dev.txt` de la versión 1.0.0 fue reemplazado por `requirements-test.txt`.

---

## [1.0.0] - Semanas 1 y 2: pipeline de MLOps e imagen de Docker

### Added
- Propuesta de pipeline en tres fases (Diseño, Desarrollo del modelo y Operaciones) con diagrama, tecnologías sugeridas por etapa, plan por fases, equipo y glosario.
- Estrategia dual para modelos: comunes (regresión logística, boosting, Random Forest) y huérfanas (transferencia, few-shot, SMOTE, bayesianos, reglas expertas, aprendizaje federado).
- Proyecto de referencia: ingesta simulada, limpieza, EDA, entrenamiento con validación cruzada, puertas de calidad, registro del modelo, servicio Flask, `Dockerfile` multi-etapa y `docker-compose.yml`.
- 4 estados de salida: NO ENFERMO, ENFERMEDAD LEVE, ENFERMEDAD AGUDA y ENFERMEDAD CRÓNICA.
- Documentación: `README.md`, `PROCESO_ML.md` y `PRUEBAS.md`.
