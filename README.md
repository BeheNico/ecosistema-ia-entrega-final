# Sistema Automatizado de Gestión de Leads (n8n + AI + Airtable)

Pipeline de automatización inteligente diseñado en **n8n** para la recepción, filtrado, clasificación automatizada mediante Modelos de Lenguaje (LLM) y gestión de leads con validación humana síncrona (HITL).

---

## Arquitectura del Flujo

1. **Webhook Trigger:** Recibe los datos del formulario de contacto (Nombre, Email, Mensaje).
2. **Filtro de Duplicados / Validador:** Evita procesar entradas repetidas o vacías.
3. **Basic LLM Chain (IA):** Analiza el contenido del mensaje aplicando límites estrictos de tokens y prompts estructurados para definir si el lead califica como **VIP** o **No VIP**.
4. **Normalización y Enrutamiento (`If`):** 
   - **Ruta VIP:** Registra el lead en Airtable como `Pendiente`, dispara una alerta vía Gmail con un enlace dinámico de reanudación y pausa el flujo de forma síncrona mediante el nodo **Wait (On Webhook Call)**.
   - **Ruta No VIP:** Actualiza el registro en Airtable como `Rechazado` y envía un correo formal de notificación de cierre al lead.

---

## Componentes y Credenciales Requeridas

* **n8n** (Cloud o Self-hosted)
* **Airtable API Credential** (Base de datos para persistencia de estados)
* **Gmail OAuth2 Credential** (Para notificaciones y correos transaccionales)

---

## Evidencias de Ejecución y Pruebas

* **Rama de Rechazo (No VIP):** Procesamiento automático de leads que no cumplen con los criterios comerciales, actualizando Airtable y notificando al cliente.
* **Rama VIP con HITL Síncrono:** Pausa real del flujo a la espera de la aprobación del operador mediante la URL dinámica (`{{ $execution.resumeUrl }}`).
