# 📋 Product Backlog – Envíos Rápidos S.A.

Este backlog está organizado en **sprints** y cada historia contiene su ID, descripción, criterios de aceptación, prioridad y estimación (Story Points).

---

## 🟢 Sprint 1 (Must Have – Impacto inmediato)

### US-01 – Tracking en tiempo real para atención al cliente
**Historia:**  
Como *Agente de atención*, quiero consultar el estado del envío en tiempo real por número de guía, para informar al cliente sin escalar al área operativa.  

**Criterios de aceptación:**  
- Buscar envío por número de guía válido.  
- Ver estado actual, ubicación y última actualización.  
- Mostrar mensaje claro si no existe.  
- Permitir copiar enlace de seguimiento.  

**Prioridad:** Alta  
**Estimación:** 8 SP  

---

### US-02 – Registro de envíos integrado al planificador
**Historia:**  
Como *Operador de registro*, quiero crear un envío con validación de datos y que se encole automáticamente al planificador, para evitar re-trabajo y errores.  

**Criterios de aceptación:**  
- Validar datos obligatorios (remitente, destinatario, dirección normalizada, peso).  
- Generar guía automáticamente.  
- Envío entra en cola de optimización.  

**Prioridad:** Alta  
**Estimación:** 13 SP  

---

### US-03 – Optimización básica de rutas (MVP)
**Historia:**  
Como *Planificador de rutas*, quiero generar rutas iniciales con distancia total mínima, para reducir kilómetros y combustible.  

**Criterios de aceptación:**  
- Tomar lista de envíos del día.  
- Generar rutas simples (heurística básica).  
- Exportar archivo para conductores.  

**Prioridad:** Alta  
**Estimación:** 5 SP  

---

## 🟡 Sprint 2 (Should Have – Mejora fuerte de eficiencia)

### US-04 – Optimización avanzada de rutas con ETA
**Historia:**  
Como *Planificador*, quiero generar rutas optimizadas con tiempo estimado de llegada, para reducir costos y mejorar puntualidad.  

**Criterios de aceptación:**  
- Optimización por distancia, tiempo y capacidad.  
- ETAs calculados por parada.  
- Re-asignación dinámica de paradas si hay cambios.  

**Prioridad:** Media-Alta  
**Estimación:** 13 SP  

---

### US-05 – App de conductor con confirmación de entregas
**Historia:**  
Como *Conductor*, quiero ver mi ruta en una app y confirmar entregas, para cumplir tiempos y notificar incidencias.  

**Criterios de aceptación:**  
- Ver paradas ordenadas con mapa.  
- Confirmar entregado / no entregado.  
- Reportar incidencias desde la app.  

**Prioridad:** Media-Alta  
**Estimación:** 8 SP  

---

### US-06 – Alertas automáticas por retrasos
**Historia:**  
Como *Cliente*, quiero recibir alertas si mi envío se retrasa más de 30 min, para ajustar mi disponibilidad.  

**Criterios de aceptación:**  
- ETA monitoreado en sistema.  
- Si se supera por +30min → notificación push/email.  

**Prioridad:** Media  
**Estimación:** 5 SP  

---

## 🟠 Sprint 3 (Could Have – Procesos secundarios)

### US-07 – Flujo de devoluciones/extraviados
**Historia:**  
Como *Analista de devoluciones*, quiero un flujo claro para clasificar, reprogramar o cerrar paquetes, para reducir pérdidas y tiempos.  

**Criterios de aceptación:**  
- Clasificar en reprogramado, perdido o cancelado.  
- Notificar cliente y actualizar sistema.  
- Generar reporte mensual de casos.  

**Prioridad:** Media-Baja  
**Estimación:** 8 SP  

---

## 🔵 Sprint 4 (Could Have – Reporting y analítica)

### US-08 – Reportes y dashboards de desempeño
**Historia:**  
Como *Gerente de operaciones*, quiero reportes de desempeño en entregas, para tomar decisiones de mejora.  

**Criterios de aceptación:**  
- Dashboard con entregas a tiempo, retrasos, devoluciones.  
- Reportes exportables en Excel/PDF.  

**Prioridad:** Baja  
**Estimación:** 5 SP  

---

# ✅ Resumen por Sprint
- **Sprint 1:** US-01, US-02, US-03 → 26 SP  
- **Sprint 2:** US-04, US-05, US-06 → 26 SP  
- **Sprint 3:** US-07 → 8 SP  
- **Sprint 4:** US-08 → 5 SP  

---
