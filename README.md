# Stack de IA local

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)

Entorno para crear flujos con modelos de lenguaje en la propia máquina, sin enviar datos a servicios externos de IA. Sirve como base para experimentar con asistentes y búsqueda sobre documentos (RAG).

```mermaid
flowchart LR
    U([Usuario]) --> N[n8n :5678<br>flujos]
    N --> O[Ollama :11434<br>modelos de lenguaje]
    N --> Q[(Qdrant :6333<br>vectores)]
```

| Servicio | Función | Datos persistentes |
|---|---|---|
| n8n | Orquesta los flujos | `./n8n-config`, `./files` |
| Qdrant | Guarda y busca vectores | `./qdrant_data` |
| Ollama | Ejecuta los modelos | volumen `ollama_data` |

## Puesta en marcha
```bash
cp .env.example .env          # complete las claves
docker compose up -d
docker compose exec ollama ollama pull llama3.2
```
Luego abra http://localhost:5678. Desde n8n, los otros servicios se alcanzan como `http://ollama:11434` y `http://qdrant:6333`.

`docker.yml` es una variante que levanta solo n8n.
