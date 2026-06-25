# 🎭 Proyecto CultuVivo — Sistema de Gestión de Eventos Culturales

¡Bienvenido al repositorio oficial del **MVP (Mínimo Producto Viable)** para la **Fundación CultuVivo**! Este sistema fue desarrollado bajo el marco de trabajo ágil **Scrum** y tiene como objetivo optimizar la planificación, el control de aforo y el registro de asistentes y artistas para los eventos de la fundación.

---

## 👥 Integrantes y Roles Scrum

| Nombre Completo | Rol Scrum | Responsabilidad Principal |
| :--- | :--- | :--- |
| *[Nombre Integrante 1]* | **Product Owner** | Gestión del Product Backlog, priorización de historias de usuario y validación del MVP. |
| *[Nombre Integrante 2]* | **Scrum Master** | Facilitador de ceremonias, eliminación de impedimentos y cumplimiento del marco ágil. |
| *[Nombre Integrante 3]* | **Development Team** | Diseño de base de datos, arquitectura de software y desarrollo de lógica de negocio. |
| *[Nombre Integrante 4]* | **Development Team** | Desarrollo de interfaces de usuario, validaciones y generación de reportes. |

---

## 🚀 Planificación del Proyecto (Scrum Artifacts)

### 📋 1. Product Backlog (PBL)
A continuación se detallan las Épicas e Historias de Usuario (HU) priorizadas para el sistema:

* **Épica 1: Gestión de Usuarios y Roles**
    * `HU01`: Registro y consulta de Asistentes (Identificación, nombre, correo, tipo de boleto y estado: en espera, confirmado, cancelado).
    * `HU02`: Registro y gestión de Artistas (Nombre, tipo de presentación, duración de la actuación).
* **Épica 2: Control de Eventos y Capacidad**
    * `HU03`: Creación y modificación de Eventos por el Administrador (Nombre, fecha/hora, lugar, capacidad máxima y asignación de artistas).
    * `HU04`: Control automático de Aforo (Bloqueo de inscripciones al alcanzar la capacidad máxima).
* **Épica 3: Reportes y Métricas**
    * `HU05`: Módulo de reportes para el Administrador (Listado de eventos próximos, asistentes registrados, artistas por evento y reporte de baja asistencia).

---

### ⏱️ 2. Sprint Backlog (Sprint 1 — Duración: 5 Días)
**Objetivo del Sprint:** Desarrollar el núcleo del MVP que permita crear un evento, registrar asistentes, controlar el aforo límite y listar los eventos próximos.

| ID | Historia de Usuario / Tarea | Esfuerzo (Puntos) | Estado | Responsable |
| :--- | :--- | :---: | :--- | :--- |
| `HU01` | Módulo de registro de asistentes con estados. | 5 | Done | Dev Team A |
| `HU03` | Panel de creación de eventos para el Admin. | 8 | Done | Dev Team B |
| `HU04` | Lógica de validación y bloqueo de aforo máximo.| 5 | Done | Dev Team A |
| `HU05` | Reporte básico de eventos próximos y baja asistencia.| 3 | Done | Dev Team B |

---

## 🗓️ Resumen de Ceremonias Scrum

### 📂 Sprint Planning (Día 1)
* **Notas:** Definición del *Sprint Goal*. Se seleccionaron las historias críticas para cumplir con el primer MVP solicitado por la Fundación. Se estimó el esfuerzo usando Planning Poker.

### ☕ Daily Stand-Ups (Días 1 a 5)
* **Día 1:** Configuración del entorno base y diseño del esquema de datos. Sin impedimentos.
* **Día 2:** Avance en el formulario de registro de asistentes. Se inicia la lógica de eventos.
* **Día 3:** Integración del control de aforo. Corrección de bugs en el cambio de estados del boleto.
* **Día 4:** Desarrollo de las consultas para el módulo de reportes del Administrador.
* **Día 5:** Pruebas de integración del flujo completo y preparación del entorno para la Review.

### 🔍 Sprint Review (Día 5)
* **Notas:** Demostración del incremento al Product Owner. Se simuló el registro completo de un asistente en un evento musical, validando exitosamente el bloqueo del sistema cuando el aforo llegó a su límite. El PO aprueba el incremento.

### 🧠 Sprint Retrospective (Día 5)
* **¿Qué salió bien?:** Excelente comunicación interna y entrega del MVP a tiempo.
* **¿Qué mejorar?:** Afinar las estimaciones iniciales de las tareas de la base de datos.
* **Acción de mejora:** Dedicar los primeros 30 minutos del próximo ciclo a definir mejor los diagramas técnicos.

---

## ✅ Criterios de "Hecho" (Definition of Done - DoD)

Para garantizar la calidad de este MVP, cada incremento cumplió estrictamente con:
1.  **Validación de Código:** El código compila/ejecuta sin errores sintácticos ni advertencias críticas.
2.  **Lógica de Negocio:** El sistema bloquea de manera efectiva las inscripciones cuando se excede la capacidad permitida.
3.  **Revisión por Pares (Peer Review):** Todo el código fue revisado y aprobado por otro miembro del equipo de desarrollo.
4.  **Aceptación del PO:** Las historias de usuario cumplen al 100% con las especificaciones del cliente de CultuVivo.

---
🛠️ *Desarrollado como entrega final de Scrum para la Fundación CultuVivo - 2026.*
