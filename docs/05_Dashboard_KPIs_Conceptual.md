# Dashboard de Control — De Tabla Cruda a Panel de KPIs

## 1. Problema señalado por el profesor
La `Table 1` de Airtable, tal como está, es una **tabla de registros** (una fila por lead), no un panel de control. Para convertirla en un dashboard real no se necesita una nueva app: **Airtable permite crear una "Interface" / "Shared View"** sobre la misma base, sin tocar el workflow de n8n. A continuación se define la estructura conceptual exacta a construir.

---

## 2. KPIs a incluir (y su fórmula sobre los campos existentes)

| KPI | Fórmula conceptual (sobre campos ya existentes) | Tipo de visualización |
|---|---|---|
| **Total de leads procesados** | `COUNT(all records)` | Número grande (single value) |
| **Tasa de conversión VIP** | `COUNT(Tier IA = "VIP") / COUNT(all records)` | Gauge / % |
| **Tasa de rechazo** | `COUNT(Estado (HITL) = "Rechazado") / COUNT(all records)` | Gauge / % |
| **Tasa de error de IA** | `COUNT(Estado (HITL) = "Error IA" o "Pendiente" con antigüedad > X) / COUNT(all records)` | Gauge / % — **KPI de salud técnica**, el que el profesor pide explícitamente |
| **Leads VIP pendientes de aprobación humana (HITL)** | `COUNT(Estado (HITL) = "Pendiente" AND Tier IA = "VIP")` | Número + lista (cola de trabajo) |
| **Tiempo promedio de aprobación HITL** | `AVG(Fecha Aprobación - Fecha Creación)` *(requiere agregar campo `Fecha Aprobación` con fórmula `NOW()` en `Marcar Aprobado por Humano`)* | Número (horas) |
| **Volumen diario/semanal de leads** | `COUNT(records) GROUP BY DATE(Created Time)` | Gráfico de barras/línea temporal |
| **Distribución por Tier IA** | `COUNT GROUP BY Tier IA` | Gráfico de torta/dona |

> Nota de implementación: `Estado (HITL)` y `Tier IA` ya existen como campos `options` en el schema real de Airtable — los KPIs de tasa de error y tasa de rechazo son 100% construibles con los campos actuales, sin modificar el workflow. El único campo nuevo sugerido es `Fecha Aprobación` (o usar el campo automático `Last Modified Time` de Airtable como proxy).

---

## 3. Estructura de la vista (layout conceptual)

```
┌───────────────────────────────────────────────────────────┐
│  PANEL DE CONTROL — Ecosistema IA de Leads                  │
├───────────────┬───────────────┬───────────────┬─────────────┤
│ Total Leads    │ % VIP          │ % Rechazados   │ % Error IA   │
│   (número)     │  (gauge)       │  (gauge)       │  (gauge)     │
├───────────────┴───────────────┴───────────────┴─────────────┤
│  Volumen de leads por día (gráfico de líneas)                │
├───────────────────────────────┬─────────────────────────────┤
│ Distribución por Tier (torta) │ Cola HITL pendiente (lista)   │
├───────────────────────────────┴─────────────────────────────┤
│  Tabla detalle (la vista original, filtrable por Estado)     │
└───────────────────────────────────────────────────────────┘
```

---

## 4. Cómo construirlo (pasos concretos en Airtable)

1. Abrir la base `TP Final Coder House` → pestaña **"Interfaces"** (no "Views") → **Create new Interface** → elegir el layout **"Dashboard"**.
2. Agregar elementos tipo **Number** enlazados a una vista filtrada (ej. una vista oculta `Errores` con filtro `Estado (HITL) = "Error IA"`, y un elemento Number que cuente sus registros).
3. Agregar un elemento **Chart** agrupado por `Tier IA` y otro agrupado por fecha de creación.
4. Agregar un elemento **List/Record list** filtrado por `Estado (HITL) = Pendiente AND Tier IA = VIP` → esta es la "cola de trabajo" del operador humano.
5. Publicar como **Shared View** (link público de solo lectura o protegido con contraseña) para que sea el entregable visual del dashboard.

*(Alternativa equivalente si se prefiere Notion: conectar Airtable como fuente vía integración/API o exportar CSV periódico, y replicar el mismo layout con bases de datos y vistas agrupadas de Notion. El criterio de diseño — KPIs + tasa de error + cola HITL — es el mismo en ambas herramientas.)*

---

## 5. Por qué esto responde al feedback del profesor
- Pasa de "una tabla" a un **panel con indicadores agregados**, cumpliendo el pedido explícito.
- Incluye **tasa de errores** como KPI de primer nivel (visibilidad de salud del sistema, no solo de negocio).
- Es una **Shared View**, por lo tanto se puede versionar el link en el `README.md` del repositorio como evidencia del entregable.
