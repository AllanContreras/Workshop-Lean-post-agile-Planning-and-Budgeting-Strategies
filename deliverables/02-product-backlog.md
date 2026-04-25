# Backlog del Producto — CiudadApp
## Mapa de Historias de Usuario + Épicas Priorizadas

> **Versión**: 2.0 · **Fecha**: Abril 2026  
> **Escala de estimación**: Fibonacci (1, 2, 3, 5, 8, 13)  
> **Metodología**: User Story Mapping + Lean Estimation

---

## 1. Definición de Terminado (Definition of Done — DoD)

Toda historia de usuario se considera **terminada** cuando:

- [ ] El código está revisado (code review aprobado por al menos 1 par)
- [ ] Tests unitarios escritos y pasando (cobertura ≥ 80% en lógica de negocio)
- [ ] Tests de integración relevantes escritos y pasando
- [ ] Sin lints/errores de compilación en CI
- [ ] Documentación de API actualizada (OpenAPI/Swagger si aplica)
- [ ] Desplegado exitosamente en ambiente `int`
- [ ] Criterios de aceptación validados por el Product Owner
- [ ] Consideraciones de seguridad y PII revisadas (si la historia toca datos personales)
- [ ] Registros de auditoría generados correctamente (si aplica)

---

## 2. Mapa de Historias de Usuario (User Story Map)

El mapa se lee de **izquierda a derecha** como el viaje del usuario y de **arriba a abajo** como prioridad de entrega.

```
ACTIVIDAD       │ Registrarse   │ Radicar       │ Hacer          │ Comunicarse  │ Gestión        │ Monitoreo
                │ / Acceder     │ solicitud     │ seguimiento    │              │ admin          │ y reportes
────────────────┼───────────────┼───────────────┼────────────────┼──────────────┼────────────────┼────────────
BACKBONE        │ Login SSO     │ Formulario    │ Portal         │ Mensajería   │ Bandeja triage │ Dashboard KPI
(Pasos clave)   │               │ de solicitud  │ de seguimiento │ bidireccional│ y asignación   │ y SLA
────────────────┼───────────────┼───────────────┼────────────────┼──────────────┼────────────────┼────────────
RELEASE 1 (MVP) │ US-B1, B2     │ US-A1..A4    │ US-C1, C2      │ US-D1..D3    │ US-E1..E4      │ US-G1, G2
                │               │               │                │              │ US-F1, F2      │ US-H1, H2
────────────────┼───────────────┼───────────────┼────────────────┼──────────────┼────────────────┼────────────
RELEASE 2       │ US-B3 (MFA)   │ US-A5 (GIS)  │ US-C3 (mapa)   │ US-J1 (SMS)  │ US-I1..I3      │ US-L1, L2
                │               │               │                │ US-J2 (tmpl) │ US-K1, K2      │
────────────────┼───────────────┼───────────────┼────────────────┼──────────────┼────────────────┼────────────
RELEASE 3       │ US-N2 (anon)  │ US-A6 (bulk) │ US-N1 (a11y)   │              │ US-M3 (OD)     │ US-M1, M2
                │               │               │                │              │ US-O1, O2      │
```

---

## 3. Épicas Técnicas (Enablers) — Runway de Arquitectura

> Las épicas técnicas crean la base que habilita las historias de negocio. Se trabajan en paralelo desde Sprint 0.

### Épica T — Infraestructura y DevOps (Sprint 0)

| ID | Historia técnica | SP | Prioridad |
|---|---|---:|---|
| US-T1 | Como equipo, tenemos un repositorio Git con branching strategy (GitFlow/trunk), PR templates y protección de rama main | 2 | Crítico |
| US-T2 | Como equipo, tenemos un pipeline CI/CD básico (lint, test, build, deploy a `int`) | 5 | Crítico |
| US-T3 | Como equipo, tenemos Docker Compose local para desarrollo (app + DB + Redis + Bus) | 3 | Crítico |
| US-T4 | Como equipo, tenemos el schema inicial de base de datos versionado con migraciones (Flyway/Liquibase) | 3 | Crítico |
| US-T5 | Como equipo, tenemos un ambiente de staging con datos de prueba representativos | 5 | Alto |
| US-T6 | Como operador, tenemos métricas básicas (Prometheus) y dashboards (Grafana) desde el día 1 | 5 | Alto |

**Subtotal Sprint 0**: 23 SP

---

## 4. Backlog Priorizado por Release

### Release 1 — MVP

**Objetivo**: La ciudadanía puede radicar, hacer seguimiento y recibir notificaciones. La administración puede hacer triage, asignar y resolver. Existe auditoría básica.

---

#### Épica A — Radicación Ciudadana

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-A1** | Como ciudadano/a, puedo crear una solicitud eligiendo categoría y describiendo el problema | 3 | Must |
| **US-A2** | Como ciudadano/a, puedo indicar una ubicación (dirección manual) para que el caso sea accionable | 3 | Must |
| **US-A3** | Como ciudadano/a, puedo adjuntar hasta 5 fotos (máx. 10 MB c/u) como evidencia del problema | 5 | Must |
| **US-A4** | Como ciudadano/a, recibo confirmación inmediata con número de radicado único para hacer seguimiento | 2 | Must |

**Criterios de aceptación — US-A1**:
- El formulario incluye: categoría (lista desplegable), subcategoría (condicional), descripción (libre, 50-2000 chars), dirección.
- No se puede enviar sin categoría y descripción (validación en frontend y backend).
- El radicado generado sigue el formato `MUN-YYYY-NNNNNN`.
- La solicitud queda en estado `NUEVO` con timestamp de creación.
- Se genera evento `CasoRadicado` en el Event Store.

**Criterios de aceptación — US-A3**:
- Formatos aceptados: JPG, PNG, HEIC. Rechazar otros formatos con mensaje claro.
- Si una foto supera 10 MB, mostrar error específico por archivo.
- Las fotos se almacenan en Object Storage; la BD solo guarda la referencia (URL interna).
- El upload puede fallar sin bloquear la radicación (las fotos son opcionales).

---

#### Épica B — Autenticación y Control de Acceso

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-B1** | Como usuario/a, puedo iniciar sesión con SSO de gobierno (OIDC) para acceso seguro y estandarizado | 5 | Must |
| **US-B2** | Como admin, tengo acceso diferenciado por rol (triage / agente / gerencia / auditor) | 3 | Must |

**Criterios de aceptación — US-B1**:
- El login redirige al IdP configurado (Keycloak o SSO gov).
- El token JWT tiene expiración de 15 minutos; el refresh token expira en 8 horas de inactividad.
- Los intentos fallidos de autenticación se registran en la bitácora de auditoría.
- Al cerrar sesión, el token se invalida (logout del IdP).

**Criterios de aceptación — US-B2**:
- Un agente de la dependencia A **no puede** ver casos de la dependencia B.
- Un ciudadano solo puede ver sus propios casos.
- El gerente puede ver todos los casos pero no modificarlos.
- Los intentos de acceso a recursos no autorizados devuelven HTTP 403 y se registran.

---

#### Épica C — Seguimiento de Casos (Ciudadanía)

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-C1** | Como ciudadano/a, veo la lista de mis casos con estado actual y fecha de última actualización | 3 | Must |
| **US-C2** | Como ciudadano/a, veo la línea de tiempo completa de un caso (estados, timestamps, responsable visible) | 3 | Must |

**Criterios de aceptación — US-C2**:
- La línea de tiempo muestra: estado anterior → nuevo, quién lo cambió (nombre o "Sistema"), cuándo.
- Se muestra la fecha estimada de resolución (si existe política SLA configurada).
- Los datos de los funcionarios se muestran a nivel de nombre/dependencia, no email ni documento.

---

#### Épica D — Mensajería y Notificaciones

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-D1** | Como ciudadano/a, puedo enviar un mensaje en mi caso para aportar información adicional | 5 | Must |
| **US-D2** | Como funcionario/a, puedo responder mensajes de la ciudadanía para aclarar requerimientos | 5 | Must |
| **US-D3** | Como ciudadano/a, recibo notificación por correo en cada cambio de estado importante | 5 | Must |

**Criterios de aceptación — US-D3**:
- Cambios que disparan notificación: `NUEVO → ASIGNADO`, `ASIGNADO → EN_PROGRESO`, `EN_PROGRESO → RESUELTO`, `CUALQUIERA → DEVUELTO`.
- El correo incluye: número de radicado, nuevo estado, link directo al caso.
- La notificación debe enviarse en menos de 2 minutos desde el evento.
- Si el correo falla, se registra en logs y se reintenta máximo 3 veces con backoff exponencial.

---

#### Épica E — Triage y Asignación (Admin)

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-E1** | Como admin de triage, veo una bandeja de solicitudes nuevas ordenadas por fecha y prioridad | 5 | Must |
| **US-E2** | Como admin, puedo cambiar categoría, prioridad y agregar notas internas a un caso | 5 | Must |
| **US-E3** | Como admin, puedo asignar un caso a una dependencia/equipo/agente específico | 5 | Must |
| **US-E4** | Como admin, puedo devolver un caso a la ciudadanía solicitando información faltante | 3 | Must |

**Criterios de aceptación — US-E3**:
- Al asignar, el sistema registra: dependencia, agente (opcional), timestamp.
- El estado cambia automáticamente a `ASIGNADO`.
- Se publica el evento `CasoAsignado` que dispara notificación al agente.
- Un caso solo puede ser reasignado por admin o por el agente actual.

---

#### Épica F — Ejecución por Dependencias

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-F1** | Como agente, puedo actualizar el estado del caso (`en progreso`, `en espera`, `resuelto`) | 5 | Must |
| **US-F2** | Como agente, puedo registrar nota de resolución y cerrar el caso | 3 | Must |

**Criterios de aceptación — US-F2**:
- La nota de resolución es obligatoria al cerrar (mín. 20 caracteres).
- Al cerrar, el estado pasa a `RESUELTO` y se registra la fecha de resolución efectiva.
- Se calcula y persiste el tiempo total de resolución (para SLA).
- La ciudadanía recibe notificación de cierre.

---

#### Épica G — Reportería Básica

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-G1** | Como gerente, veo un dashboard con conteos de casos abiertos/cerrados, por categoría y antigüedad | 5 | Must |
| **US-G2** | Como gerente, puedo filtrar el dashboard por categoría, dependencia y rango de fechas | 5 | Must |

---

#### Épica H — Fundaciones de Plataforma

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-H1** | Como auditor/a, puedo consultar la bitácora de auditoría por usuario, fecha y tipo de acción | 3 | Must |
| **US-H2** | Como operador/a, el sistema expone métricas de salud (latencia, errores, throughput) en Grafana | 5 | Must |

**Subtotal MVP**: **86 SP** (+ 23 SP técnicos Sprint 0)

---

### Release 2 — Madurez Operacional

**Objetivo**: Automatización de SLA, notificaciones SMS, integración con GIS y sistemas legados, gobierno de datos.

---

#### Épica I — Motor de Flujo y SLA

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-I1** | Como admin, puedo configurar metas de SLA por categoría (horas de acuse / horas de resolución) | 8 | Must |
| **US-I2** | Como gerente, veo riesgo de incumplimiento de SLA y casos ya vencidos para escalar proactivamente | 8 | Must |
| **US-I3** | Como admin, puedo configurar reglas de enrutamiento automático por categoría y zona geográfica | 5 | Should |

**Criterios de aceptación — US-I1**:
- La configuración es por tipo de categoría + subcategoría (granular).
- Permite distintos calendarios (hábiles vs. calendario).
- Los cambios de política aplican a casos nuevos; los casos existentes conservan la política al momento de radicación.

---

#### Épica J — Notificaciones Avanzadas

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-J1** | Como ciudadano/a, puedo activar notificaciones SMS (OTP de validación de teléfono) | 8 | Should |
| **US-J2** | Como funcionario/a, puedo usar plantillas de mensaje predefinidas para mantener comunicaciones consistentes | 5 | Could |

---

#### Épica K — Integraciones Externas

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-K1** | Como ciudadano/a, puedo seleccionar mi dirección en un mapa (geocodificación GIS) al radicar | 8 | Should |
| **US-K2** | Como dependencia, los casos asignados se sincronizan automáticamente con el sistema legado de órdenes de trabajo | 13 | Should |

**Criterios de aceptación — US-K2**:
- La sincronización ocurre en menos de 5 minutos desde la asignación.
- Si el sistema legado no está disponible, el caso sigue operando en CiudadApp; la sincronización se reintenta con cola dead-letter.
- Los errores de sincronización se alertan en el panel de operaciones.

---

#### Épica L — Gobierno de Datos

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-L1** | Como admin, puedo configurar políticas de retención para adjuntos y casos cerrados (anonimización/eliminación) | 5 | Must |
| **US-L2** | Como responsable de seguridad, puedo exportar logs de auditoría a SIEM o archivo externo | 8 | Should |

**Subtotal Release 2**: **81 SP**

---

### Release 3 — Escala y Accesibilidad

**Objetivo**: Analítica avanzada, accesibilidad WCAG, datos abiertos, resiliencia operacional.

---

#### Épica M — Analítica y Reportes de Desempeño

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-M1** | Como gerente, veo distribución de tiempos de resolución (percentiles P50/P90/P99) por categoría y zona | 8 | Should |
| **US-M2** | Como gerente, puedo exportar cualquier reporte a CSV para compartir con interesados | 8 | Should |
| **US-M3** | Como analista de datos, puedo descargar un extracto anonimizado de datos abiertos (Open Data) | 13 | Could |

---

#### Épica N — Accesibilidad e Inclusión

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-N1** | Como ciudadano/a con discapacidad, el portal cumple WCAG 2.1 AA para garantizar acceso universal | 8 | Must |
| **US-N2** | Como ciudadano/a sin cuenta, puedo consultar el estado de mi solicitud con número de radicado + código OTP | 5 | Could |

---

#### Épica O — Confiabilidad Operacional

| ID | Historia de Usuario | SP | Prioridad MoSCoW |
|---|---|---:|---|
| **US-O1** | Como operador, puedo realizar despliegues blue/green para eliminar tiempo de inactividad planificado | 8 | Should |
| **US-O2** | Como operador, el sistema tiene rate limiting granular y protección contra abuso automatizada | 5 | Should |

**Subtotal Release 3**: **55 SP**

---

## 5. Totales del Backlog

| Release | Objetivo | SP | Sprints estimados (vel. 40 SP/sprint) |
|---|---|---:|---:|
| Sprint 0 (Enablers) | Infraestructura / DevOps | 23 SP | 1 sprint |
| Release 1 — MVP | Radicación + Triage + Resolución básica | 86 SP | 3 sprints |
| Release 2 — Madurez | SLA + Integraciones + Notif avanzadas | 81 SP | 3 sprints |
| Release 3 — Escala | Analítica + A11y + Confiabilidad | 55 SP | 2 sprints |
| **Total** | | **245 SP** | **~9 sprints (~18 semanas)** |

> El Sprint 0 ocurre en paralelo con la planificación inicial y preparación del equipo.

---

## 6. Sprint Goals (Objetivos de Sprint por Release)

### Release 1 — MVP

| Sprint | Goal | Épicas incluidas |
|---|---|---|
| **Sprint 0** | "La plataforma tiene infraestructura, CI/CD y base de datos lista para desarrollo" | T1–T6 |
| **Sprint 1** | "Un ciudadano puede registrarse, radicar una solicitud y recibirla" | A1–A4, B1–B2, H2 |
| **Sprint 2** | "El admin puede hacer triage y asignar; el agente puede actualizar y cerrar" | E1–E4, F1–F2, D1–D3 |
| **Sprint 3** | "El ciudadano puede hacer seguimiento; el gerente ve reportes básicos y existe auditoría" | C1–C2, G1–G2, H1 |

### Release 2

| Sprint | Goal | Épicas incluidas |
|---|---|---|
| **Sprint 4** | "Los SLAs están configurados y el sistema alerta incumplimientos automáticamente" | I1–I3 |
| **Sprint 5** | "Los casos se sincronizan con GIS y sistemas legados; SMS habilitado" | K1–K2, J1–J2 |
| **Sprint 6** | "La plataforma cumple políticas de retención de datos y exporta logs de auditoría" | L1–L2 |

### Release 3

| Sprint | Goal | Épicas incluidas |
|---|---|---|
| **Sprint 7** | "El portal es accesible (WCAG 2.1 AA) y el seguimiento anónimo está disponible" | N1–N2 |
| **Sprint 8** | "Los reportes avanzados están listos, se pueden exportar y se publican datos abiertos" | M1–M3, O1–O2 |

---

## 7. Notas de Estimación Lean

### Cómo usamos los Story Points

Los SP representan **esfuerzo relativo** (complejidad + incertidumbre + trabajo), no horas. El equipo usa **Planning Poker** con escala Fibonacci.

**Historias de referencia (anclas)**:
- `US-A4` (2 SP) — Enviar confirmación con número de radicado: lógica simple, una API, sin integraciones.
- `US-A1` (3 SP) — Crear solicitud con validaciones: lógica de dominio moderada, sin integraciones externas.
- `US-E3` (5 SP) — Asignar caso: lógica de negocio, cambio de estado, evento, notificación básica.
- `US-I1` (8 SP) — Configurar motor SLA: lógica compleja, múltiples reglas, efectos secundarios.
- `US-K2` (13 SP) — Integración con legado: alta incertidumbre, dependencia externa, anti-corruption layer.

### Principios de estimación aplicados

1. **Estimar en equipo** — Planning Poker evita anclas cognitivas individuales.
2. **Calibrar en Sprint 1-2** — Medir velocidad real antes de comprometer fechas al stakeholder.
3. **Fraccionar > 8 SP** — Si una historia vale 13 SP pero puede dividirse, dividirla.
4. **Puntos altos = riesgo** — Si no hay consenso, es señal de que hay supuestos ocultos; investigar antes de estimar.
5. **No incluir spikes en el commitments** — Los spikes de investigación (p. ej., validar integración con legado) son ítems separados de 2-4 SP que se hacen antes de estimar la historia real.

### Técnica de corte (slicing)

Para mantener historias pequeñas y entregables en un sprint, usamos el patrón **SPIDR**:
- **S**pike → investigar antes de implementar
- **P**aths → implementar un camino feliz primero, luego errores
- **I**nterfaces → UI primero (stub backend), luego integración real
- **D**ata → implementar con datos mínimos, ampliar luego
- **R**ules → implementar la regla principal, luego casos borde
