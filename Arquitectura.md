# 🏗️ Arquitectura

## Arquitectura del Sistema SIGA

El **Sistema de Gestión de Inventario SIGA** está diseñado bajo una **arquitectura MVC (Modelo – Vista – Controlador)**, lo que permite una separación clara de responsabilidades, facilita el mantenimiento del sistema y favorece la escalabilidad del proyecto.

El sistema se ejecuta en **entorno local**, utilizando un servidor web con PHP y una base de datos relacional MySQL/MariaDB.

---

## Enfoque arquitectónico

La arquitectura del sistema se compone de las siguientes capas:

### Modelo
- Representa la lógica de datos del sistema.
- Gestiona el acceso a la base de datos.
- Define las entidades principales como usuarios, bodegas, materiales, movimientos y solicitudes.
- Garantiza la integridad y consistencia de la información.

### Vista
- Interfaz gráfica del sistema.
- Permite la interacción de los usuarios según su rol.
- Muestra información del inventario, reportes y formularios.
- Desarrollada con HTML, CSS, JavaScript y Tailwind CSS.

### Controlador
- Intermedia entre la vista y el modelo.
- Procesa las solicitudes del usuario.
- Aplica las reglas del negocio.
- Coordina la ejecución de las operaciones del sistema.

---

## Estructura de carpetas del proyecto

La organización del proyecto SIGA está estructurada para separar configuración, recursos estáticos, lógica de negocio y vistas por módulo, facilitando el mantenimiento y la escalabilidad.

```text
Gestion-inventario/
├─ Config/
├─ public/
├─ src/
│  ├─ assets/
│  │  ├─ css/
│  │  ├─ img/
│  │  └─ js/
│  ├─ controllers/
│  ├─ includes/
│  ├─ models/
│  └─ view/
│     ├─ bodegas/
│     ├─ evidencias/
│     ├─ fichas/
│     ├─ materiales/
│     ├─ movimientos/
│     ├─ programas/
│     ├─ raes/
│     ├─ reportes/
│     ├─ solicitudes/
│     ├─ usuarios/
│     └─ landing.php
├─ README.md
├─ index.php
└─ input.css
```

---

## Diagrama de Casos de Uso

El diagrama de casos de uso describe las funcionalidades del sistema desde la perspectiva de los actores involucrados, como coordinador, instructor, encargado de inventario y pasante.

Entre las principales acciones se encuentran:
- Gestión de bodegas y materiales.
- Registro de entradas, salidas y devoluciones.
- Gestión de solicitudes.
- Generación de reportes.
- Control de usuarios, fichas y resultados de aprendizaje (RAE).

<img width="603" height="806" alt="Casos de uso" src="https://github.com/user-attachments/assets/91456aeb-ca3d-41be-b780-1bdf52d5c07c" />

---

## Diagrama de Clases

El diagrama de clases representa la estructura lógica del sistema y las relaciones entre las entidades principales.

Algunas de las entidades más relevantes son:
- Usuarios
- Roles
- Bodegas y sub-bodegas
- Materiales de formación
- Movimientos de inventario
- Solicitudes y evidencias
- Fichas, programas de formación y RAE

Este diagrama permite comprender cómo se organiza la información y cómo interactúan los distintos componentes del sistema.

<img width="624" height="373" alt="Diagrama de clases" src="https://github.com/user-attachments/assets/e2b0a489-cc24-43aa-9c41-85d17de9a47f" />

---

## Flujos de Trabajo del Sistema

El Sistema de Gestión de Inventario SIGA presenta distintos comportamientos de acuerdo con el rol del usuario que accede a la plataforma.
Debido a esta diferenciación de permisos y funcionalidades, el flujo de operación del sistema no se representa mediante un único diagrama de flujo general.

En su lugar, el funcionamiento completo del sistema se documenta a través de cinco diagramas de flujo, cada uno correspondiente a un rol específico.
De manera conjunta, estos diagramas describen el flujo integral del sistema SIGA.

Flujos de Trabajo por Rol

- Coordinador

   Este diagrama representa el flujo de acciones del rol Coordinador, quien cuenta con permisos administrativos completos dentro del sistema.
   Incluye la gestión de usuarios, bodegas, subbodegas, materiales, fichas, programas de formación, actividades, RAE, solicitudes, movimientos y reportes.

   Historias de usuario asociadas: HU001 – HU048

<img width="2344" height="924" alt="Diagrama Coordinador" src="https://github.com/user-attachments/assets/d35cdd27-1240-4b47-97cc-ad551271cc92" />

- Subcoordinador

   El flujo del Subcoordinador describe las acciones de apoyo y gestión administrativa del inventario.
   Este rol comparte varias funcionalidades con el Coordinador, manteniendo control y trazabilidad sobre las operaciones realizadas en el sistema.

   Historias de usuario asociadas: HU049 – HU096

<img width="2140" height="987" alt="Diagrama Subcoordinador" src="https://github.com/user-attachments/assets/9f70a620-d3eb-4f6f-9aa7-3bc691012bcb" />

- Pasante

   Este diagrama corresponde al rol Pasante, el cual tiene un acceso controlado al sistema.
   Sus acciones principales se enfocan en la consulta de información, creación y seguimiento de solicitudes, visualización de alertas y carga de evidencias.

   Historias de usuario asociadas: HU097 – HU106

<img width="678" height="1671" alt="Diagrama Pasante" src="https://github.com/user-attachments/assets/254f286d-6da4-49fc-bcff-6be8f2e3c985" />

- Instructor

   El flujo del Instructor describe las acciones relacionadas con la gestión de solicitudes de material, consulta de notificaciones del sistema y manejo de evidencias asociadas a las actividades de formación.

   Historias de usuario asociadas: HU107 – HU112

<img width="627" height="1778" alt="Diagrama Instructor" src="https://github.com/user-attachments/assets/608f8d14-4197-4915-b9e1-161f8371b825" />

- Aprendiz

   Este diagrama representa el flujo del rol Aprendiz, el cual cuenta con los permisos más restringidos dentro del sistema.
   Permite la consulta de notificaciones, evidencias y obras, así como la carga de evidencias cuando corresponde.

   Historias de usuario asociadas: HU113 – HU116

<img width="1184" height="910" alt="Diagrama Aprendiz" src="https://github.com/user-attachments/assets/d9ac4b75-c9bc-48e6-934b-05ac39fbd76b" />

- Diagrama Sistema

   Este diagrama representa el flujo del sistema, el cual muestra todas las acciones que este realiza.

<img width="1505" height="1827" alt="Diagrama-12-diagramaGeneralProyectoInventario" src="https://github.com/user-attachments/assets/b71e6caf-3c9b-43d9-9488-745082a32758" />


Consideración Final

Los diagramas de flujo presentados representan, en conjunto, el flujo completo del Sistema de Gestión de Inventario SIGA, garantizando una comprensión clara del comportamiento del sistema según cada rol, del propio sistema y asegurando la correcta aplicación de los permisos y responsabilidades definidos.

---

## Consideraciones técnicas

- El sistema está preparado para manejar múltiples roles con permisos diferenciados.
- Todas las acciones relevantes quedan registradas para garantizar trazabilidad.
- La arquitectura facilita la incorporación de nuevos módulos o funcionalidades.
- El uso de un entorno local permite un control completo del sistema en fase académica.

---

La arquitectura definida garantiza que el **Sistema de Gestión de Inventario SIGA** sea robusto, organizado y alineado con los requerimientos funcionales y técnicos establecidos para el proyecto.

---