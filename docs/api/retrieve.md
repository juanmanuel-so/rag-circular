# POST /retrieve 🔒

Solo búsqueda: devuelve los fragmentos más similares a la consulta, **sin llamar al LLM**. Pensada para otros servicios de la plataforma (p. ej. `rag-empresas`) que combinan la información pública con la de cada empresa y generan su propia respuesta.

- **Auth:** cabecera `X-API-Key`
- **Content-Type:** `application/json`
- La consulta **no se registra** en logs ni en la base: puede contener datos de la empresa que pregunta.

## Body

| Campo | Tipo | Obligatorio | Por defecto | Restricciones |
|---|---|---|---|---|
| `query` | string | sí | — | 3–2000 caracteres |
| `top_k` | integer | no | `5` | 1–20 |

## Respuesta `200`
```json
{
  "chunks": [
    {
      "document": "normativa/ley-rep.pdf",
      "page": 12,
      "chunk_index": 31,
      "score": 0.8123,
      "content": "Artículo 9.- Los productores de envases... (fragmento completo)",
      "url": "https://piec.ulagos.cl/files/normativa/ley-rep.pdf?exp=1795104000&sig=3f1c…"
    }
  ]
}
```

Mismos campos que `sources` de [`/ask`](ask.md), salvo que `content` es el fragmento completo (no un extracto de 350 caracteres). Lista vacía si no hay documentos indexados.

## Errores

| Código | Causa |
|---|---|
| `401` | `X-API-Key` ausente o incorrecta |
| `422` | `query` o `top_k` fuera de rango |

## Ejemplo
```bash
curl -X POST http://localhost:8000/retrieve \
  -H "Content-Type: application/json" \
  -H "X-API-Key: TU_RAG_API_KEY" \
  -d '{"query":"almacenamiento de residuos peligrosos","top_k":5}'
```
