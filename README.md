# Stack de IA local

Entorno con Docker Compose para crear flujos con modelos de lenguaje en la propia máquina.

| Servicio | Función | Puerto |
|---|---|---|
| n8n | Automatización de flujos | 5678 |
| Qdrant | Base de datos vectorial | 6333 |
| Ollama | Modelos de lenguaje locales | 11434 |

```bash
cp .env.example .env   # complete las claves
docker compose up -d
```
`docker.yml` es una variante que levanta solo n8n.
