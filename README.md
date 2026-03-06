<p align="center">
  <h1 align="center">🎯 STAICKA Talent Scout</h1>
  <p align="center">
    <strong>Motor de búsqueda de talento con IA — 100% on-premise</strong>
  </p>
  <p align="center">
    Analiza CVs en PDF, extrae información estructurada y rankea candidatos por relevancia semántica.
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/MongoDB_7-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/SpaCy-09A3D5?style=for-the-badge&logo=spacy&logoColor=white" alt="SpaCy" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Python_3.10-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
</p>

---

## 📋 Descripción

**STAICKA Talent Scout** es un sistema integral de reclutamiento inteligente que utiliza procesamiento de lenguaje natural (NLP) para analizar currículums y encontrar al candidato ideal.

### ✨ Características principales

| Feature | Descripción |
|---------|-------------|
| 📄 **Extracción de PDF** | Extrae texto de CVs en PDF usando PyMuPDF |
| 🧠 **NLP Engine** | Motor de procesamiento con SpaCy para español (`es_core_news_md`) |
| 🔍 **Detección de skills** | Diccionario técnico de ~60 patrones (lenguajes, frameworks, DevOps, herramientas) |
| 📊 **Scoring semántico** | Rankeo ponderado por sección del CV (experiencia, educación, habilidades) |
| 🌐 **Dashboard interactivo** | Frontend moderno con Next.js 15, Tailwind CSS 4 y Framer Motion |
| 🔒 **100% On-Premise** | Sin APIs externas — toda la inteligencia corre localmente |

---

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Compose                       │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Frontend   │  │   Backend    │  │   MongoDB    │  │
│  │   Next.js    │──│   FastAPI    │──│    7.0       │  │
│  │  :3002       │  │  :8000       │  │  :27017      │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                       ┌──────────────┐  │
│                                       │Mongo Express │  │
│                                       │  :8081       │  │
│                                       └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 🛠️ Tech Stack

### Backend (`Talent-Scout/`)
| Tecnología | Uso |
|------------|-----|
| **FastAPI** | API REST asíncrona |
| **SpaCy** | NLP y extracción de entidades |
| **PyMuPDF** | Lectura de PDFs |
| **Motor** | Driver async para MongoDB |
| **Pydantic** | Validación de datos |
| **Uvicorn** | Servidor ASGI |

### Frontend (`talent-front/`)
| Tecnología | Uso |
|------------|-----|
| **Next.js 15** | Framework React con SSR |
| **React 19** | UI Library |
| **Tailwind CSS 4** | Estilos utilitarios |
| **Framer Motion** | Animaciones fluidas |
| **Lucide React** | Iconografía |
| **TypeScript** | Tipado estático |

### Infraestructura
| Tecnología | Uso |
|------------|-----|
| **Docker & Compose** | Contenerización multi-servicio |
| **MongoDB 7.0** | Base de datos NoSQL |
| **Mongo Express** | Admin UI para MongoDB |
| **GitHub Actions** | CI/CD (lint, build, Docker) |

---

## 🚀 Inicio Rápido

### Prerrequisitos

- [Docker](https://docs.docker.com/get-docker/) y Docker Compose
- Git

### 1. Clonar el repositorio

```bash
git clone https://github.com/gmzyy/talent-ia.git
cd talent-ia
```

### 2. Configurar variables de entorno

```bash
# Backend
cp Talent-Scout/.env.example Talent-Scout/.env

# Frontend
cp talent-front/.env.example talent-front/.env.local
```

### 3. Levantar con Docker Compose

```bash
docker-compose up --build
```

### 4. Acceder a los servicios

| Servicio | URL |
|----------|-----|
| 🌐 **Frontend** | [http://localhost:3002](http://localhost:3002) |
| ⚡ **API Docs** | [http://localhost:8000/docs](http://localhost:8000/docs) |
| 🔍 **API Health** | [http://localhost:8000/health](http://localhost:8000/health) |
| 🗄️ **Mongo Express** | [http://localhost:8081](http://localhost:8081) |

---

## 💻 Desarrollo Local (sin Docker)

### Backend

```bash
cd Talent-Scout
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download es_core_news_md
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Frontend

```bash
cd talent-front
npm install
npm run dev
```

---

## 📁 Estructura del Proyecto

```
talent-ia/
├── .github/
│   └── workflows/
│       └── main.yml            # CI/CD pipeline
├── Talent-Scout/               # 🐍 Backend (FastAPI)
│   ├── app/
│   │   ├── config.py           # Configuración con pydantic-settings
│   │   ├── database.py         # Conexión async a MongoDB
│   │   ├── engine.py           # 🧠 Motor NLP principal
│   │   ├── models/             # Modelos Pydantic
│   │   ├── routes/             # Endpoints de la API
│   │   └── services/           # Lógica de negocio
│   ├── main.py                 # Entrypoint de la aplicación
│   ├── requirements.txt
│   ├── Dockerfile
│   └── .env.example
├── talent-front/               # ⚛️  Frontend (Next.js)
│   ├── app/                    # App Router de Next.js
│   ├── components/             # Componentes React
│   ├── lib/                    # Utilidades y API client
│   ├── types/                  # Tipos TypeScript
│   ├── public/                 # Assets estáticos
│   ├── Dockerfile
│   └── .env.example
├── docker-compose.yml          # Orquestación multi-servicio
├── .gitignore
└── README.md
```

---

## 🔌 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/` | Info del servicio |
| `GET` | `/health` | Estado de salud |
| `GET` | `/docs` | Documentación Swagger |
| `POST` | `/candidates/upload` | Subir CV en PDF |
| `GET` | `/candidates` | Listar candidatos |
| `GET` | `/candidates/{id}` | Detalle de candidato |

---

## 🧠 Motor NLP — Cómo funciona

```mermaid
graph LR
    A[📄 PDF Upload] --> B[Extracción de texto]
    B --> C[Detección de secciones]
    C --> D[Extracción de skills]
    D --> E[NER con SpaCy]
    E --> F[Scoring ponderado]
    F --> G[📊 Ranking de candidatos]
```

1. **Extracción de PDF** — PyMuPDF convierte el PDF a texto plano
2. **Detección de secciones** — Regex identifica secciones del CV (experiencia, educación, etc.)
3. **Detección de skills** — Diccionario de ~60 patrones técnicos categorizados
4. **Extracción de entidades** — SpaCy NER identifica nombres, organizaciones, ubicaciones
5. **Scoring ponderado** — Cada skill se pondera según la sección donde aparece
6. **Ranking** — Los candidatos se ordenan por relevancia semántica

---

## ⚙️ Variables de Entorno

### Backend (`Talent-Scout/.env`)

| Variable | Descripción | Default |
|----------|-------------|---------|
| `MONGO_URI` | URI de conexión a MongoDB | `mongodb://admin:password@localhost:27017` |
| `MONGO_DB_NAME` | Nombre de la base de datos | `talent_scout` |
| `SPACY_MODEL` | Modelo de SpaCy a utilizar | `es_core_news_md` |
| `HOST` | Host del servidor | `0.0.0.0` |
| `PORT` | Puerto del servidor | `8000` |

### Frontend (`talent-front/.env.local`)

| Variable | Descripción | Default |
|----------|-------------|---------|
| `NEXT_PUBLIC_API_URL` | URL de la API backend | `http://localhost:8000` |

---

## 🔄 CI/CD

El proyecto incluye un pipeline de GitHub Actions (`main.yml`) que ejecuta:

1. **Frontend**: Lint → Build
2. **Backend**: Install → SpaCy model download
3. **Docker**: Build de imágenes (solo en push a `main`)

---

## 👥 Equipo

**STAICKA** — Desarrollo de soluciones inteligentes de reclutamiento.

---

## 📄 Licencia

Este proyecto es software propietario. Todos los derechos reservados.
