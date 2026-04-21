# Presupuesto de Desarrollo (Colombia — Bogotá) — Modelo Lean/Scrum (Supuestos y Rangos)

## 1) Insumos (desde la lista priorizada / backlog)
Del mapa de historias en [deliverables/02-product-backlog.md](02-product-backlog.md):
- Alcance total (todas las entregas): **222 puntos de historia (SP)**
- Alcance MVP: **86 SP**

**Moneda**
- Principal: **COP (Peso colombiano)**.
- Si debes reportar también en USD por comparativos de contratación, convierte con la TRM/tasa oficial de la entidad en la fecha de presupuestación (evita “quemar” una tasa fija en el modelo).

## 2) Cómo se produce un presupuesto en Scrum (resumen)
Normalmente el presupuesto se deriva de:
1) **Estimar el trabajo en puntos de historia (Story Points)** (esfuerzo relativo).
2) **Medir/asumir la velocidad del equipo** (SP por sprint).
3) Calcular **# sprints = SP totales ÷ velocidad**.
4) Calcular **costo por sprint** (equipo + herramientas/overhead).
5) **Presupuesto = costo por sprint × # sprints**.

Scrum asume cambio; por eso los presupuestos se expresan como **rangos** y se actualizan cuando la velocidad deja de ser un supuesto.

## 3) Técnica de estimación Lean usada (simple y enseñable)
**Enfoque**
- Mapeo de historias → confirmar el corte MVP y entregas posteriores.
- Historias de referencia → anclar la escala (ejemplos 3 SP, 8 SP, 13 SP).
- Convertir SP → sprints usando una suposición de velocidad.

**Supuesto de velocidad (rango)**
Para un equipo multifuncional (FE+BE+QA), sprints de 2 semanas:
- Conservador: **32 SP/sprint**
- Nominal: **40 SP/sprint**
- Optimista: **48 SP/sprint**

## 4) Estimación de cronograma (sprints)
Con 222 SP totales:
- Conservador: $222/32 = 6.94$ → **7 sprints** (~14 semanas)
- Nominal: $222/40 = 5.55$ → **6 sprints** (~12 semanas)
- Optimista: $222/48 = 4.63$ → **5 sprints** (~10 semanas)

**Ventana de entrega del MVP (86 SP)**
- A 40 SP/sprint: $86/40 = 2.15$ → **3 sprints** (incluyendo endurecimiento/estabilización)

## 5) Modelo de equipo (roles, dedicación y tarifas)
Supón que un sprint de 2 semanas = **80 horas por persona**.

> Las tarifas en Bogotá varían bastante por seniority, tipo de contratación (planta vs. contratista) y si se compra vía proveedor. Abajo hay un **ejemplo mid‑market** para presupuestar.

| Rol | Cant. | Dedicación | FTE efectivo | Tarifa (COP/hora) | Costo por sprint (COP) |
|---|---:|---:|---:|---:|---:|
| Gerente de Producto / Product Owner | 1 | 50% | 0.50 | 150,000 | 6,000,000 |
| Scrum Master / Coordinación de proyecto | 1 | 50% | 0.50 | 110,000 | 4,400,000 |
| Diseñador/a UX/UI | 1 | 50% | 0.50 | 110,000 | 4,400,000 |
| Desarrollador/a Frontend | 2 | 100% | 2.00 | 90,000 | 14,400,000 |
| Desarrollador/a Backend | 2 | 100% | 2.00 | 100,000 | 16,000,000 |
| QA (manual + diseño de pruebas) | 1 | 100% | 1.00 | 70,000 | 5,600,000 |
| DevOps/Cloud | 1 | 50% | 0.50 | 140,000 | 5,600,000 |
| Analista de Datos/BI (reportes) | 1 | 25% | 0.25 | 110,000 | 2,200,000 |
| **Subtotal mano de obra** |  |  |  |  | **58,600,000** |

**Costo por sprint (mano de obra)**: **$58.6M COP**

### Costos de herramientas / plataforma (por sprint, aproximado)
| Ítem | Supuesto | Costo/sprint (COP) |
|---|---|---:|
| Gestión de trabajo + documentación | Jira/Confluence o equivalente | 2,000,000 |
| Monitoreo/logging | APM/logs gestionado (tier inicial) | 3,000,000 |
| Correo/SMS (pruebas) | bajos volúmenes durante desarrollo | 800,000 |
| Nube (dev/test) | clúster pequeño + BD + storage | 6,000,000 |
| **Subtotal herramientas/plataforma** |  | **11,800,000** |

**Costo all‑in por sprint (equipo + herramientas)**: **$70.4M COP**

## 6) Presupuesto total (rango)
Usando los rangos de sprints:

| Escenario | Velocidad (SP/sprint) | Sprints | Costo por sprint (COP) | Total (COP) |
|---|---:|---:|---:|---:|
| Optimista | 48 | 5 | 70,400,000 | 352,000,000 |
| Nominal | 40 | 6 | 70,400,000 | 422,400,000 |
| Conservador | 32 | 7 | 70,400,000 | 492,800,000 |

### Contingencia opcional (recomendada en sector público)
Agrega una **contingencia de 10–20%** por tiempos de contratación, incertidumbre de integraciones y endurecimiento de cumplimiento.
- Nominal + 15%: $422.4M \times 1.15 = 485.8M$ → **~$486M COP**

## 7) Presupuesto solo para MVP
Sprints del MVP ≈ **3 sprints** (a velocidad nominal, incluyendo estabilización):
- Presupuesto MVP (nominal): $70.4M \times 3 = 211.2M$ → **$211.2M COP**

## 8) Supuestos y notas
- El alcance incluye portal ciudadano + UI administrativa + backend + BD + tableros básicos.
- Integraciones con sistemas legados de órdenes de trabajo pueden ser el mayor factor de variación; si se exige integración profunda desde temprano, aumenta alcance (SP) y/o agrega 1 perfil de integración.
- Requerimientos de seguridad/cumplimiento (residencia de datos, retención, auditorías) pueden mover esfuerzo; trátalos como ítems de la lista priorizada.

**Notas Colombia/Bogotá (prácticas)**
- Si contratas vía proveedor, suele haber costos adicionales por administración/overhead y margen; represéntalo como un % sobre mano de obra.
- Si es contratación como empleados/as (“planta”), incluye prestaciones/cargas/overhead del empleador (frecuentemente modelado como +25% a +45% sobre el costo base).
- El costo de nube depende mucho del proveedor/contratos y de si los ambientes corren 24/7.
- Si aplican políticas de residencia de datos o nube gubernamental, pueden cambiar rubros de hosting y seguridad.

## 9) Cómo presentarlo en el taller (talk track)
- Fija **alcance** (lista priorizada/backlog) y deriva **costo**, o fija **presupuesto** y prioriza la lista para encajar.
- Después de Sprint 1–2, reemplaza la velocidad asumida por velocidad real y re‑pronostica.
