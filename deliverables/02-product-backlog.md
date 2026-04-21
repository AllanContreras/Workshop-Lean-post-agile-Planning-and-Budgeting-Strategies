# Lista Priorizada del Producto (Backlog) — Mapa de Historias (Épicas + Historias de Usuario + Puntos de Historia)

**Escala**: Puntos de Historia (Fibonacci: 1, 2, 3, 5, 8, 13)

## 0) Mapeo de Historias de Usuario (Actividades → Pasos → Historias)
Este es un mapa de historias simplificado. Léelo de izquierda a derecha como el viaje del usuario, y de arriba hacia abajo como “slices” por entrega.

### Actividades
1. **Radicar una solicitud**
2. **Hacer seguimiento y comunicarse**
3. **Triage y asignación (admin)**
4. **Ejecución por dependencias**
5. **SLA y reportería**
6. **Fundaciones de plataforma**

---

## 1) Corte MVP (Entrega 1) — Priorizado
Objetivo: la ciudadanía puede radicar, seguir y recibir actualizaciones; administración puede hacer triage/asignar; dependencias pueden resolver; reportería básica.

### Épica A — Radicación ciudadana (MVP)
- **US-A1 (3 SP)** Como ciudadano/a, puedo crear una solicitud eligiendo una categoría y describiendo el problema para que el municipio actúe.
- **US-A2 (5 SP)** Como ciudadano/a, puedo indicar una ubicación (dirección + pin en mapa) para que el caso sea accionable.
- **US-A3 (3 SP)** Como ciudadano/a, puedo adjuntar fotos (hasta N MB) para que el equipo pueda evaluar el problema.
- **US-A4 (2 SP)** Como ciudadano/a, recibo una confirmación con número de radicado para poder hacer seguimiento.

### Épica B — Autenticación y acceso
- **US-B1 (5 SP)** Como usuario/a, puedo iniciar sesión con SSO de gobierno (OIDC) para que el acceso sea seguro y estandarizado.
- **US-B2 (3 SP)** Como admin, tengo acceso por roles (triage/agente/gerencia) para controlar permisos.

### Épica C — Seguimiento de casos (ciudadanía)
- **US-C1 (3 SP)** Como ciudadano/a, puedo ver mi lista de casos con el estado actual para saber qué está pasando.
- **US-C2 (3 SP)** Como ciudadano/a, puedo ver la línea de tiempo del caso (historial de estados + timestamps) para que el avance sea transparente.

### Épica D — Mensajería y notificaciones (básico)
- **US-D1 (5 SP)** Como ciudadano/a, puedo enviar un mensaje en mi caso para aportar información adicional.
- **US-D2 (5 SP)** Como funcionario/a, puedo responder mensajes de la ciudadanía para aclarar requerimientos.
- **US-D3 (5 SP)** Como ciudadano/a, recibo notificaciones por correo en cambios de estado importantes para estar informado/a.

### Épica E — Triage y asignación (admin)
- **US-E1 (5 SP)** Como admin, puedo ver una bandeja de solicitudes nuevas para poder procesarlas.
- **US-E2 (5 SP)** Como admin, puedo cambiar categoría/prioridad y agregar notas internas para que la clasificación sea correcta.
- **US-E3 (5 SP)** Como admin, puedo asignar un caso a una dependencia/equipo para que la responsabilidad sea clara.
- **US-E4 (3 SP)** Como admin, puedo devolver un caso a la ciudadanía por información faltante para mejorar la calidad de datos.

### Épica F — Ejecución por dependencias
- **US-F1 (5 SP)** Como agente de dependencia, puedo actualizar el estado del caso (en progreso / en espera / resuelto) para que el trabajo quede trazado.
- **US-F2 (3 SP)** Como agente de dependencia, puedo registrar la nota de resolución y cerrar el caso para que la ciudadanía reciba el resultado.

### Épica G — Reportería (básico)
- **US-G1 (5 SP)** Como gerente/directivo, puedo ver un tablero con conteos abiertos/cerrados y antigüedad para visualizar la carga.
- **US-G2 (5 SP)** Como gerente/directivo, puedo filtrar KPIs por categoría y rango de fechas para analizar tendencias.

### Épica H — Fundaciones de plataforma
- **US-H1 (3 SP)** Como auditor/a, puedo ver una bitácora de auditoría de acciones clave (cambios de estado, asignaciones) para garantizar responsabilidad.
- **US-H2 (5 SP)** Como operador/a, el sistema genera logs/métricas para poder diagnosticar incidentes.

**Subtotal MVP (SP)**: 86 SP

---

## 2) Entrega 2 (Post‑MVP)
Objetivo: automatización de SLA, mejor enrutamiento, notificaciones más ricas, integraciones.

### Épica I — Flujo y SLA
- **US-I1 (8 SP)** Como admin, puedo configurar metas de SLA por categoría (acuse/resolución) para formalizar expectativas.
- **US-I2 (8 SP)** Como gerente/directivo, puedo ver riesgo de incumplimiento de SLA y casos incumplidos para escalar de forma proactiva.
- **US-I3 (5 SP)** Como admin de triage, puedo enrutar automáticamente casos por reglas (categoría + zona) para acelerar el despacho.

### Épica J — Notificaciones avanzadas
- **US-J1 (8 SP)** Como ciudadano/a, puedo activar notificaciones SMS para recibir actualizaciones oportunas.
- **US-J2 (5 SP)** Como funcionario/a, puedo enviar mensajes con plantillas para mantener comunicaciones consistentes.

### Épica K — Integraciones
- **US-K1 (8 SP)** Como admin, puedo validar direcciones vía GIS/geocodificación para que las ubicaciones sean confiables.
- **US-K2 (13 SP)** Como dependencia, puedo sincronizar casos con un sistema legado de órdenes de trabajo/ticketing para que la ejecución siga en herramientas existentes.

### Épica L — Gobierno de datos
- **US-L1 (5 SP)** Como admin, puedo configurar retención para adjuntos y casos cerrados para cumplir normativa.
- **US-L2 (8 SP)** Como responsable de seguridad, puedo exportar logs de auditoría a SIEM/archivo para soportar investigaciones.

**Subtotal Entrega 2 (SP)**: 81 SP

---

## 3) Entrega 3 (Optimización y Escala)
Objetivo: rendimiento a escala, analítica más rica, accesibilidad, resiliencia.

### Épica M — Analítica y reportes de desempeño
- **US-M1 (8 SP)** Como gerente/directivo, puedo ver distribuciones de tiempos de resolución por categoría/zona para medir desempeño.
- **US-M2 (8 SP)** Como gerente/directivo, puedo exportar reportes (CSV) para compartir con interesados.
- **US-M3 (13 SP)** Como analista, puedo construir un extracto de datos abiertos (anonimizado) para aumentar transparencia.

### Épica N — Accesibilidad y UX
- **US-N1 (8 SP)** Como ciudadano/a, el portal cumple WCAG 2.1 AA para que todas las personas lo puedan usar.
- **US-N2 (5 SP)** Como ciudadano/a, puedo hacer seguimiento sin iniciar sesión usando número de radicado + OTP para que el acceso sea inclusivo (según política).

### Épica O — Confiabilidad
- **US-O1 (8 SP)** Como operador/a, puedo desplegar con blue/green para minimizar caídas.
- **US-O2 (5 SP)** Como operador/a, puedo configurar rate limiting y protección contra abuso para que el sistema sea resiliente.

**Subtotal Entrega 3 (SP)**: 55 SP

---

## 4) Totales de la Lista Priorizada
- **MVP**: 86 SP
- **Entrega 2**: 81 SP
- **Entrega 3**: 55 SP
- **Total**: 222 SP

## 5) Notas de Estimación Lean (cómo hacerlo en clase)
- Haz un taller de **mapeo de historias** de 60–90 min para confirmar cortes (slices).
- Elige **2 historias de referencia** (p. ej., US-A1 = 3 SP, US-K2 = 13 SP) y estima por comparación.
- Estima ítems inciertos con puntos más altos (riesgo/desconocidos).
- Tras Sprint 1–2, reemplaza supuestos con velocidad medida.
