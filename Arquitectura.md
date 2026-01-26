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

## Diagrama de Flujo

El diagrama de flujo describe el comportamiento del sistema desde el inicio de sesión hasta la ejecución de las principales funcionalidades, teniendo en cuenta los diferentes roles de usuario.

El flujo general incluye:
- Autenticación y validación de credenciales.
- Asignación de permisos según el rol.
- Acceso a menús específicos.
- Ejecución de acciones como solicitudes, movimientos, evidencias y reportes.
- Registro y auditoría de acciones del sistema.

<img width="639" height="696" alt="Diagrama de Flujo" src="https://github.com/user-attachments/assets/31d834d2-8656-4853-884c-390f809f87bd" />

---

## Consideraciones técnicas

- El sistema está preparado para manejar múltiples roles con permisos diferenciados.
- Todas las acciones relevantes quedan registradas para garantizar trazabilidad.
- La arquitectura facilita la incorporación de nuevos módulos o funcionalidades.
- El uso de un entorno local permite un control completo del sistema en fase académica.

---

La arquitectura definida garantiza que el **Sistema de Gestión de Inventario SIGA** sea robusto, organizado y alineado con los requerimientos funcionales y técnicos establecidos para el proyecto.

---