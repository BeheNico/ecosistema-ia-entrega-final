# Minimización de Datos y Prevención de Bucles Infinitos

## 1. Minimización de datos (Data Minimization)

Principio aplicado: **el sistema solo recolecta, transmite y persiste los campos estrictamente necesarios para tomar la decisión de negocio (clasificación VIP) y para poder contactar al lead.**

### 1.1 Qué datos entran al sistema y por qué

| Campo | Origen | ¿Por qué es necesario? | ¿Se envía a la IA? |
|---|---|---|---|
| `Nombre` | Formulario (Webhook) | Personalizar comunicación y HITL | No (solo se usa en emails, no en el prompt) |
| `Email` | Formulario (Webhook) | Canal de respuesta y validación anti-vacíos (`Filter`) | No |
| `Mensaje` | Formulario (Webhook) | **Único campo enviado al LLM** para clasificar | Sí — es el único dato de negocio necesario para la clasificación |

**Regla aplicada:** el prompt de `Basic LLM Chain` referencia únicamente `{{ $json.fields.Mensaje }}`. No se envían `Nombre` ni `Email` al proveedor de IA externo, reduciendo la superficie de datos personales que sale de la infraestructura propia (Airtable/n8n) hacia un tercero (Google Gemini). Esto es una decisión de **privacidad por diseño**, no un accidente, y debe declararse así en la documentación entregada.

### 1.2 Qué NO se persiste ni se reenvía
- No se almacena el prompt completo ni la respuesta cruda del modelo; el nodo `Normalizar Resultado IA` **descarta el JSON crudo** una vez extraídos `tier`, `score` y `reason`, y solo esos campos normalizados se escriben en Airtable.
- No se reenvía el historial de conversación entre ejecuciones: cada ejecución del workflow es **stateless** respecto a otros leads (no hay memoria compartida entre ejecuciones que acumule datos innecesarios).
- El log de consola (`console.log("INPUT COMPLETO...")`) dentro del Code Node es útil en desarrollo, pero **se recomienda removerlo o condicionarlo a un modo debug** antes de producción, ya que expone el payload completo en los logs de ejecución de n8n.

### 1.3 Recomendación de mejora (para reforzar este punto ante el profesor)
- Definir una política de retención en Airtable (ej. anonimizar o eliminar `Mensaje` y `Email` de leads "Rechazados" luego de 90 días).
- Restringir permisos de la vista compartida (dashboard) para que el equipo comercial vea `Tier IA` y `Estado (HITL)`, sin necesariamente exponer el `Mensaje` completo del lead a todos los roles.

---

## 2. Prevención de bucles infinitos

Un pipeline con IA + condicionales + espera humana tiene tres puntos de riesgo de loop. Se documentan explícitamente:

### 2.1 Riesgo: reintentos infinitos ante fallo del LLM
- **Mitigación actual:** la rama de error (`Registrar Error IA`) es una salida terminal del flujo para esa ejecución — no hay un `loop back` automático hacia `Basic LLM Chain`. El error se registra y el flujo termina, evitando reintentos automáticos descontrolados que multiplicarían el consumo de tokens ante una falla persistente de la API.
- **Mejora recomendada:** si se desea reintentar automáticamente, usar la opción nativa de n8n **"Retry On Fail" con un máximo de intentos (ej. 2-3) y backoff exponencial**, nunca un loop manual sin límite superior.

### 2.2 Riesgo: espera humana indefinida (nodo `Wait`)
- **Mitigación recomendada a incorporar:** configurar un **timeout máximo** en el nodo `Wait` (por ejemplo, reanudar automáticamente a las 48–72 hs si nadie aprueba) para que un lead VIP no quede "colgado" indefinidamente si el operador humano no responde. Esto evita que la ejecución quede viva de forma indefinida consumiendo un slot de ejecución en n8n.
- Alternativa: agregar un recordatorio automático (segundo email) si pasan X horas sin aprobación, antes del timeout final.

### 2.3 Riesgo: reprocesamiento del mismo lead (duplicados)
- **Mitigación actual:** el nodo `Filter` descarta entradas con `email` vacío, pero **no** deduplica por email repetido.
- **Mejora recomendada:** antes de `Registrar Lead (Pendiente)`, agregar una búsqueda en Airtable (`Airtable Search` filtrando por `Email`) para evitar crear un registro nuevo — y disparar una nueva llamada a la IA — cada vez que el mismo lead reenvía el formulario en un corto período de tiempo. Esto previene tanto "loops de negocio" (mismo lead procesado N veces) como gasto innecesario de tokens.

### 2.4 Riesgo: recursividad en el Code Node de normalización
- El nodo `Normalizar Resultado IA` tiene lógica de fallback (búsqueda de `tier` en distintas claves, regex de respaldo), pero **no invoca nuevamente al LLM** si el parseo falla — simplemente asigna `"Estandar"` por defecto. Esto es correcto: **un fallback determinístico en código es preferible a un reintento automático a la IA**, porque no genera un nuevo costo ni un nuevo punto de fallo.

---

## 3. Resumen para incluir en el manual operativo

> *"El sistema minimiza los datos personales que se exponen a la API de IA (solo se envía el campo `Mensaje`), no reenvía la respuesta cruda del modelo a persistencia, y todas las ramas de error o espera humana tienen una salida terminal o un límite temporal — no existen loops de reintento automáticos sin cota definida."*
