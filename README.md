# Sistema Automatizado de Gestión de Leads (n8n + AI + Airtable)

Pipeline de automatización inteligente diseñado en **n8n** para la recepción, filtrado, clasificación automatizada mediante Modelos de Lenguaje (LLM), manejo de excepciones y gestión de leads con validación humana síncrona (HITL).

---

## Arquitectura del Flujo

1. **Webhook:** Recibe los datos del formulario de contacto de forma asíncrona.
2. **Filter:** Valida de forma temprana para evitar procesar entradas vacías o duplicadas.
3. **Registrar Lead (Pendiente):** Crea el registro inicial en Airtable antes de consumir recursos de IA.
4. **Basic LLM Chain & Google Gemini Chat Model:** Analiza el contenido del mensaje aplicando parámetros estrictos de tokens y prompts estructurados para definir si el lead califica como **VIP** o **No VIP**.
   - **Ruta de Excepción (Error Handling):** Ante cualquier fallo en el modelo, desvía el flujo hacia el nodo **Registrar Error IA** para garantizar resiliencia operativa.
5. **Normalizar Resultado IA y Actualizar Clasificacion IA:** Estandariza la salida y refresca el estado en la base de datos.
6. **Es Lead VIP? (If):** Segmenta el flujo en dos rutas comerciales:
   - **Ruta VIP (True):** Envía una alerta vía Gmail con un enlace dinámico de reanudación (**Human-in-the-loop**), pausa el flujo de forma síncrona mediante el nodo **Wait (On Webhook Call)** y sella la aprobación con **Marcar Aprobado por Humano** en Airtable.
   - **Ruta No VIP (False):** Actualiza el registro en Airtable mediante **Marcar Lead No VIP** y envía un correo formal de notificación de cierre (**Mensaje de Rechazado**).

---

## Componentes y Credenciales Requeridas

* **n8n** (Orquestador del flujo)
* **Airtable API Credential** (Persistencia y control de estados de los leads)
* **Gmail OAuth2 Credential** (Notificaciones, alertas de HITL y correos transaccionales)

---

## Evidencias de Ejecución y Pruebas

* **Rama de Rechazo (No VIP):** Procesamiento automático de leads descartados, con actualización de estado en Airtable y envío de correo de cierre.
* **Rama VIP con HITL Síncrono:** Pausa real del pipeline a la espera de la aprobación del operador mediante la URL dinámica de reanudación (`{{ $execution.resumeUrl }}`).
* **Gestión de Errores:** Captura de fallos en la capa de IA asegurando la estabilidad operativa del sistema.
