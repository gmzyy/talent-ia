# 1. Imagen base ligera de Python
FROM python:3.10-slim

# 2. Configuración de entorno para logs limpios
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# 3. Directorio de trabajo dentro del contenedor
WORKDIR /app

# 4. Instalamos dependencias del sistema necesarias para compilar librerías de NLP
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# 5. Instalamos las librerías de Python
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 6. Descargamos el modelo de SpaCy para español (es_core_news_md)
RUN python -m spacy download es_core_news_md

# 7. Copiamos todo el código de tu proyecto STAICKA al contenedor
COPY . .

# 8. Exponemos el puerto de FastAPI
EXPOSE 8000

# 9. Comando para arrancar el servidor asíncrono
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]