# Ampliación Multicanal — Gmail + Slack / WhatsApp

## 1. Estado actual
El workflow real solo usa **Gmail** (nodos `Human-in-the-loop` y `Mensaje de Rechazado`) como canal de salida. El profesor pide que la documentación refleje una **salida multicanal**. Esta sección define cómo extender el flujo sin romper la lógica HITL existente.

## 2. Diseño propuesto

### 2.1 Notificación interna (equipo comercial) — Gmail + Slack en paralelo
Cuando `¿Es Lead VIP?` = true, además del nodo `Human-in-the-loop` (Gmail) ya existente, se agrega **en paralelo** (mismo punto de bifurcación, misma data, sin alterar el `Wait`):

- **Nodo Slack** (`n8n-nodes-base.slack`): postea en un canal interno `#leads-vip` con: nombre, email, mensaje, `score` de la IA y el mismo `resumeUrl` usado en el email, para que cualquier operador con acceso a Slack pueda aprobar sin depender solo del inbox de Gmail.
- Ambos nodos (Gmail y Slack) son ramas **independientes y no bloqueantes** entre sí: si Slack falla, el email de Gmail igual llega, y viceversa (usar "Continue on Fail" en ambos).

### 2.2 Notificación al lead — Gmail + WhatsApp (opcional, según canal de contacto disponible)
Para el mensaje de rechazo (o de confirmación VIP), se agrega un nodo **HTTP Request** hacia la **WhatsApp Cloud API** (Meta) o vía **Twilio**, condicionado a que el formulario capture un campo `telefono` (hoy no existe en el schema — ver punto 3).

```json
{
  "to": "={{ $json.telefono }}",
  "type": "template",
  "template": {
    "name": "actualizacion_lead",
    "language": { "code": "es" },
    "components": [
      { "type": "body", "parameters": [ { "type": "text", "text": "={{ $('Webhook').item.json.body.nombre }}" } ] }
    ]
  }
}
```

## 3. Cambio mínimo requerido en el formulario/Webhook
Agregar un campo opcional `telefono` en el body del `Webhook`, y un campo `Canal Preferido` (Email / WhatsApp) en Airtable, para decidir por `Switch` node qué canal de salida usar por lead — evitando spamear al mismo lead por dos canales a la vez.

## 4. Diagrama de la extensión
Ver el bloque punteado ("extensión propuesta") en `01_Diagrama_Arquitectura.pdf`, que muestra los nodos Slack y WhatsApp conectados en paralelo a `Human-in-the-loop`, dejando explícito que son una ampliación documentada sobre la arquitectura base — coherente con lo pedido por el profesor sin requerir reconstruir el workflow ya evaluado positivamente.

## 5. Justificación de diseño
- **No se reemplaza Gmail**, se lo complementa: reduce el riesgo de que una aprobación VIP se demore por depender de un solo canal de notificación.
- Mantiene el principio de **minimización de datos** (documento 04): el número de teléfono solo se usa si el lead lo provee y solo se envía al proveedor de mensajería necesario, no a la IA.
