# Workshop — Lean Post-Agile Planning and Budgeting Strategies
## CiudadApp: Plataforma Municipal de Solicitudes y Quejas Ciudadanas
## Autores: Stiven Esneider Pardo Gutiérrez, Allan Steef Contreras Rodriguez, Josué David Hernandez Martinez. 
---

## Descripción del Proyecto

Este repositorio contiene los entregables del workshop de diseño y planeación de una plataforma web para la gestión de solicitudes y quejas ciudadanas en un municipio. La plataforma, denominada **CiudadApp**, permite a la ciudadanía radicar solicitudes de servicios municipales (alumbrado público, residuos, infraestructura), hacer seguimiento de su estado y comunicarse con las autoridades locales. Los administradores pueden asignar solicitudes a dependencias, monitorear tiempos de resolución y generar reportes de desempeño.


---

## Estructura del Repositorio

```
Workshop-Lean-post-agile-Planning-and-Budgeting-Strategies/
│
├── README.md                          ← Este archivo
│
└── deliverables/
    ├── 01-high-level-design.md        ← Diseño de arquitectura de alto nivel
    ├── 02-product-backlog.md          ← Backlog del producto (Épicas + User Stories)
    └── 03-budget.md                   ← Presupuesto de desarrollo (modelo Lean/Scrum)
```

---

## Entregables

### 01 — Documento de Diseño de Alto Nivel
**Archivo**: `deliverables/01-high-level-design.md`

Contiene el diseño arquitectónico completo de CiudadApp, estructurado según el **modelo C4** (Contexto → Contenedores → Componentes). Incluye:

- **Propósito y alcance**: descripción de la plataforma y los 7 roles de usuario identificados.
- **Objetivos de calidad (ATAM)**: atributos de disponibilidad, escalabilidad, seguridad, trazabilidad y modificabilidad con metas medibles.
- **Decisiones de arquitectura (ADRs)**: justificación de las 5 decisiones clave — monolito modular para el MVP, CQRS para reportería, Event Sourcing para auditoría, patrón BFF y despliegue en Kubernetes.
- **Diagramas Mermaid**:
  - Diagrama de Contexto del Sistema (C4 Nivel 1)
  - Diagrama de Contenedores (C4 Nivel 2)
  - Diagrama de Componentes del módulo core (C4 Nivel 3)
  - Diagrama de secuencia del ciclo de vida de una solicitud
  - Modelo Entidad-Relación (ER)
- **Metáfora del sistema**: descripción de la arquitectura como una "Fábrica de Servicios Municipales" para audiencias no técnicas.
- **Arquitectura de seguridad**: modelo de defensa en profundidad con 7 capas y controles alineados a la Ley 1581 de 2012 (Habeas Data Colombia).
- **Estrategia de observabilidad**: SLIs y SLOs con métricas, logs y trazas distribuidas.
- **Pipeline CI/CD** y configuración de despliegue en Kubernetes.
- **Hoja de ruta de arquitectura**: evolución por fases desde MVP hasta microservicios.

---

### 02 — Backlog del Producto
**Archivo**: `deliverables/02-product-backlog.md`

Contiene la lista priorizada del producto organizada mediante **User Story Mapping**, con épicas, historias de usuario y puntos de historia (escala Fibonacci). Incluye:

- **Definición de Terminado (DoD)**: 9 criterios que toda historia debe cumplir antes de considerarse completada.
- **Mapa de historias de usuario**: actividades organizadas por viaje del usuario y prioridad de entrega.
- **Épica Técnica T (Sprint 0)**: enablers de infraestructura, CI/CD y base de datos (23 SP).
- **Release 1 — MVP (86 SP)**: radicación ciudadana, autenticación, seguimiento de casos, mensajería, triage, ejecución por dependencias y reportería básica. Incluye criterios de aceptación detallados por historia.
- **Release 2 — Madurez (81 SP)**: motor de SLA configurable, notificaciones SMS, integraciones con GIS y sistemas legados, gobierno de datos.
- **Release 3 — Escala (55 SP)**: analítica avanzada, accesibilidad WCAG 2.1 AA, datos abiertos y confiabilidad operacional.
- **Sprint Goals**: objetivos claros para cada uno de los 9 sprints del proyecto.
- **Notas de estimación Lean**: historias de referencia como anclas, técnica SPIDR para fraccionamiento y principios de Planning Poker.

**Total del backlog**: 245 Story Points en 9 sprints (~18 semanas).

---

### 03 — Presupuesto de Desarrollo
**Archivo**: `deliverables/03-budget.md`

Contiene el modelo financiero del proyecto basado en técnicas **Lean/Scrum**, derivando el costo a partir de la velocidad del equipo y el backlog estimado. Incluye:

- **Metodología Scrum para presupuestos**: explicación paso a paso de cómo se deriva el costo desde los Story Points hasta el presupuesto final.
- **Supuesto de velocidad**: rango conservador (30 SP/sprint), nominal (40 SP/sprint) y optimista (50 SP/sprint).
- **Estimación de cronograma**: número de sprints por escenario para el total (245 SP) y desglose por release.
- **Composición del equipo**: 9 roles con tarifas mid-market para Bogotá, Colombia (COP/hora y referencia USD), dedicación por rol y costo por sprint.
- **Costos de herramientas y plataforma**: Jira, CI/CD, monitoreo, nube (dev/staging), correo y SMS.
- **Presupuesto total por escenario**: con y sin contingencia del 15%.
- **Presupuesto por fase**: desglose de inversión por hito (Sprint 0, MVP, Madurez, Escala).
- **Costo Total de Propiedad (TCO) a 3 años**: incluye costos de operación, mantenimiento y evolución (~$634K USD).
- **Análisis de sensibilidad**: 5 factores de riesgo con impacto económico cuantificado.
- **Modelo de autorización**: presupuesto base + reserva de contingencia + reserva de gestión.
- **Notas de contratación colombiana**: diferencias entre planta, contratista independiente y vía proveedor.

**Presupuesto nominal recomendado**: $664,769,000 COP (~$158K USD) incluyendo 15% de contingencia.

---

## Cómo Visualizar los Diagramas

Los diagramas están escritos en sintaxis **Mermaid** y se pueden visualizar de las siguientes formas:

- **VS Code**: instalar la extensión [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid) y abrir la vista previa del archivo `.md`.
- **GitHub**: los diagramas Mermaid se renderizan automáticamente en la vista de archivos Markdown.
- **Online**: copiar el bloque de código en [mermaid.live](https://mermaid.live).

---

## Tecnologías de Referencia del Sistema Diseñado

| Capa | Tecnología propuesta |
|---|---|
| Frontend | React 18 + TypeScript + Vite |
| Backend | .NET 8 (C#) o Node.js (NestJS) |
| Base de datos | PostgreSQL 16 |
| Bus de eventos | Redis Streams / RabbitMQ |
| Contenedores | Docker + Kubernetes / OpenShift |
| Observabilidad | OpenTelemetry + Grafana + Loki + Tempo |
| Autenticación | Keycloak / SSO Gubernamental (OIDC) |
| CI/CD | GitHub Actions / GitLab CI |

---
