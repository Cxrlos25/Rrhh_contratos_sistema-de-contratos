# Sistema de Gestión y Renovación de Contratos Laborales

### Plataforma de Recursos Humanos | Automatización de alertas

Sistema web desarrollado para facilitar el seguimiento de contratos laborales, identificar vencimientos próximos y automatizar las notificaciones mediante correo electrónico.

---

## 1. Descripción del proyecto

El sistema permite al área de Recursos Humanos administrar información contractual, consultar fechas de vencimiento y gestionar solicitudes de renovación.

Mediante la integración de PostgreSQL, n8n y Gmail, se automatiza la detección de contratos próximos a vencer y el envío de alertas.

## 2. Tecnologías utilizadas

| Tecnología | Función |
|------------|---------|
| Node.js | Lógica del servidor |
| Express.js | API y servicios web |
| PostgreSQL | Base de datos |
| HTML, CSS y JavaScript | Interfaz de usuario |
| n8n | Automatización de procesos |
| Gmail | Envío de notificaciones |
| GitHub | Documentación y control de versiones |

## 3. Funcionalidades principales

- Gestión de empleados y contratos laborales.
- Panel de seguimiento de contratos.
- Identificación de contratos próximos a vencer.
- Solicitudes de renovación.
- Historial de renovaciones.
- Automatización de alertas mediante n8n.
- Envío de notificaciones por correo electrónico.
- Registro del estado de las notificaciones.

---

## 4. Evidencias del funcionamiento

### 4.1. Panel de Recursos Humanos

La aplicación presenta un panel de administración que permite visualizar contratos, consultar sus fechas de vencimiento y acceder a las opciones de renovación.

<img src="FOTOS/01-panel-rrhh.jpeg" alt="Panel de Recursos Humanos" width="850">

**Funciones demostradas:**
- Visualización de contratos.
- Identificación de días restantes.
- Clasificación por periodos de vencimiento.
- Acceso al proceso de renovación.

### 4.2. Automatización de procesos con n8n

Se implementó un flujo de trabajo que conecta PostgreSQL con Gmail para automatizar las alertas de vencimiento.

<img src="FOTOS/02-automatizacion-n8n.jpeg" alt="Flujo de automatización n8n" width="850">

**Proceso de automatización:**

1. Inicio manual o programado del flujo.
2. Consulta de contratos en PostgreSQL.
3. Identificación de contratos próximos a vencer.
4. Envío de notificaciones mediante Gmail.
5. Actualización del estado de las notificaciones.

### 4.3. Envío automático de notificaciones

El sistema genera correos electrónicos que informan sobre los contratos próximos a vencer.

<img src="FOTOS/03-notificacion-gmail.jpeg" alt="Correo de alerta de vencimiento" width="850">

**Información incluida en las alertas:**
- Nombre del empleado.
- Código del contrato.
- Fecha de vencimiento.
- Días restantes.
- Cargo y departamento.

---

## 5. Arquitectura del sistema

```text
          USUARIO RR. HH.
                 |
                 v
          APLICACIÓN WEB
                 |
                 v
           NODE.JS / API
                 |
                 v
             POSTGRESQL
                 |
                 v
                n8n
                 |
                 v
               GMAIL
                 |
                 v
       NOTIFICACIÓN AUTOMÁTICA
```

## 6. Beneficios del sistema

- Facilita el control de los vencimientos.
- Reduce las revisiones manuales.
- Centraliza la información contractual.
- Mejora el seguimiento de renovaciones.
- Automatiza los avisos al área de RR. HH.

---

## 7. Estado del repositorio

La documentación y las evidencias visuales del funcionamiento están publicadas.

La incorporación del código fuente se realizará por separado, previa revisión de los archivos de configuración y credenciales.

---

## 8. Consideraciones de seguridad

Las contraseñas, variables de entorno, credenciales de acceso y datos sensibles no deben publicarse en el repositorio.

---

**Proyecto:** Sistema de Gestión y Renovación de Contratos Laborales.

**Tecnologías:** Node.js, PostgreSQL, n8n y Gmail.
