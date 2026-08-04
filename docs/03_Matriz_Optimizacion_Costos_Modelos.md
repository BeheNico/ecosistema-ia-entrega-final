# Matriz de Optimización de Costos y Decisión de Modelos IA

## 1. Contexto de la decisión actual del proyecto

El workflow implementado utiliza **Google Gemini** (`Google Gemini Chat Model`, dentro del nodo `Basic LLM Chain`) con `maxOutputTokens: 800`. Esta sección justifica por qué ese modelo es adecuado para la tarea actual y documenta, con criterio de arquitecto, cuándo convendría escalar a otro modelo — más allá de solo limitar tokens.

**Principio rector:** *"usar el modelo más barato que produzca una salida aceptable para la tarea, y reservar modelos premium como ruta de escalamiento, no como default."*

---

## 2. Matriz de decisión por tarea

| Tarea del pipeline | Complejidad de razonamiento | Volumen esperado | Modelo recomendado | Costo aprox. (input / output por 1M tokens)* | Justificación |
|---|---|---|---|---|---|
| Clasificación VIP / No VIP / Descartar (nodo `Basic LLM Chain`) | Baja-media (clasificación estructurada, salida JSON corta) | Alto (cada lead entrante) | **Gemini Flash** (actual) o GPT-4o-mini | Gemini Flash ≈ $0.30 / $2.50 · GPT-4o-mini ≈ $0.15 / $0.60 | Tarea de patrón fijo con schema de salida definido; un modelo "flash/mini" clasifica con precisión suficiente a una fracción del costo de un modelo frontier. |
| Redacción del email de rechazo / propuesta (`respuesta_propuesta` dentro del mismo prompt) | Media (debe sonar natural y profesional en español) | Alto (mismo volumen que clasificación) | Mismo modelo que clasifica (Gemini Flash), **salvo que la marca requiera tono muy cuidado** | — | Al ir en la misma llamada que la clasificación, no se paga una segunda invocación. Si la calidad de copywriting no fuera suficiente, se aislaría en un nodo propio con un modelo de gama media. |
| Revisión / aprobación humana (HITL) | N/A — decisión humana | Solo leads VIP (bajo volumen) | No aplica IA | $0 | Correctamente delegado a un humano; no debe automatizarse con IA por el riesgo comercial de un falso positivo VIP. |
| **Escalamiento propuesto:** casos ambiguos (`score` bajo, ej. 40–60, o clasificación "Estandar" recurrente en leads de alto valor aparente) | Alta (requiere mejor comprensión de contexto/matices) | Bajo (excepción, no la regla) | **Claude Haiku 4.5** o **Claude Sonnet** como segunda opinión | Haiku ≈ $1 / $5 · Sonnet ≈ $2–3 / $10–15 | Un router de confianza (`score` del propio LLM) puede reenviar solo el 5-10% de casos dudosos a un modelo más capaz, evitando pagar el precio premium en el 100% del volumen. |
| Generación de reportes/resúmenes ejecutivos sobre el pipeline (fuera del flujo transaccional) | Alta (síntesis, redacción extensa) | Muy bajo (bajo demanda) | Claude Sonnet | $2–3 / $10–15 | Tarea puntual, no recurrente por lead; se justifica pagar más por calidad de redacción y razonamiento. |

*Precios de referencia de mercado, orientativos a la fecha de esta entrega (2026); las tarifas de los proveedores cambian con frecuencia y deben verificarse en la documentación oficial de cada API antes de presupuestar en producción.

---

## 3. Por qué no "un solo modelo para todo"

1. **Costo marginal por ejecución:** con un volumen alto de leads, cada punto porcentual de sobreprecio se multiplica por miles de ejecuciones mensuales. Usar un modelo frontier (Claude Sonnet/Opus, GPT-4o) para clasificar leads sería sobre-ingeniería costosa.
2. **Latencia:** los modelos "flash/mini" responden más rápido, lo cual importa porque el nodo `Wait` ya introduce una demora humana (HITL); no conviene sumar latencia extra en el tramo automático.
3. **Calidad suficiente vs. calidad máxima:** clasificar en 3 categorías con un prompt bien estructurado es una tarea que los modelos económicos resuelven con alta precisión; el margen de mejora de un modelo premium en *esta* tarea específica no compensa el costo.
4. **Reservar el presupuesto premium para la excepción:** el patrón correcto de optimización de costos no es "bajar de modelo siempre", sino **enrutar por dificultad**: 90% del tráfico al modelo económico, 10% (casos límite) a un modelo superior.

---

## 4. Control de tokens ya implementado (mantener y documentar)

- `maxOutputTokens: 800` en el nodo `Google Gemini Chat Model` acota el costo de salida por ejecución.
- El prompt exige **formato de salida único y acotado** (JSON con 4 campos), evitando que el modelo "divague" y consuma tokens de más — esto es, en sí mismo, una técnica de optimización de costos tan importante como la elección del modelo.

## 5. Recomendación de mejora incremental (opcional, para nota adicional)

Agregar un campo `score` como umbral de enrutamiento (`Switch` node en n8n):
- `score >= 70` → clasificación final automática (modelo económico es suficiente).
- `score < 70` → reenviar a un segundo nodo LLM con Claude Haiku/Sonnet como "segunda opinión" antes de decidir VIP/No VIP.

Esto documenta explícitamente ante el profesor una **estrategia de decisión de modelos por tarea**, no solo un límite de tokens.
