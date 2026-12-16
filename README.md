<p align="center">
  <img src="assets/rrhh-header.svg" width="100%" alt="Sistema de gestión de contratos: dos proyectos independientes conectados a PostgreSQL." />
</p>

<p align="center">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-233a36?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-25436a?style=flat-square&amp;logo=postgresql&amp;logoColor=white" />
  <img alt="n8n" src="https://img.shields.io/badge/n8n-cc6d60?style=flat-square&amp;logo=n8n&amp;logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-3c3b32?style=flat-square&amp;logo=javascript&amp;logoColor=white" />
</p>

Un sistema para revisar los vencimientos de contratos laborales y dar seguimiento a las renovaciones.

El desarrollo está dividido en **dos proyectos que se ejecutan por separado**: un portal web para Recursos Humanos y un flujo en n8n que consulta los contratos y genera notificaciones por correo.

> **Funcionamiento independiente:** el portal web no ejecuta n8n y n8n no depende de que el portal esté abierto. Son dos procesos distintos que trabajan sobre la misma base de datos PostgreSQL.

---

## 01. Aplicación web de Recursos Humanos

**Node.js + Express | localhost:3000**

Interfaz para revisar contratos, identificar vencimientos y gestionar solicitudes de renovación.

El panel permite distinguir los contratos que vencen en los próximos 30 días de aquellos previstos para los siguientes meses.

<p align="center">
  <img src="FOTOS/01-panel-rrhh.jpeg" width="880" alt="Panel de Recursos Humanos" />
</p>

<sub>Panel de seguimiento: contratos, fechas de vencimiento y opciones de renovación.</sub>

### Funcionalidades

- Consulta de contratos laborales.
- Identificación de fechas próximas de vencimiento.
- Clasificación por periodos.
- Solicitudes de renovación.
- Historial de renovaciones.

---

## 02. Automatización de alertas con n8n

**n8n + PostgreSQL + Gmail | localhost:5678**

Este es un segundo proyecto que funciona independientemente de la aplicación web.

El flujo realiza consultas a PostgreSQL, identifica contratos próximos a vencer y gestiona el envío de alertas por Gmail.

<p align="center">
  <img src="FOTOS/02-automatizacion-n8n.jpeg" width="880" alt="Flujo de automatización de n8n" />
</p>

<sub>Workflow con consultas SQL, envío de correos y actualización del estado de las notificaciones.</sub>

### Proceso

1. Inicio manual o programado del workflow.
2. Consulta de contratos en PostgreSQL.
3. Identificación de vencimientos próximos.
4. Envío de alertas mediante Gmail.
5. Registro y actualización de notificaciones.

La automatización requiere que n8n y PostgreSQL estén activos, pero no necesita que el portal web permanezca abierto.

---

## 03. Evidencia del envío de correos

Durante las pruebas se verificó la recepción de correos electrónicos con la información del contrato.

Los mensajes incluyen el nombre del trabajador, código del contrato, fecha de vencimiento, días restantes, cargo y departamento.

<p align="center">
  <img src="FOTOS/03-notificacion-gmail.jpeg" width="880" alt="Notificación automática recibida en Gmail" />
</p>

<sub>Correo de prueba generado mediante la automatización de n8n.</sub>

---

## Arquitectura del sistema

```mermaid
flowchart LR
    WEB["Portal RR. HH.<br/>Node.js · :3000"] <--> DB[("PostgreSQL<br/>:5433")]
    N8N["Automatización<br/>n8n · :5678"] <--> DB
    N8N --> MAIL["Gmail<br/>Alertas"]
    style WEB fill:#17365d,color:#fff,stroke:#7794b6
    style DB fill:#244b5d,color:#fff,stroke:#72b9aa
    style N8N fill:#17365d,color:#fff,stroke:#7794b6
    style MAIL fill:#364b68,color:#fff,stroke:#7794b6
```

### Componentes

| Componente | Función | Puerto |
|:--|:--|:--|
| Aplicación RR. HH. | Gestión y renovación de contratos | 3000 |
| PostgreSQL | Almacenamiento de información compartida | 5433 |
| n8n | Automatización de notificaciones | 5678 |
| Gmail | Envío de correos | Servicio externo |

---

## Ejecución local

Los dos proyectos se inician de forma independiente.

**Aplicación web**

Se requiere PostgreSQL y el servidor Node.js.

Acceso local: `http://localhost:3000`

**Automatización**

Se requiere PostgreSQL, n8n y las credenciales de Gmail configuradas.

Acceso local: `http://localhost:5678`

Las direcciones localhost corresponden al entorno de desarrollo y no representan una aplicación publicada en internet.

---

## Estado del proyecto

Se han desarrollado y probado el panel web de gestión y el flujo de envío de alertas.

Este repositorio presenta las evidencias visuales de ambos componentes.

El código fuente y el workflow exportado se incorporarán por separado, después de revisar que no contengan credenciales ni información privada.

---

<sub>Desarrollo web y automatización de procesos · 2026</sub>
