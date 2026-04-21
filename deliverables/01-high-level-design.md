# Documento de Diseño de Alto Nivel — Plataforma Municipal de Solicitudes y Quejas Ciudadanas

## 1) Propósito y Alcance
Una plataforma web que permite a la ciudadanía registrar solicitudes/quejas de servicios municipales (p. ej., alumbrado público, aseo/residuos, infraestructura/vías), hacer seguimiento de estado de punta a punta y comunicarse con el municipio. Los administradores pueden hacer triage, asignar a dependencias/contratistas, monitorear SLA/tiempos de resolución y generar reportes de desempeño.

**Usuarios principales**
- **Ciudadano/a**: radica solicitud, adjunta fotos, recibe actualizaciones, envía/recibe mensajes.
- **Centro de contacto (opcional)**: crea solicitudes en nombre de la ciudadanía.
- **Administrador/Triage**: valida, clasifica, prioriza y enruta a la dependencia.
- **Agente de dependencia**: gestiona el caso, actualiza estado, agenda visitas, cierra.
- **Directivo/gerencia**: tableros, KPIs, cuellos de botella, cumplimiento de SLA.

## 2) Requisitos Clave (Funcionales)
- Radicar solicitud con categoría, ubicación (mapa/dirección), descripción y adjuntos.
- Seguimiento del caso: historial de estados, marcas de tiempo, unidad responsable, ETA/fecha estimada.
- Comunicación bidireccional: mensajería en la app + notificaciones por correo/SMS.
- Asignación y flujo de trabajo: reglas de triage, asignación manual, escalamiento.
- Monitoreo de SLA y tiempos de resolución: fechas compromiso, incumplimientos, tiempo a acuse.
- Reportes: volumen por categoría/zona, cumplimiento de SLA, antigüedad de casos pendientes, capacidad/flujo de resolución.

## 3) Atributos de Calidad (No Funcionales)
- **Escalabilidad**: soportar picos (tormentas, emergencias), escalar el portal ciudadano (lecturas intensivas).
- **Disponibilidad**: degradación controlada para funciones no críticas (reportes).
- **Seguridad y privacidad**: protección de PII/datos personales, RBAC, trazas de auditoría, cifrado en reposo y en tránsito.
- **Trazabilidad**: historial de estados inmutable, logs de auditoría para cumplimiento en sector público.
- **Modularidad**: evolución independiente de portal, gestión de casos y reportes.
- **Integración**: identidad (SSO), GIS/direcciones, pasarelas de correo/SMS, almacenamiento documental, ticketing/gestión de activos existente.

## 4) Enfoque de Arquitectura
**Recomendado**: un **monolito modular** (backend modular por dominios) para el MVP, con límites claros entre módulos y opción de separar en servicios más adelante.

Por qué:
- Entrega más rápida y operación más simple al inicio.
- Mantiene escalabilidad (escalado horizontal del backend completo).
- Permite extraer después módulos de alta carga (Notificaciones, Reportería) si se requiere.

**Opciones de despliegue**
- **Híbrido**: componentes de cara al ciudadano en una “landing zone” de nube segura; integraciones vía VPN/Private Link hacia sistemas on‑prem.
- **On‑prem**: plataforma de contenedores (Kubernetes/OpenShift) en el DC gubernamental si es obligatorio.

## 5) Componentes Lógicos (Arquitectura por Metáfora)
La plataforma puede explicarse como una **“Fábrica de Servicios Municipales”**:
- **Recepción (Portal Ciudadano)**: entrada/radicación de solicitudes.
- **Clasificación y Despacho (Triage/Flujo)**: validación, clasificación, enrutamiento.
- **Talleres (Dependencias)**: ejecución y actualizaciones de trabajo en campo.
- **Mensajero (Notificaciones)**: mensajes y alertas.
- **Sala de Control (Reportería)**: tableros de desempeño y seguimiento de SLA.

## 6) Diagrama de Arquitectura del Sistema (Mermaid)
Pega esto en cualquier visor de Mermaid (la vista previa de Markdown en VS Code también lo soporta).

```mermaid
flowchart LR
  %% Frontends
  C[Web Ciudadano / Web Móvil] -->|HTTPS| WAF[WAF / Protección DDoS]
  A[Web Administrativa] -->|HTTPS| WAF
  CC[UI Centro de Contacto (opcional)] -->|HTTPS| WAF

  WAF --> FE[Hosting Frontend (SPA) / CDN]
  FE --> APIGW[API Gateway / BFF]

  %% Identity
  APIGW --> IDP[Proveedor de Identidad (SSO Gov / OAuth2/OIDC)]
  IDP --> APIGW

  %% Backend modules
  APIGW --> CM[Módulo de Gestión de Casos]
  APIGW --> WF[Módulo de Flujo y SLA]
  APIGW --> MSG[Módulo de Mensajería]
  APIGW --> NOTIF[Módulo de Notificaciones]
  APIGW --> REP[Módulo de Reportería]
  APIGW --> INT[Capa de Integración]

  %% Data stores
  CM --> DB[(BD Principal: PostgreSQL)]
  WF --> DB
  MSG --> DB
  REP --> DWH[(BD Analítica / Data Warehouse)]

  %% Files
  CM --> OBJ[(Almacenamiento de Objetos: Adjuntos)]

  %% Async
  APIGW --> Q[(Bus de Eventos / Cola)]
  Q --> NOTIF
  Q --> REP

  %% External services
  NOTIF --> SMS[Pasarela SMS]
  NOTIF --> EMAIL[Servicio de Correo]
  INT --> GIS[GIS / Direcciones y Geocodificación]
  INT --> LEG[Sistemas Legados: Activos / Ticketing / CRM]
  INT --> DOC[Gestión Documental / Archivo]

  %% Observability
  APIGW --> OBS[Logs/Métricas/Tracing]
  CM --> OBS
  WF --> OBS
  NOTIF --> OBS
```

## 7) Modelo de Datos (Alto Nivel)
Entidades principales:
- **Solicitud/Caso**: id, tipo/categoría, descripción, ubicación, contacto ciudadano (PII), prioridad, estado, timestamps.
- **HistorialDeEstado**: case_id, from_status, to_status, changed_by, changed_at.
- **Asignación**: case_id, dependencia/equipo/usuario, assigned_at, due_at.
- **HiloDeMensajes/Mensaje**: case_id, participantes, mensajes, referencias a adjuntos.
- **PolíticaSLA**: categoría → tiempos objetivo (acuse/resolución), calendarios.
- **BitácoraAuditoría**: usuario/acción/entidad/tiempo/ip.

## 8) Seguridad, Cumplimiento y Gobierno
- **AuthN/AuthZ**: OIDC con SSO de gobierno; RBAC por rol + dependencia.
- **Mínimo privilegio**: la ciudadanía solo accede a sus casos; funcionarios según su ámbito.
- **Manejo de PII**: minimización de datos; cifrado en reposo; retención configurable.
- **Auditabilidad**: transiciones de estado inmutables; auditoría append-only.
- **Integración segura**: enlaces privados; llaves/secretos en vault.

## 9) Notas de Escalabilidad y Rendimiento
- CDN para estáticos y el portal ciudadano.
- Escalado horizontal del backend detrás del API gateway.
- Cola asíncrona para notificaciones/reportes para no frenar actualizaciones de casos.
- Almacén analítico separado para consultas pesadas/tableros.

## 10) Puntos de Integración (Típicos en IT Público)
- Proveedor nacional/municipal de identidad (SSO).
- Servicios GIS y de direcciones.
- Proveedor de correo/SMS bajo contratación pública.
- Ticketing/gestión de activos (órdenes de trabajo) existentes cuando aplique.
- Gestión documental/archivo para cumplimiento.

## 11) Elecciones Tecnológicas (Ejemplo; adaptable)
- Frontend: React/Vue + TypeScript.
- Backend: .NET / Java / Node.js (según estándares locales).
- BD: PostgreSQL transaccional; warehouse opcional para analítica.
- Almacenamiento de objetos: compatible S3 / Azure Blob.
- Observabilidad: OpenTelemetry + logging centralizado.

## 12) Riesgos y Mitigaciones
- **Retrasos de integración** → contratos de API temprano, stubs/mocks, trabajo en paralelo.
- **PII/cumplimiento** → taller de clasificación de datos + política de retención desde el inicio.
- **Crecimiento de alcance** → mapa de historias + corte MVP con criterios de aceptación estrictos.
