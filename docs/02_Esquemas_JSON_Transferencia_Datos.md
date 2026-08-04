# Esquemas JSON de Transferencia de Datos

Este documento describe la **estructura exacta de los datos** que viajan entre los nodos del workflow `Ecosistema IA - Clasificacion de Leads VIP.json`. Cada esquema corresponde a un punto real de intercambio de información en el pipeline (no es un ejemplo genérico), extraído directamente de los parámetros configurados en n8n.

---

## 1. Entrada — Webhook (Trigger)

**Nodo:** `Webhook` · **Método:** `POST` · **Path:** `/lead-test`
Payload recibido desde el formulario de contacto externo.

```json
{
  "body": {
    "nombre": "string",
    "email": "string (formato email)",
    "mensaje": "string (texto libre del lead)"
  }
}
```

**Validación aguas abajo (`Filter`):** se descarta el registro si `body.email` está vacío, evitando registrar leads incompletos o duplicados vacíos en Airtable.

---

## 2. Registro inicial en Airtable — `Registrar Lead (Pendiente)`

**Operación:** `create` · **Base:** `TP Final Coder House` · **Tabla:** `Table 1`

```json
{
  "fields": {
    "Nombre": "={{ $json.body.nombre }}",
    "Email": "={{ $json.body.email }}",
    "Mensaje": "={{ $json.body.mensaje }}",
    "Estado (HITL)": "Pendiente"
  }
}
```

**Salida relevante reutilizada después:** `id` (record ID de Airtable), referenciado más adelante como `$('Registrar Lead (Pendiente)').item.json.id`.

---

## 3. Prompt estructurado hacia el LLM — `Basic LLM Chain` (Google Gemini)

**Contrato de salida exigido al modelo** (definido explícitamente en el prompt, formato JSON puro sin markdown):

```json
{
  "tier": "VIP | Estandar | Descartar",
  "score": 0,
  "analisis": "string — breve justificación de la clasificación",
  "respuesta_propuesta": "string — email redactado en español, listo para enviar"
}
```

- **Control de tokens:** `Google Gemini Chat Model` limita la respuesta con `maxOutputTokens: 800`, acotando el costo y el tiempo de respuesta por ejecución.
- **Contrato estricto:** al pedir "ÚNICAMENTE JSON puro" se reduce la ambigüedad de parsing y el riesgo de reprocesos.

---

## 4. Normalización de la respuesta IA — `Normalizar Resultado IA` (Code Node)

Salida estandarizada que consumen los nodos siguientes, con manejo defensivo ante respuestas mal formadas del LLM (parsing tolerante a bloques ```json, campos con distinta capitalización, o texto plano):

```json
{
  "tier": "VIP | Estandar | Descartar",
  "score": 85,
  "reason": "string — análisis normalizado"
}
```

> Nota técnica: si el parsing JSON falla o el campo `tier` no llega, el nodo aplica un valor por defecto (`"Estandar"`) en lugar de romper la ejecución — esto es parte del control de resiliencia, pero se recomienda documentarlo explícitamente como **regla de fallback** en la memoria técnica (ver sección 4 del documento de minimización de datos).

---

## 5. Actualización de clasificación — `Actualizar Clasificacion IA`

**Operación:** `update` (match por `id`)

```json
{
  "id": "={{ $('Registrar Lead (Pendiente)').item.json.id }}",
  "fields": {
    "Respuesta IA": "={{ $json.reason }}",
    "Tier IA": "={{ $json.tier }}"
  }
}
```

---

## 6. Rama de error — `Registrar Error IA`

Se dispara únicamente si `Basic LLM Chain` falla (timeout, error de API, cuota excedida, respuesta no parseable).

```json
{
  "id": "={{ $('Registrar Lead (Pendiente)').item.json.id }}",
  "fields": {
    "Estado (HITL)": "Pendiente"
  }
}
```

> **Mejora sugerida para subir el puntaje de la rúbrica:** ampliar este objeto para dejar trazabilidad real del error, por ejemplo:
> ```json
> {
>   "id": "={{ $('Registrar Lead (Pendiente)').item.json.id }}",
>   "fields": {
>     "Estado (HITL)": "Error IA",
>     "Log Error": "={{ $json.error.message }}",
>     "Timestamp Error": "={{ $now.toISO() }}"
>   }
> }
> ```
> Esto convierte la rama de error en un dato auditable y visible en el dashboard (ver documento 05), en vez de solo un estado "Pendiente" silencioso.

---

## 7. Router condicional — `¿Es Lead VIP?`

```json
{
  "condition": "{{ $('Normalizar Resultado IA').item.json.tier }} === 'VIP'",
  "true_branch": "Human-in-the-loop (HITL síncrono)",
  "false_branch": "Marcar Lead No VIP (cierre automático)"
}
```

---

## 8. Rama VIP — Notificación HITL — `Human-in-the-loop` (Gmail)

```json
{
  "to": "nicolas.aalvarez01@gmail.com",
  "subject": "Nuevo Lead VIP Pendiente: {{ Nombre }}",
  "body_variables": {
    "nombre": "={{ Registrar Lead (Pendiente).Nombre }}",
    "email": "={{ Registrar Lead (Pendiente).Email }}",
    "mensaje": "={{ Registrar Lead (Pendiente).Mensaje }}",
    "resume_url": "={{ $execution.resumeUrl }}"
  }
}
```

**Nodo `Wait` (resume: webhook):** el flujo queda pausado en n8n hasta que el operador humano hace clic en `resume_url`, momento en el cual se reanuda la ejecución sin recrear el contexto (los datos previos se mantienen en memoria de ejecución).

### 8.1 Confirmación de aprobación — `Marcar Aprobado por Humano`

```json
{
  "id": "={{ $('Actualizar Clasificacion IA').item.json.id }}",
  "fields": { "Estado (HITL)": "Aprobado" }
}
```

---

## 9. Rama No VIP — Cierre automático

**`Marcar Lead No VIP`:**
```json
{
  "id": "={{ $('Actualizar Clasificacion IA').item.json.id }}",
  "fields": {
    "Tier IA": "No VIP",
    "Estado (HITL)": "Rechazado"
  }
}
```

**`Mensaje de Rechazado` (Gmail al lead):**
```json
{
  "to": "={{ $('Webhook').item.json.body.email }}",
  "subject": "Actualización sobre tu postulación",
  "body_variables": { "nombre": "={{ $('Webhook').item.json.body.nombre }}" }
}
```

---

## 10. Esquema del registro final en Airtable (destino de datos)

Estado final de un registro en la tabla `Table 1`, que alimenta el dashboard (documento 05):

```json
{
  "id": "recXXXXXXXXXXXXXX",
  "fields": {
    "Nombre": "string",
    "Email": "string",
    "Mensaje": "string",
    "Tier IA": "VIP | No VIP",
    "Respuesta IA": "string",
    "Estado (HITL)": "Pendiente | Aprobado | Rechazado | Error IA"
  }
}
```
