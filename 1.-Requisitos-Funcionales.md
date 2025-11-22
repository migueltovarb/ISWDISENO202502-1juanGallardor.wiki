# Requisitos Funcionales

**Sistema de Gestión de Estudiantes y Notas**  
**Total: 15 Requisitos Funcionales**

---

## Administrador (7 RF)

**RF01 - Crear Usuarios**  
El sistema debe permitir al administrador crear usuarios (Admin, Profesor, Estudiante) asignando nombre, apellido, email, username, contraseña y rol.

**RF02 - Listar Usuarios**  
El sistema debe permitir al administrador listar todos los usuarios del sistema con capacidad de filtrar por rol y buscar por nombre, email o username.

**RF03 - Crear Cursos**  
El sistema debe permitir al administrador crear cursos especificando nombre y descripción, generando automáticamente un código único.

**RF04 - Asignar Profesor a Curso**  
El sistema debe permitir al administrador asignar un profesor a cada curso, validando que el usuario tenga rol PROFESOR.

**RF05 - Asignar Estudiantes a Curso**  
El sistema debe permitir al administrador asignar uno o múltiples estudiantes a los cursos disponibles.

**RF06 - Listar Cursos**  
El sistema debe permitir al administrador listar todos los cursos con información de profesor asignado, cantidad de estudiantes y estado.

**RF07 - Ver Reportes Académicos**  
El sistema debe permitir al administrador visualizar reportes estadísticos que incluyan: total de estudiantes, profesores, cursos activos, promedio general institucional y cursos con mejor/peor rendimiento.

---

## Profesor (5 RF)

**RF08 - Ver Estudiantes del Curso**  
El sistema debe permitir al profesor ver la lista de estudiantes asignados únicamente a sus cursos, mostrando nombre, código, email y promedio actual.

**RF09 - Crear Evaluaciones con Porcentaje**  
El sistema debe permitir al profesor crear evaluaciones asignando un nombre, porcentaje de valor (1-100%) y validando que la suma de porcentajes no exceda el 100%.

**RF10 - Registrar Notas en Evaluaciones**  
El sistema debe permitir al profesor registrar calificaciones de estudiantes en evaluaciones específicas, validando que la nota esté entre 0.0 y 5.0, y calculando automáticamente el aporte al promedio.

**RF11 - Editar Notas Registradas**  
El sistema debe permitir al profesor editar notas previamente registradas, guardando en auditoría el valor anterior, nuevo valor, fecha y usuario que realizó el cambio.

**RF12 - Ver Reporte de Notas del Curso**  
El sistema debe permitir al profesor visualizar el reporte completo de notas de su curso en formato matricial, mostrando estudiantes, evaluaciones, notas individuales, promedios y estadísticas generales.

---

## Estudiante (2 RF)

**RF13 - Consultar Notas por Curso**  
El sistema debe permitir al estudiante consultar únicamente sus propias notas organizadas por curso, mostrando evaluación, nota, porcentaje, aporte al promedio, fecha de registro y observaciones del profesor.

**RF14 - Ver Promedios Ponderados**  
El sistema debe calcular y mostrar al estudiante su promedio ponderado por cada curso (usando fórmula: Σ(nota × porcentaje/100)) y su promedio general (promedio aritmético de todos los cursos).

---

## General (1 RF)

**RF15 - Iniciar Sesión**  
El sistema debe permitir a cualquier usuario registrado iniciar sesión con username/email y contraseña, validando credenciales y redirigiendo según su rol.

---

**Fecha:** Noviembre 2025  
**Autor:** Juan Pablo Gallardo Rojas  
**Universidad:** Universidad Cooperativa de Colombia