# 🔄 Flujo de trabajo

## Flujo de trabajo – Proyecto SIGA

El desarrollo del **Sistema de Gestión de Inventario SIGA** se organiza mediante un flujo de trabajo basado en ramas funcionales y principales, permitiendo el desarrollo modular del sistema, el control de versiones y la estabilidad del proyecto en cada fase.

---

## Repositorio

| Tipo | Ubicación | Propósito |
|----|----------|-----------|
| Repositorio remoto | https://github.com/Jhonatan1217/Gestion-inventario | Almacenar el código fuente, documentación y control de versiones del proyecto SIGA. |
| Repositorio local | Entorno local de cada integrante | Desarrollo, pruebas y validación de funcionalidades. |

---

## Estructura de ramas

El repositorio utiliza una estructura de ramas que separa claramente las **versiones estables**, el **backend** y los **módulos funcionales** del sistema.

---

## Ramas principales

| Rama | Descripción |
|----|------------|
| `main` | Rama principal y por defecto del repositorio. Contiene la versión oficial y funcional del sistema SIGA. |
| `sidebar` | Rama que almacena la versión más estable del sistema después de `main`. Se utiliza como etapa previa de validación antes de integraciones finales. |
| `backend` | Rama principal destinada al desarrollo y mantenimiento del backend del sistema, incluyendo lógica de negocio, controladores y acceso a datos. |

---

## Ramas de módulos y funcionalidades

Estas ramas permiten el desarrollo independiente de los diferentes módulos del sistema:

| Rama | Funcionalidad |
|----|---------------|
| `dashboard` | Vista principal del sistema y panel de control. |
| `landing` | Página inicial del sistema. |
| `login` | Autenticación y control de acceso. |
| `solicitudes` | Gestión de solicitudes de materiales. |
| `reporte` | Generación y visualización de reportes. |
| `notificaciones` | Sistema de alertas y notificaciones. |
| `enviarCorreo` | Envío de correos electrónicos desde el sistema. |
| `modulo-usuario` | Gestión de usuarios y roles. |
| `modulo-bodegas` | Gestión de bodegas y sub-bodegas. |
| `modulo-materialformacion` | Gestión de materiales de formación. |
| `modulo-movimiento` | Control de entradas, salidas y devoluciones de inventario. |
| `modulo-ficha` | Gestión de fichas de formación. |
| `modulo-rae` | Gestión de resultados de aprendizaje. |
| `modulo-evidencia` | Registro y gestión de evidencias de consumo. |
| `obras` | Gestión de obras o proyectos asociados al consumo de material. |

---