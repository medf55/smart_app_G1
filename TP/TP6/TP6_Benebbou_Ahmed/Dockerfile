# Image de MaintAI : le code et ses bibliothèques, sans les données ni le modèle.
# Construire : docker build -t maintai:0.4.0 .

# La même version de Python que sur nos PC
FROM python:3.11-slim

WORKDIR /app

# Les bibliothèques avant le code : cette étape lente reste en cache quand seul le code change
COPY requirements-docker.txt .
RUN pip install --no-cache-dir -r requirements-docker.txt

COPY maintai ./maintai
COPY ui ./ui

# Le modèle et les données arrivent au lancement, dans ces dossiers (volumes)
ENV MAINTAI_MODELS_DIR=/app/models \
    MAINTAI_DATA_PATH=/app/data/sensors.csv

EXPOSE 8000
# 0.0.0.0 : avec 127.0.0.1, l'API ne serait joignable que depuis l'intérieur du conteneur
CMD ["uvicorn", "maintai.api.main:app", "--host", "0.0.0.0", "--port", "8000"]
