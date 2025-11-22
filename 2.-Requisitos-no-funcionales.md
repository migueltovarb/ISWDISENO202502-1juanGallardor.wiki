# Requisitos No Funcionales

**Sistema de Gestión de Estudiantes y Notas**  
**Total: 6 Requisitos No Funcionales**

---

## Seguridad (2 RNF)

### RNF01 - Control de Acceso por Roles

**Descripción:**  
El sistema debe implementar autorización basada en roles (RBAC). Solo los profesores pueden registrar notas de sus cursos asignados. Los estudiantes únicamente pueden consultar su propia información académica. Los administradores tienen acceso completo al sistema.

**Medida:**  
- 100% de intentos de acceso no autorizados deben ser bloqueados retornando HTTP 403 Forbidden
- Pruebas de penetración exitosas validando que cada rol solo acceda a recursos permitidos
- Tiempo de validación de permisos: menor a 100ms

---

### RNF02 - Validación de Datos

**Descripción:**  
Todas las entradas de datos deben ser validadas antes de persistirse en MongoDB. Las notas deben estar en el rango 0.0-5.0. Los porcentajes de evaluaciones deben sumar exactamente 100%. Email debe tener formato válido. Las contraseñas deben cumplir política de seguridad.

**Medida:**  
- 100% de datos inválidos rechazados con mensajes de error específicos
- Validación en capa de presentación (frontend) Y capa de lógica de negocio (backend)
- Retornar HTTP 400 Bad Request con JSON explicativo del error

---

## Rendimiento (1 RNF)

### RNF03 - Tiempo de Respuesta

**Descripción:**  
Las operaciones de consulta simples como visualización de notas, listado de usuarios y cursos deben completarse en menos de 2 segundos bajo condiciones normales de operación. Los reportes administrativos deben generarse en menos de 3 segundos.

**Medida:**  
- 95% de las consultas simples responden en menos de 2 segundos
- 90% de los reportes administrativos cargan en menos de 3 segundos
- Medición con herramientas: Postman, JMeter o Apache Benchmark
- Pruebas con base de datos poblada con al menos 100 usuarios y 500 notas

---

## Disponibilidad (1 RNF)

### RNF04 - Disponibilidad del Sistema

**Descripción:**  
El sistema debe mantener una disponibilidad del 99% del tiempo, operando de manera continua las 24 horas del día, los 7 días de la semana. Esto permite que estudiantes y profesores accedan al sistema en cualquier momento.

**Medida:**  
- Uptime mínimo del 99% mensual (máximo 7.2 horas de downtime por mes)
- Monitoreo continuo con herramientas de observabilidad
- Registro de incidentes y tiempos de recuperación
- Plan de contingencia documentado para caídas del sistema

---

## Integridad de Datos (1 RNF)

### RNF05 - Auditoría de Modificaciones

**Descripción:**  
El sistema debe mantener un registro de auditoría para cada modificación de notas. Este registro debe incluir el usuario que realizó la modificación, la fecha y hora exacta (timestamp ISO 8601), el valor anterior de la nota y el nuevo valor asignado. Los registros de auditoría deben ser inmutables.

**Medida:**  
- 100% de las modificaciones de notas registradas en colección AuditoriaLog de MongoDB
- Cada documento de auditoría contiene: userId, timestamp, accion, entidad, valorAnterior, valorNuevo
- Los registros de auditoría NO pueden ser editados ni eliminados
- Capacidad de rastrear el historial completo de cambios de cualquier nota

---

## Arquitectura (1 RNF)

### RNF06 - Diseño en Capas

**Descripción:**  
El código debe organizarse siguiendo una arquitectura en capas claramente definida: Capa de Presentación (Controllers REST), Capa de Lógica de Negocio (Services), Capa de Acceso a Datos (Repositories) y Capa de Modelo (Documents/Entities). Esta separación facilita el mantenimiento y la extensibilidad futura del sistema.

**Medida:**  
- Estructura de proyecto con paquetes claramente separados: controller, service, repository, model
- Ninguna clase debe tener responsabilidades de múltiples capas
- Services NO deben contener anotaciones de Spring Web (@RestController, @RequestMapping)
- Controllers NO deben contener lógica de negocio compleja
- Repositories deben usar solo interfaces de Spring Data MongoDB
- Code review verificando la correcta separación de responsabilidades

---

## Resumen de RNF por Atributo de Calidad

| Atributo de Calidad | Cantidad | RNF |
|---------------------|----------|-----|
| Seguridad | 2 | RNF01-RNF02 |
| Rendimiento | 1 | RNF03 |
| Disponibilidad | 1 | RNF04 |
| Integridad de Datos | 1 | RNF05 |
| Arquitectura | 1 | RNF06 |
| **TOTAL** | **6** | |

---

**Fecha:** Noviembre 2025  
**Autor:** Juan Pablo Gallardo Rojas  
**Universidad:** Universidad Cooperativa de Colombia