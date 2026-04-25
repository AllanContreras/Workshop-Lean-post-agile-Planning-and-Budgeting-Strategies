# Documento de Diseño de Alto Nivel
## Plataforma Municipal de Solicitudes y Quejas Ciudadanas — CiudadApp

> **Versión**: 2.0 · **Fecha**: Abril 2026 · **Enfoque**: Monolito Modular → Microservicios-ready

---

## 1. Propósito y Alcance

**CiudadApp** es una plataforma web multicanal que permite a la ciudadanía registrar solicitudes de servicios municipales (alumbrado, residuos, infraestructura, espacio público), hacer seguimiento en tiempo real y comunicarse con la entidad. Los administradores pueden hacer triage, asignar a dependencias, monitorear SLAs y generar reportes de desempeño.

### Usuarios del sistema

| Rol | Descripción | Nivel de acceso |
|---|---|---|
| **Ciudadano/a** | Radica solicitudes, adjunta evidencia, hace seguimiento | Portal público (autenticado o radicado anónimo) |
| **Centro de contacto** | Crea solicitudes en representación de la ciudadanía | UI especializada |
| **Administrador / Triage** | Valida, clasifica, prioriza, enruta | Panel de gestión |
| **Agente de dependencia** | Gestiona el caso, actualiza estado, cierra | Panel de dependencia |
| **Directivo / Gerente** | Tableros de KPIs, reportes de SLA | Dashboard ejecutivo |
| **Auditor** | Consulta de bitácora de auditoría | Solo lectura, trazabilidad |
| **Operador DevOps** | Monitoreo de infraestructura, alertas | Plataforma de observabilidad |

---

## 2. Objetivos de Calidad (Quality Attribute Scenarios)

Estos atributos orientan cada decisión de diseño. Se expresan como escenarios medibles (basado en el método ATAM).

| Atributo | Escenario | Meta |
|---|---|---|
| **Disponibilidad** | El portal ciudadano debe operar durante pico (emergencias climáticas) | ≥ 99.5% mensual (portal ciudadano); reportes pueden degradar a 99.0% |
| **Escalabilidad** | Pico de 5× el tráfico normal (tormentas, cortes masivos) | Escalar horizontalmente sin redeploy manual en < 3 min |
| **Tiempo de respuesta** | Radicación de solicitud end-to-end | < 3 segundos (P95) bajo carga normal |
| **Seguridad** | Acceso a datos PII de terceros | 0 brechas de datos; RBAC por rol + dependencia; cifrado AES-256 en reposo |
| **Trazabilidad** | Historial de un caso desde radicación hasta cierre | Inmutable, append-only, exportable para auditoría |
| **Modificabilidad** | Agregar una nueva categoría de servicio | Sin cambio de código; solo configuración/datos |
| **Interoperabilidad** | Integración con sistema legado de órdenes de trabajo | Sincronización bidireccional en < 5 minutos |

---

## 3. Decisiones de Arquitectura (ADRs)

### ADR-01: Monolito Modular para el MVP

**Contexto**: Se necesita entregar valor rápido con un equipo pequeño, pero el sistema debe crecer.

**Decisión**: Adoptar un **monolito modular** con dominios de negocio claramente delimitados como módulos internos (paquetes/namespaces). Los módulos se comunican por interfaces bien definidas, no por acceso directo a la base de datos del otro.

**Consecuencias**:
- (+) Ciclo de desarrollo y despliegue más simple en el MVP.
- (+) Un solo repositorio; onboarding más rápido del equipo.
- (+) Escalado horizontal del proceso completo cubre picos del MVP.
- (−) No se puede escalar módulos individualmente hasta extraerlos.
- **Criterio de extracción**: si Notificaciones o Reportería consumen > 30% de CPU/memoria del proceso, se extraen como servicios independientes.

### ADR-02: CQRS para el módulo de reportería

**Contexto**: Las consultas de dashboards y reportes son complejas, lentas y de solo lectura; contaminarían el modelo de escritura (transaccional).

**Decisión**: Separar el modelo de escritura (Commands) del modelo de lectura (Queries). Los eventos de dominio se proyectan asincrónicamente a un almacén analítico optimizado para lectura.

**Consecuencias**:
- (+) Consultas de reporting no afectan la latencia de radicación/actualización de casos.
- (+) El modelo de lectura puede ser desnormalizado para consultas complejas.
- (−) Consistencia eventual entre escritura y lectura (aceptable para reportes).

### ADR-03: Event Sourcing para la bitácora de auditoría

**Contexto**: El sector público exige trazabilidad completa e inmutable de cada acción sobre un caso.

**Decisión**: Cada cambio de estado y acción relevante se almacena como un **evento inmutable** en la tabla `EventosDominio`. El estado actual del caso se reconstruye a partir de la proyección de estos eventos.

**Consecuencias**:
- (+) Auditoría completa y reproducible sin campos adicionales de logging.
- (+) El historial del caso es un ciudadano de primera clase en el modelo.
- (−) Mayor complejidad en lecturas (requiere proyección); se mitiga con vistas/snapshots.

### ADR-04: API Gateway + BFF (Backend for Frontend)

**Contexto**: El portal ciudadano (móvil-first) y el panel administrativo tienen necesidades de datos muy distintas.

**Decisión**: Un API Gateway único maneja autenticación, rate limiting y routing. Se implementa un patrón **BFF** donde cada frontend tiene su propio adapter/aggregation layer que compone las llamadas al backend.

**Consecuencias**:
- (+) Los frontends no cargan datos que no necesitan.
- (+) Evolución independiente de cada UI sin romper contratos de la API core.

### ADR-05: Despliegue en contenedores (Docker + Kubernetes/OpenShift)

**Contexto**: La entidad puede exigir on-premise o nube gubernamental; el sistema debe ser portable.

**Decisión**: Todo el sistema se empaqueta en contenedores Docker orquestados con Kubernetes. En cloud: managed K8s (AKS/GKE/EKS). On-prem: OpenShift o K3s.

**Consecuencias**:
- (+) Portabilidad entre ambientes (dev, staging, producción, gov-cloud).
- (+) Rolling deployments y rollback sin downtime.

---

## 4. Arquitectura del Sistema — Modelo C4

El modelo C4 describe el sistema en capas: Contexto → Contenedores → Componentes.

### 4.1 Nivel 1: Diagrama de Contexto del Sistema

```mermaid
flowchart LR
  classDef persona fill:#08427B,stroke:#052E56,color:#fff
  classDef sistema fill:#1168BD,stroke:#0B4884,color:#fff
  classDef externo fill:#666666,stroke:#444444,color:#fff

  C1(["Ciudadano/a\n[Persona]\nRadica solicitudes\ny hace seguimiento"]):::persona
  C2(["Funcionario Municipal\n[Persona]\nTriage, asignacion\ny resolucion de casos"]):::persona
  C3(["Directivo / Gerente\n[Persona]\nMonitoreo de\nKPIs y SLA"]):::persona

  SYS["CiudadApp\n[Sistema]\nPlataforma web de gestion\nde solicitudes y quejas\nciudadanas municipales"]:::sistema

  E1["SSO / Proveedor de Identidad\n[Sistema Externo]\nAutenticacion gubernamental\nOIDC / OAuth2"]:::externo
  E2["Servicio GIS\n[Sistema Externo]\nGeocodificacion\ny mapas"]:::externo
  E3["Pasarelas Correo y SMS\n[Sistema Externo]\nNotificaciones\nexternas"]:::externo
  E4["Sistemas Legados\n[Sistema Externo]\nTicketing / Activos / CRM\nOrdenes de trabajo"]:::externo
  E5["Gestion Documental\n[Sistema Externo]\nArchivo oficial\nmunicipal"]:::externo

  C1 -->|"Radica y hace seguimiento [HTTPS]"| SYS
  C2 -->|"Gestiona y resuelve casos [HTTPS]"| SYS
  C3 -->|"Consulta KPIs y reportes [HTTPS]"| SYS

  SYS -->|"Autenticacion [OIDC/OAuth2]"| E1
  SYS -->|"Geocodificacion [REST]"| E2
  SYS -->|"Notificaciones [SMTP/API]"| E3
  SYS -->|"Ordenes de trabajo [REST]"| E4
  SYS -->|"Archivo documental [REST]"| E5
```

### 4.2 Nivel 2: Diagrama de Contenedores

Describe los procesos y almacenes de datos que componen CiudadApp.

```mermaid
flowchart TB
  classDef perimetro fill:#8B0000,stroke:#5C0000,color:#fff
  classDef frontend  fill:#1168BD,stroke:#0B4884,color:#fff
  classDef gateway   fill:#08427B,stroke:#052E56,color:#fff
  classDef backend   fill:#1168BD,stroke:#0B4884,color:#fff
  classDef async     fill:#2E7D32,stroke:#1B5E20,color:#fff
  classDef datos     fill:#23517A,stroke:#163450,color:#fff
  classDef externo   fill:#666666,stroke:#444444,color:#fff
  classDef obs       fill:#4A148C,stroke:#2E0060,color:#fff

  subgraph PER["Zona Perimetral"]
    WAF["WAF / Anti-DDoS"]:::perimetro
    CDN["CDN\nEstaticos"]:::perimetro
  end

  subgraph UI["Frontends SPA"]
    FEC["Portal Ciudadano\nReact + TS"]:::frontend
    FEA["Panel Admin\nReact + TS"]:::frontend
    FED["Dashboard Ejecutivo\nReact + TS"]:::frontend
  end

  subgraph API["API Layer"]
    GW["API Gateway\nAuth · Rate limit · Routing"]:::gateway
    BFC["BFF Ciudadano"]:::gateway
    BFA["BFF Admin"]:::gateway
  end

  subgraph BE["Backend — Monolito Modular"]
    MC["Gestion de Casos\nCore Domain"]:::backend
    MW["Flujo y SLA\nReglas · Escalamiento"]:::backend
    MM["Mensajeria\nHilos · Adjuntos"]:::backend
    MN["Notificaciones\nAlertas · Despacho"]:::backend
    MR["Reporteria\nCQRS Read · Proyecciones"]:::backend
    MI["Integracion\nAdaptadores externos"]:::backend
    MA["Auditoria\nEvent log inmutable"]:::backend
    MIAM["IAM / RBAC\nRoles · Sesiones"]:::backend
  end

  subgraph MSG["Mensajeria Asincrona"]
    BUS["Bus de Eventos\nRedis Streams / RabbitMQ"]:::async
  end

  subgraph DB["Datos"]
    PG[("PostgreSQL\nTransaccional")]:::datos
    ES[("Event Store\nAppend-only")]:::datos
    DW[("Data Warehouse\nOLAP / ClickHouse")]:::datos
    OB[("Object Storage\nAdjuntos S3")]:::datos
    RD[("Redis\nCache · Sesiones")]:::datos
  end

  OBS["Observabilidad\nOpenTelemetry · Grafana · Loki · Tempo"]:::obs

  EXT1["Pasarelas\nCorreo / SMS"]:::externo
  EXT2["Servicio GIS\nGeocod."]:::externo
  EXT3["Sistemas\nLegados"]:::externo

  WAF --> CDN & GW
  CDN --> FEC & FEA & FED
  FEC & FEA & FED --> GW
  GW --> RD
  GW --> BFC & BFA
  BFC --> MC & MM
  BFA --> MC & MW & MR
  MC --> PG & ES & BUS
  MW --> PG & BUS
  MM --> PG & OB
  MA --> ES
  MR --> DW
  MIAM --> RD
  BUS --> MN & MR & MA
  MN --> MI
  MI --> EXT1 & EXT2 & EXT3
  GW & MC & MW & MN --> OBS
```

### 4.3 Nivel 3: Componentes del Módulo Core (Gestión de Casos)

```mermaid
flowchart LR
  classDef handler fill:#08427B,stroke:#052E56,color:#fff
  classDef domain  fill:#1168BD,stroke:#0B4884,color:#fff
  classDef infra   fill:#23517A,stroke:#163450,color:#fff

  subgraph MOD["Modulo Gestion de Casos"]
    CMD["Command Handler\nRadicarSolicitud\nActualizarEstado\nCerrarCaso"]:::handler
    QUERY["Query Handler\nConsultarCaso\nListarCasosCiudadano\nListarBandejaAdmin"]:::handler
    DOM["Dominio Caso\nEntidad\nReglas de negocio\nValidaciones"]:::domain
    REPO["Repositorio\nPostgreSQL"]:::infra
    EVTPUB["Publicador de Eventos\nCasoRadicado\nEstadoCambiado\nCasoCerrado"]:::infra
    SLA["Servicio SLA\nCalcula fecha compromiso\nDetecta incumplimiento"]:::domain
  end

  CMD   --> DOM
  CMD   --> SLA
  DOM   --> REPO
  DOM   --> EVTPUB
  QUERY --> REPO
```

---

## 5. Diagrama de Flujo — Ciclo de Vida de una Solicitud

```mermaid
sequenceDiagram
  actor C    as Ciudadano/a
  participant FE    as Portal Web
  participant GW    as API Gateway
  participant CASOS as Modulo Casos
  participant WF    as Flujo / SLA
  participant BUS   as Bus de Eventos
  participant NOTIF as Notificaciones
  participant ADMIN as Panel Admin
  participant DEP   as Panel Dependencia

  rect rgb(13, 71, 161)
    note over C,NOTIF: 1 — Radicacion
    C->>FE: Completa formulario + fotos
    FE->>GW: POST /api/solicitudes [JWT]
    GW->>GW: Valida token OIDC
    GW->>CASOS: RadicarSolicitud(cmd)
    CASOS->>CASOS: Valida dominio y crea Caso
    CASOS->>CASOS: Persiste en PostgreSQL
    CASOS->>BUS: Publica CasoRadicado(id, categoria)
    CASOS-->>GW: 201 Created { radicado_id }
    GW-->>FE: 201 Created
    FE-->>C: Confirmacion + numero de radicado
    BUS->>WF: Calcula SLA deadline
    BUS->>NOTIF: Notifica acuse de recibo
    NOTIF->>C: Email: solicitud recibida
  end

  rect rgb(27, 94, 32)
    note over ADMIN,NOTIF: 2 — Triage y asignacion
    ADMIN->>GW: GET /api/bandeja [JWT admin]
    GW->>CASOS: ListarBandejaAdmin()
    CASOS-->>ADMIN: Lista de casos nuevos
    ADMIN->>GW: POST /api/casos/{id}/asignar
    GW->>CASOS: AsignarCaso(cmd)
    CASOS->>BUS: Publica CasoAsignado(dep, agente)
    BUS->>NOTIF: Notifica al agente
    NOTIF->>DEP: Email: nuevo caso asignado
  end

  rect rgb(74, 20, 140)
    note over DEP,NOTIF: 3 — Resolucion
    DEP->>GW: PUT /api/casos/{id}/estado { resuelto }
    GW->>CASOS: ActualizarEstado(cmd)
    CASOS->>BUS: Publica EstadoCambiado(resuelto)
    BUS->>NOTIF: Notifica cierre
    NOTIF->>C: Email/SMS: solicitud resuelta
  end
```

---

## 6. Metáfora del Sistema — "Fábrica de Servicios Municipales"

Para comunicar la arquitectura a audiencias no técnicas, la plataforma puede describirse como una **fábrica de servicios** con estaciones claramente diferenciadas:

| Metáfora | Componente técnico | Función |
|---|---|---|
| **Recepción** | Portal Ciudadano + BFF | Entrada y radicación de solicitudes |
| **Clasificación y despacho** | Módulo Triage/Flujo + SLA | Validación, categorización, enrutamiento |
| **Talleres** | Panel de Dependencias | Ejecución y actualización del trabajo en campo |
| **Mensajero** | Módulo de Notificaciones + Bus | Comunicación en tiempo real y por correo/SMS |
| **Sala de control** | Dashboard Ejecutivo + Módulo Reportería | KPIs, SLAs, cuellos de botella |
| **Archivo histórico** | Event Store + Bitácora de Auditoría | Trazabilidad inmutable de cada acción |
| **Caja fuerte** | Módulo IAM + RBAC + cifrado | Seguridad, privacidad y control de acceso |

---

## 7. Modelo de Datos — Alto Nivel

### Entidades principales

```mermaid
erDiagram
  CASO {
    uuid id PK
    string numero_radicado
    enum categoria
    string descripcion
    point ubicacion_geo
    string direccion
    enum prioridad
    enum estado
    uuid ciudadano_id FK
    uuid dependencia_id FK
    timestamp creado_en
    timestamp actualizado_en
    timestamp fecha_compromiso_sla
  }

  CIUDADANO {
    uuid id PK
    string nombre
    string email
    string telefono
    string documento_identidad
  }

  HISTORIAL_ESTADO {
    uuid id PK
    uuid caso_id FK
    enum estado_anterior
    enum estado_nuevo
    uuid cambiado_por FK
    timestamp cambiado_en
    string nota
  }

  ASIGNACION {
    uuid id PK
    uuid caso_id FK
    uuid dependencia_id FK
    uuid agente_id FK
    timestamp asignado_en
    timestamp fecha_limite
  }

  MENSAJE {
    uuid id PK
    uuid caso_id FK
    uuid autor_id FK
    enum tipo
    text contenido
    timestamp enviado_en
  }

  ADJUNTO {
    uuid id PK
    uuid referencia_id FK
    enum tipo_referencia
    string nombre_archivo
    string url_objeto
    bigint tamano_bytes
    timestamp subido_en
  }

  POLITICA_SLA {
    uuid id PK
    enum categoria
    int horas_acuse
    int horas_resolucion
    string calendario
  }

  EVENTO_DOMINIO {
    uuid id PK
    uuid agregado_id FK
    string tipo_evento
    jsonb payload
    uuid causado_por FK
    timestamp ocurrido_en
    int version
  }

  BITACORA_AUDITORIA {
    uuid id PK
    uuid usuario_id FK
    string accion
    string entidad
    uuid entidad_id FK
    jsonb cambios
    inet ip_origen
    timestamp registrado_en
  }

  CASO ||--o{ HISTORIAL_ESTADO : "tiene"
  CASO ||--o{ ASIGNACION : "tiene"
  CASO ||--o{ MENSAJE : "tiene"
  CASO ||--o{ ADJUNTO : "tiene"
  CASO }o--|| CIUDADANO : "pertenece a"
  CASO ||--o{ EVENTO_DOMINIO : "genera"
  POLITICA_SLA }o--|| CASO : "aplica a"
```

### Proyecciones CQRS para Reportería (modelo de lectura)

```
vista_kpis_diarios       — conteos por categoría, zona, estado, fecha
vista_cumplimiento_sla   — casos a tiempo vs. incumplidos por dependencia
vista_tiempo_resolucion  — distribución de tiempos por categoría/mes
vista_carga_por_agente   — casos abiertos por agente y dependencia
```

---

## 8. Arquitectura de Seguridad

### Modelo de capas de seguridad (Defense in Depth)

```
[ Internet ]
    ↓
[ WAF / DDoS Protection ] ← Bloqueo de patrones maliciosos, rate limiting global
    ↓
[ TLS 1.3 end-to-end ] ← Todo el tráfico cifrado en tránsito
    ↓
[ API Gateway ] ← Validación JWT, scopes OIDC, rate limiting por usuario
    ↓
[ RBAC por módulo ] ← Ciudadano ≠ Admin ≠ Agente ≠ Directivo
    ↓
[ Mínimo privilegio ] ← Agente solo ve casos de SU dependencia
    ↓
[ Datos cifrados en reposo ] ← AES-256 en PostgreSQL y Object Storage
    ↓
[ PII anonimizado en reportes ] ← El modelo de lectura no expone datos personales
    ↓
[ Event Log inmutable ] ← Append-only; sin UPDATE/DELETE en tabla de auditoría
```

### Controles clave

| Control | Implementación |
|---|---|
| **AuthN** | OIDC con SSO gubernamental; tokens JWT con expiración corta (15 min access, 8h refresh) |
| **AuthZ** | RBAC: roles (`ciudadano`, `triage`, `agente`, `gerente`, `auditor`) + scope de dependencia |
| **PII** | Minimización de datos; separar identificadores ciudadanos en tabla separada; retención configurable |
| **Secretos** | Variables de entorno + Vault (HashiCorp Vault o equivalente del cloud provider) |
| **Integraciones** | VPN / Private Link hacia sistemas legados on-prem; nunca exponer APIs internas a internet |
| **Auditoría** | Toda transición de estado, asignación y login/logout registrado en `BITACORA_AUDITORIA` |
| **Cumplimiento** | Alineado con Ley 1581 de 2012 (Habeas Data Colombia) y principios RGPD para datos personales |

---

## 9. Estrategia de Observabilidad (SLIs / SLOs / SLAs)

### Los tres pilares

| Pilar | Herramienta | Qué mide |
|---|---|---|
| **Métricas** | Prometheus + Grafana | Latencia, throughput, tasa de errores (RED metrics) |
| **Logs** | Loki (structured logging JSON) | Errores de aplicación, trazas de negocio |
| **Trazas distribuidas** | OpenTelemetry + Tempo | Latencia por servicio/módulo, cuellos de botella |

### SLIs y SLOs propuestos

| SLI | SLO Objetivo |
|---|---|
| Disponibilidad portal ciudadano | ≥ 99.5% / mes (≤ 3.6h caída) |
| Latencia radicación (P95) | < 3 segundos |
| Latencia búsqueda de caso (P95) | < 1 segundo |
| Tasa de errores HTTP 5xx | < 0.5% de peticiones |
| Tiempo entrega de notificación (email) | < 2 minutos (P99) |
| Tiempo entrega notificación SMS | < 5 minutos (P99) |

### Alertas críticas

```
ALERT CasosSinAcuseEnSLABreach
  WHEN COUNT(casos WHERE estado='nuevo' AND edad > politica_sla.horas_acuse) > 0
  → Notificar a admin de triage

ALERT ErrorRate5xx
  WHEN rate(http_requests{status=~"5.."}[5m]) / rate(http_requests[5m]) > 0.005
  → PagerDuty / canal de ops

ALERT BacklogCreciente
  WHEN COUNT(casos WHERE estado IN ('nuevo','en_progreso')) > umbral_configurado
  → Dashboard gerencial
```

---

## 10. Arquitectura de Despliegue

### Ambientes

| Ambiente | Propósito | Infraestructura |
|---|---|---|
| **Desarrollo (dev)** | Feature branches, pruebas locales | Docker Compose local |
| **Integration (int)** | PRs, pruebas de integración automáticas | Kubernetes namespace `int` |
| **Staging (stage)** | UAT con datos de prueba, performance testing | Kubernetes namespace `stage` |
| **Producción (prod)** | Ciudadanía real | Kubernetes cluster dedicado |

### Pipeline CI/CD

```
Commit → GitHub Actions/GitLab CI
  ├─ Lint + Tests unitarios (< 5 min)
  ├─ Tests de integración (Testcontainers)
  ├─ Build Docker image → push a registry
  ├─ SAST (Semgrep) + Dependency scan (Trivy)
  ├─ Deploy automático a `int`
  ├─ Smoke tests en `int`
  └─ Deploy a `stage` (manual approval)
       └─ Deploy a `prod` (manual approval + change management)
```

### Configuración Kubernetes (producción)

```yaml
# Ejemplo: deployment del monolito backend
replicas: 3                      # HA activo-activo
resources:
  requests: { cpu: 500m, memory: 512Mi }
  limits:   { cpu: 2000m, memory: 2Gi }
readinessProbe: /health/ready
livenessProbe:  /health/live
HPA:
  minReplicas: 3
  maxReplicas: 12
  targetCPUUtilizationPercentage: 70
```

---

## 11. Elecciones Tecnológicas

| Capa | Opción recomendada | Alternativas |
|---|---|---|
| **Frontend** | React 18 + TypeScript + Vite | Vue 3, Angular |
| **Estilos** | Tailwind CSS + HeadlessUI | MUI, Ant Design |
| **Backend** | .NET 8 (C#) o Node.js (NestJS) | Spring Boot (Java) |
| **ORM** | Entity Framework Core / Prisma | Hibernate, Dapper |
| **BD transaccional** | PostgreSQL 16 | SQL Server (si política gov) |
| **BD analítica** | Vistas materializadas PG → ClickHouse en escala | Redshift, BigQuery |
| **Bus de eventos** | Redis Streams (MVP) → RabbitMQ o Kafka (escala) | Azure Service Bus |
| **Caché** | Redis | Memcached |
| **Object Storage** | MinIO (on-prem) / Azure Blob / S3 | GCS |
| **Contenedores** | Docker + Kubernetes / OpenShift | Docker Swarm |
| **Observabilidad** | OpenTelemetry + Grafana Stack (Prometheus/Loki/Tempo) | Datadog, Azure Monitor |
| **IAM / SSO** | Keycloak (on-prem) / Azure AD B2C / Auth0 | Okta |
| **CI/CD** | GitHub Actions / GitLab CI | Jenkins, Azure DevOps |
| **Secrets** | HashiCorp Vault / Azure Key Vault | AWS Secrets Manager |

---

## 12. Riesgos Arquitectónicos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Integración con legados más compleja de lo esperado | Alta | Alto | Definir contratos de API en Sprint 0; usar adaptadores/anti-corruption layer; habilitar feature flags |
| Retrasos en el aprovisionamiento del SSO gubernamental | Media | Alto | Implementar auth local como fallback desde Sprint 1; migrar a SSO en Sprint 3 |
| Crecimiento del alcance (scope creep) | Alta | Medio | Story map con cortes fijos; backlog priorizado; Product Owner con autoridad de decir "no" |
| Cumplimiento de privacidad (Ley 1581) | Media | Alto | Taller de clasificación de datos en Sprint 0; DPO involucrado desde el inicio |
| Performance de reportes bajo volumen alto | Baja | Medio | CQRS + almacén analítico separado desde el MVP; load testing en staging |
| Resistencia al cambio en dependencias | Media | Medio | Talleres de capacitación; interfaz simple; soporte de cambio (change management) |

---

## 13. Hoja de Ruta de Arquitectura (Evolución por Fases)

```
FASE 1 — MVP (Sprints 1-3)
  Monolito modular + PostgreSQL + Redis + Bus de eventos
  Portal ciudadano + Panel admin básico
  Auth OIDC local (Keycloak) + migración a SSO gov

FASE 2 — Madurez (Sprints 4-6)
  Motor de reglas SLA configurable
  Integración GIS y sistemas legados
  Notificaciones SMS
  Data Warehouse inicial (vistas materializadas)
  Export de datos abiertos (anonimizados)

FASE 3 — Escala y Optimización (Sprints 7+)
  Extracción de módulo Notificaciones como microservicio (si lo justifica la carga)
  Extracción de módulo Reportería a worker independiente
  ClickHouse o equivalente para analítica de gran volumen
  WCAG 2.1 AA completo
  Blue/green deployments
  Integración con SIEM para exportación de logs de auditoría
```
