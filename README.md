# Pipeline DataOps — Detección de fraude con tarjetas de crédito

[![CI](https://github.com/risaavedraf/Gestion_de_datos_para_ia/actions/workflows/ci.yml/badge.svg)](https://github.com/risaavedraf/Gestion_de_datos_para_ia/actions/workflows/ci.yml)

## Resumen

Proyecto académico de **ITY1101 Gestión de Datos para IA** (Duoc UC, 2026) que prepara transacciones con tarjeta de crédito para análisis y detección de fraude. El flujo cubre ingesta, limpieza, validación, carga a PostgreSQL, entrenamiento de modelos y un dashboard web.

El repositorio incluye un modelo preentrenado (`models/best_model.joblib`) y el informe de evaluación en [`reports/evaluation_report.json`](reports/evaluation_report.json).

**Stack:** Python 3.11, FastAPI, pandas, scikit-learn, XGBoost, PostgreSQL 15, HTML/CSS/JavaScript, Chart.js, Docker y GitHub Actions.

## Métricas de evaluación

Valores tomados de [`reports/evaluation_report.json`](reports/evaluation_report.json), evaluados el `2026-06-19T05:24:17.814617` sobre `110712` muestras de prueba.

| Métrica | Valor |
|---------|-------|
| Accuracy | 0.9976 |
| Precision | 0.3908 |
| Recall | 0.788 |
| F1-score | 0.5225 |
| F2-score | 0.6549 |
| ROC AUC | 0.9953 |
| Umbral de decisión | 0.414 |
| Mejor F1 en test | 0.6744 |

Matriz de confusión del mismo informe: TN `110302`, FP `226`, FN `39`, TP `145`.

Según [`models/model_metadata.json`](models/model_metadata.json), el modelo seleccionado es **RandomForest**, comparado con LogisticRegression y XGBClassifier. El entrenamiento usó `376419` muestras y `13` características. La selección se hace por F2 (`scoring: "f2"`).

## Arquitectura

Arquitectura Lakehouse con capas Bronze, Silver y Gold, persistencia en PostgreSQL y un pipeline de machine learning.

```
CSV → Bronze → Silver → Gold → PostgreSQL → Dashboard
                   │
                   ▼
             Pipeline ML
        (entrenar → predecir)
```

| Capa | Propósito |
|------|-----------|
| **Bronze** | Ingesta del CSV, checksum y metadatos |
| **Silver** | Limpieza, conversión de tipos, enmascarado de tarjeta y columnas derivadas |
| **Gold** | Validación estructural y semántica; registros rechazados aparte |
| **PostgreSQL** | Almacenamiento persistente con integridad referencial |
| **ML** | Ingeniería de características, entrenamiento e inferencia |

La descripción de capas también aparece en el dashboard ([`frontend/README.md`](frontend/README.md)) y en el [informe técnico](Informe_EV2_ITY1101_Credit_Card_Fraud_DataOps_.pdf).

## Stack tecnológico

- **Backend:** Python 3.11, FastAPI, pandas, scikit-learn, XGBoost
- **Base de datos:** PostgreSQL 15
- **Frontend:** HTML, CSS, JavaScript, Chart.js
- **Infraestructura:** Docker, GitHub Actions
- **Arquitectura:** Lakehouse (Bronze/Silver/Gold)

Las dependencias de Python están en [`requirements.txt`](requirements.txt). La imagen Docker usa `python:3.11-slim`. CI ejecuta las pruebas con Python 3.11.

## Puesta en marcha

### Requisitos

- Python 3.11
- PostgreSQL, si se va a cargar la base o usar los endpoints SQL
- Docker y Docker Compose, para el arranque en contenedores

El CSV de origen **no se versiona**. Debe colocarse en `Data/bronze/02_fraudTest.csv`. El diccionario de columnas está en [`Data/01_Metadata.txt`](Data/01_Metadata.txt). Más detalle de capas y archivos locales: [`Data/README.md`](Data/README.md).

Si no hay CSV, se puede generar un conjunto sintético con:

```bash
ALLOW_SYNTHETIC_SEED=true python backend/seed.py
```

Ese script exige `ALLOW_SYNTHETIC_SEED=true` cuando falta el CSV; si la variable no está definida, termina con error.

### Ejecución local

```bash
# Dependencias
pip install -r requirements.txt

# Variables de entorno (ajustar DATABASE_URL y ADMIN_API_TOKEN)
cp .env.example .env

# Pipeline con muestra
python main.py --full --sample 5000

# Entrenamiento (requiere datos en Gold)
python main.py --train

# Predicción de ejemplo sobre el conjunto de prueba
python main.py --predict

# Dashboard y API
python main.py --serve
# Dashboard: http://localhost:8000
# Documentación OpenAPI: http://localhost:8000/docs
```

Si PostgreSQL no está disponible, `python main.py --full` omite la carga y continúa. El dashboard puede servir el modelo ya incluido en `models/`.

Los endpoints de pipeline, entrenamiento y predicción por lote piden el encabezado `Authorization: Bearer <ADMIN_API_TOKEN>`.

Etapas sueltas:

```bash
python run_stage.py bronze --sample 5000
python run_stage.py silver --sample 5000
python run_stage.py gold --sample 5000
python run_stage.py load --sample 5000
```

### Docker

`docker-compose.yml` lee el archivo `.env` (`env_file`). Hay que crearlo antes de levantar los servicios.

```bash
cp .env.example .env
docker-compose up -d
# Abrir http://localhost:8000
```

Compose publica la aplicación en el puerto `8000` y PostgreSQL 15 en el `5432`. El `DATABASE_URL` del servicio `app` apunta a la base local del compose.

### Pruebas

```bash
python -m pytest backend/tests/ -v --tb=short
```

Las pruebas de endpoints SQL se omiten si PostgreSQL no responde. Detalle en [`backend/tests/README.md`](backend/tests/README.md).

## Documentación

| Documento | Descripción |
|-----------|-------------|
| [Backend](backend/README.md) | API y módulos del pipeline |
| [Frontend](frontend/README.md) | Secciones del dashboard |
| [Datos](Data/README.md) | Capas Bronze/Silver/Gold y política de archivos locales |
| [Diccionario de columnas](Data/01_Metadata.txt) | Nombres, tipos y descripciones del CSV |
| [Modelos](models/README.md) | Artefactos y uso del pipeline ML |
| [Metadatos del modelo](models/model_metadata.json) | Tipo de modelo, CV y características |
| [Informe de evaluación](reports/evaluation_report.json) | Métricas, matriz de confusión y curvas |
| [Pruebas](backend/tests/README.md) | Cómo ejecutar pytest |
| [CI/CD](.github/workflows/README.md) | Workflows de GitHub Actions |
| [Informe técnico](Informe_EV2_ITY1101_Credit_Card_Fraud_DataOps_.pdf) | Informe de la evaluación parcial |
| [Variables de entorno](.env.example) | Plantilla de configuración local |

## Integración continua

El workflow [CI](.github/workflows/ci.yml) instala dependencias, ejecuta pytest y comprueba que la aplicación FastAPI importa. El repositorio también incluye el workflow [Deploy to Render](.github/workflows/deploy.yml). Las instrucciones de este README cubren la ejecución local y con Docker.

## Equipo

- Roberto Armijo
- Miguel Calderón
- Ricardo Saavedra

## Licencia

Proyecto académico — ITY1101 Gestión de Datos para IA, Duoc UC 2026.
