# Presupuesto de Desarrollo — CiudadApp
## Modelo Lean/Scrum · Colombia (Bogotá) · Abril 2026

> **Versión**: 2.0 · **Moneda base**: COP. Para referencia internacional, 1 USD ≈ 4,200 COP (TRM referencial — actualizar a la TRM oficial de la entidad en la fecha de contratación).

---

## 1. Insumos del Backlog

Del mapa de historias en [02-product-backlog.md](02-product-backlog.md):

| Release | Scope | Story Points |
|---|---|---:|
| Sprint 0 (Enablers técnicos) | Infraestructura, CI/CD, BD inicial | 23 SP |
| Release 1 — MVP | Radicación, triage, resolución, reportes básicos | 86 SP |
| Release 2 — Madurez | SLA, integraciones, notif. avanzadas, gobernanza | 81 SP |
| Release 3 — Escala | Analítica, accesibilidad, confiabilidad | 55 SP |
| **Total** | | **245 SP** |

---

## 2. Cómo se Produce un Presupuesto en Scrum

El presupuesto Scrum **no se define upfront con un Gantt**; se deriva iterativamente:

```
1. Estimar el backlog en Story Points (esfuerzo relativo)
         ↓
2. Medir/suponer velocidad del equipo (SP / sprint)
         ↓
3. # Sprints = SP totales ÷ velocidad
         ↓
4. Costo por sprint = salarios + herramientas + infraestructura
         ↓
5. Presupuesto = Costo/sprint × # sprints + contingencia
         ↓
6. Después de Sprint 1-2: reemplazar velocidad supuesta por velocidad real
           y re-pronosticar (inspect & adapt del presupuesto)
```

**Clave**: En Scrum el presupuesto se expresa como un **rango** y se refinan los supuestos conforme avanza el proyecto.

---

## 3. Supuesto de Velocidad del Equipo

Para un equipo multifuncional (FE + BE + QA + DevOps parcial), sprints de **2 semanas**:

| Escenario | Velocidad | Justificación |
|---|---:|---|
| **Optimista** | 50 SP/sprint | Equipo senior, sin bloqueos de integración, infraestructura lista |
| **Nominal** | 40 SP/sprint | Equipo mid-senior, integraciones moderadas, fricción normal |
| **Conservador** | 30 SP/sprint | Equipo nuevo, integraciones complejas, alta incertidumbre gov |

> La velocidad nominal de **40 SP/sprint** es el baseline de este presupuesto.

---

## 4. Estimación de Cronograma

### Total (245 SP)

| Escenario | Velocidad | Sprints | Duración aprox. |
|---|---:|---:|---|
| Optimista | 50 SP/sprint | 5 sprints | ~10 semanas |
| Nominal | 40 SP/sprint | **7 sprints** | **~14 semanas** |
| Conservador | 30 SP/sprint | 9 sprints | ~18 semanas |

> Sprint 0 (infraestructura) ocurre en paralelo con la planificación inicial y se cuenta como la primera semana antes de Sprint 1.

### Por Release (velocidad nominal 40 SP/sprint)

| Release | SP | Sprints | Semanas |
|---|---:|---:|---|
| Sprint 0 — Enablers | 23 SP | 1 sprint | 2 sem |
| Release 1 — MVP | 86 SP | 3 sprints | 6 sem |
| Release 2 — Madurez | 81 SP | 3 sprints | 6 sem |
| Release 3 — Escala | 55 SP | 2 sprints | 4 sem |
| **Total** | **245 SP** | **9 sprints** | **~18 sem** |

---

## 5. Composición del Equipo y Tarifas

Sprint de 2 semanas = **80 horas/persona** (dedicación 100%).

> Tarifas **mid-market Bogotá, 2026** — contratistas independientes (sin prestaciones). Ver notas sobre modalidad de contratación al final.

### Tabla de roles y costos

| Rol | Cant. | Ded. | FTE Ef. | Tarifa (COP/h) | Horas/sprint | Costo/sprint (COP) | Costo/sprint (USD ref.) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Product Owner / Gerente de Producto | 1 | 60% | 0.60 | 160,000 | 48 | 7,680,000 | ~$1,829 |
| Scrum Master / Coord. Proyecto | 1 | 50% | 0.50 | 120,000 | 40 | 4,800,000 | ~$1,143 |
| Diseñador/a UX/UI (Senior) | 1 | 75% | 0.75 | 120,000 | 60 | 7,200,000 | ~$1,714 |
| Desarrollador/a Frontend (Mid) | 2 | 100% | 2.00 | 95,000 | 160 | 15,200,000 | ~$3,619 |
| Desarrollador/a Backend (Mid-Senior) | 2 | 100% | 2.00 | 110,000 | 160 | 17,600,000 | ~$4,190 |
| QA Engineer (Manual + Automatización) | 1 | 100% | 1.00 | 80,000 | 80 | 6,400,000 | ~$1,524 |
| DevOps / Cloud Engineer | 1 | 50% | 0.50 | 150,000 | 40 | 6,000,000 | ~$1,429 |
| Analista de Datos / BI | 1 | 25% | 0.25 | 120,000 | 20 | 2,400,000 | ~$571 |
| **Subtotal Mano de Obra** | | | | | | **67,280,000** | **~$16,019** |

**Notas sobre seniority**:
- Si el equipo es **Senior** (+20% tarifa): subtotal MO ≈ $80.7M COP/sprint.
- Si el equipo es **Junior/Mid** (−15% tarifa): subtotal MO ≈ $57.2M COP/sprint.

---

## 6. Costos de Herramientas y Plataforma

### Por sprint (costo recurrente durante desarrollo)

| Ítem | Descripción | Costo/sprint (COP) | Costo/sprint (USD ref.) |
|---|---|---:|---:|
| Gestión de trabajo (Jira/Linear) | Licencias equipo (~10 users) | 1,500,000 | ~$357 |
| Documentación (Confluence/Notion) | Licencias equipo | 800,000 | ~$190 |
| Monitoreo / APM / Logging | Grafana Cloud o equivalente | 3,500,000 | ~$833 |
| CI/CD (GitHub Actions/GitLab) | Minutos de pipeline | 1,000,000 | ~$238 |
| Diseño (Figma) | Licencias UX | 500,000 | ~$119 |
| Nube dev + staging | Cluster K8s pequeño + BD + Redis + Storage | 7,000,000 | ~$1,667 |
| Correo transaccional (Sendgrid/SES) | Volúmenes de prueba | 600,000 | ~$143 |
| SMS (pasarela — pruebas) | Bajos volúmenes | 400,000 | ~$95 |
| **Subtotal Herramientas/Plataforma** | | **15,300,000** | **~$3,643** |

### Costo All-In por Sprint (Equipo + Herramientas)

| Componente | COP/sprint | USD ref./sprint |
|---|---:|---:|
| Mano de obra | 67,280,000 | ~$16,019 |
| Herramientas/Plataforma | 15,300,000 | ~$3,643 |
| **Total por sprint** | **82,580,000** | **~$19,662** |

---

## 7. Presupuesto Total por Escenario

### Costos de desarrollo (sin contingencia)

| Escenario | Velocidad | Sprints | Costo/sprint (COP) | Total Desarrollo (COP) | Total Desarrollo (USD ref.) |
|---|---:|---:|---:|---:|---:|
| Optimista | 50 SP/sprint | 5 | 82,580,000 | 412,900,000 | ~$98,310 |
| **Nominal** | **40 SP/sprint** | **7** | **82,580,000** | **578,060,000** | **~$137,633** |
| Conservador | 30 SP/sprint | 9 | 82,580,000 | 743,220,000 | ~$176,957 |

### Con contingencia (recomendada en sector público)

El sector público tiene factores adicionales de incertidumbre: tiempos de contratación, integraciones con legados, aprobaciones legales, cambios regulatorios. Se recomienda **contingencia del 15-20%**.

| Escenario | Desarrollo (COP) | Contingencia 15% | Total con contingencia (COP) | Total (USD ref.) |
|---|---:|---:|---:|---:|
| Optimista | 412,900,000 | 61,935,000 | **474,835,000** | ~$113,056 |
| **Nominal** | **578,060,000** | **86,709,000** | **664,769,000** | **~$158,278** |
| Conservador | 743,220,000 | 111,483,000 | **854,703,000** | ~$203,501 |

---

## 8. Presupuesto por Fase (Nominal + 15% contingencia)

Este desglose permite presentar el presupuesto por hitos ante stakeholders y comités de aprobación.

| Fase | Sprints | Costo desarrollo (COP) | Contingencia 15% | Total fase (COP) | Total fase (USD ref.) | Entregables clave |
|---|---:|---:|---:|---:|---:|---|
| Sprint 0 | 1 sprint | 82,580,000 | 12,387,000 | **94,967,000** | ~$22,611 | Infraestructura, CI/CD, BD |
| MVP (Release 1) | 3 sprints | 247,740,000 | 37,161,000 | **284,901,000** | ~$67,834 | Portal ciudadano, triage, resolución |
| Madurez (Release 2) | 3 sprints | 247,740,000 | 37,161,000 | **284,901,000** | ~$67,834 | SLA, integraciones, SMS |
| Escala (Release 3) | 2 sprints | 165,160,000 | 24,774,000 | **189,934,000** | ~$45,222 | Analítica, WCAG, confiabilidad |
| **TOTAL PROYECTO** | **9 sprints** | **743,220,000** | **111,483,000** | **854,703,000** | **~$203,500** | Plataforma completa |

> **Presupuesto recomendado para MVP solamente**: **~$284.9M COP** (~$67,834 USD) — incluye Sprint 0 y Release 1.

---

## 9. Costo Total de Propiedad (TCO) — 3 Años

El TCO incluye costos de desarrollo + operación + mantenimiento posterior.

### Costos de infraestructura productiva (anual)

| Ítem | Descripción | Costo anual (COP) | USD ref./año |
|---|---|---:|---:|
| Kubernetes (producción) | Cluster managed 3 nodos + autoscaling | 48,000,000 | ~$11,429 |
| Base de datos PostgreSQL gestionada | Alta disponibilidad (Primary + Réplica) | 24,000,000 | ~$5,714 |
| Object Storage (adjuntos y fotos) | Crecimiento estimado 500 GB/año | 6,000,000 | ~$1,429 |
| CDN + WAF | Protección y distribución de contenido | 12,000,000 | ~$2,857 |
| Monitoreo / observabilidad | Grafana Cloud o equivalente producción | 12,000,000 | ~$2,857 |
| Correo transaccional | Producción (~50K emails/mes) | 4,800,000 | ~$1,143 |
| SMS (producción) | ~10K SMS/mes | 7,200,000 | ~$1,714 |
| Licencias herramientas | Jira, Confluence, Figma | 6,000,000 | ~$1,429 |
| **Subtotal infraestructura/año** | | **120,000,000** | **~$28,571** |

### Equipo de mantenimiento y evolución (anual, post-lanzamiento)

| Rol | Cant. | Ded. | Tarifa (COP/h) | Costo anual (COP) |
|---|---:|---:|---:|---:|
| Backend Developer (mantenimiento + features) | 1 | 100% | 110,000 | 231,000,000 |
| Frontend Developer | 1 | 50% | 95,000 | 99,750,000 |
| QA / Soporte Técnico | 1 | 50% | 80,000 | 84,000,000 |
| DevOps (guardia + operaciones) | 1 | 25% | 150,000 | 39,375,000 |
| **Subtotal equipo/año** | | | | **454,125,000** |

> Costo total de operación anual: **~$574M COP** (~$136,667 USD)

### Resumen TCO 3 años

| Período | Costo (COP) | Costo (USD ref.) | Descripción |
|---|---:|---:|---|
| Año 0 — Desarrollo | 854,703,000 | ~$203,501 | Desarrollo completo (nominal + contingencia) |
| Año 1 — Operación | 574,125,000 | ~$136,697 | Infra + equipo mantenimiento |
| Año 2 — Operación | 574,125,000 | ~$136,697 | Infra + equipo + mejoras menores |
| Año 3 — Operación + Evolución | 660,000,000 | ~$157,143 | Infra + equipo + features nuevas (Release 4 hipotético) |
| **TCO Total 3 años** | **2,662,953,000** | **~$634,037** | |

---

## 10. Análisis de Sensibilidad y Riesgos de Costo

| Factor de riesgo | Probabilidad | Impacto en costo | Mitigación |
|---|---|---|---|
| Integración con sistema legado más compleja de lo esperado | Alta | +1 sprint (+$82.6M COP) | Sprint 0 incluye spike de 5 días de integración; contratar adaptador solo si hay API |
| Retrasos en aprovisionamiento SSO gubernamental | Media | +0.5 sprint (+$41.3M COP) | Auth local como fallback desde Sprint 1; SLA con proveedor IdP |
| Cambio de alcance (nuevas categorías, dependencias) | Alta | +10-15% backlog | Change control board; historias nuevas entregan al backlog y desplazan otras |
| Rotación de personal en el equipo | Media | +1-2 semanas onboarding | Documentación viva (ADRs, README, runbooks) desde Sprint 0 |
| Multas/penalidades por incumplimiento SLA contractual | Baja | Costos legales | Asegurar que los SLA contractuales sean más holgados que los técnicos |

### Presupuesto recomendado para aprobación

Presentar al comité directivo con dos cifras:

| | COP | USD ref. |
|---|---:|---:|
| **Presupuesto base** (nominal) | 578,060,000 | ~$137,633 |
| **Reserva de contingencia** (15%) | 86,709,000 | ~$20,645 |
| **Presupuesto aprobado total** | **664,769,000** | **~$158,278** |
| **Monto de reserva de gestión** (+5% adicional para el directivo) | 33,238,000 | ~$7,914 |
| **Autorización máxima** | **698,007,000** | **~$166,192** |

---

## 11. Supuestos del Modelo

### Equipo y contratación

- Contratistas independientes (sin prestaciones sociales). Si se contrata como empleados de planta o a través de un proveedor, sumar:
  - **Planta / empleados directos**: +30-45% sobre mano de obra (prestaciones, seguridad social, parafiscales).
  - **Vía proveedor/integradora**: +15-25% sobre mano de obra (overhead administrativo y margen del proveedor).
- El Product Owner puede ser un funcionario de la entidad (costo interno, no incluido aquí).
- No incluye capacitación interna de usuarios finales (estimar +$20-40M COP si aplica).

### Tecnología y plataforma

- Se asume infraestructura en **nube pública** (AWS/Azure/GCP). Si es nube gubernamental o on-premise, los costos de infraestructura pueden variar significativamente (licencias de plataforma, hardware).
- Las licencias de software son SaaS/open source. Si la entidad requiere software comercial específico, ajustar el ítem de licencias.
- No incluye costos de licencias de sistemas legados que se integran (se asume que existen y están pagos).

### Metodología

- La velocidad de 40 SP/sprint es una suposición inicial; se valida y ajusta después de Sprint 1-2.
- Los Story Points son relativos al equipo específico; no comparar con estimaciones de otros equipos.
- El presupuesto cubre **desarrollo e implementación**; los costos de operación son adicionales (ver TCO).

---

