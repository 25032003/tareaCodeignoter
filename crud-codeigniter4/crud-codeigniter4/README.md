# 📚 Proyecto CRUD con CodeIgniter 4 + Materialize + MariaDB

Este proyecto es un **sistema CRUD** desarrollado en **CodeIgniter 4** con integración de **MaterializeCSS** y conexión a **MariaDB**.  
Permite gestionar **Alumnos**, **Cursos** y la relación **muchos a muchos** entre ellos mediante la tabla `detalle_alumno_curso`.

---

## 🚀 Características principales

- CRUD completo de **Alumnos**.
- CRUD completo de **Cursos** (crear, editar, eliminar, listar).
- Relación **muchos a muchos** entre alumnos y cursos mediante `detalle_alumno_curso`.
- Asignación de cursos a un alumno desde la tabla de alumnos (modal con checkboxes).
- Consulta de cursos asignados a un alumno (modal de solo lectura).
- Indicador visual en el listado de alumnos:
    - Ícono **verde** si el alumno tiene cursos asignados.
    - Ícono **gris** si no tiene cursos asignados.
    - Switch para ocultar/mostrar íconos de alumnos sin asignaciones.
- Navegación entre módulos mediante **navbar**.

---

## 🗄️ Base de Datos

Tablas implementadas:

- **alumnos**
- **cursos**
- **detalle_alumno_curso** (relación muchos a muchos)

Diagrama de la BD:  
📌 (Agregar aquí el diagrama en `public/docs/db_diagrama.png`)

---

## ⚙️ Requisitos

- PHP >= 8.0
- Composer
- MariaDB / MySQL
- Navegador moderno  
