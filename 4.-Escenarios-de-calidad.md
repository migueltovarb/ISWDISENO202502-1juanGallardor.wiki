
## Escenarios de Calidad

### Total: 12 Escenarios de Calidad

---

### Seguridad

| Escenario de Calidad | EC-001 |
|----------------------|--------|
| **Atributo de Calidad** | Seguridad |
| **Fuente del Estímulo** | Usuario no autorizado (estudiante) |
| **Estímulo** | Intento de acceso a endpoint de registro de notas que solo permite rol PROFESOR |
| **Ambiente** | Sistema en operación normal |
| **Respuesta** | El sistema valida el rol y rechaza la petición retornando código HTTP 403 Forbidden con mensaje de error |
| **Medida de la Respuesta** | 100% de intentos de acceso no autorizados son bloqueados en menos de 1 segundo |

---

| Escenario de Calidad | EC-002 |
|----------------------|--------|
| **Atributo de Calidad** | Seguridad |
| **Fuente del Estímulo** | Usuario en proceso de registro |
| **Estímulo** | Intento de crear contraseña débil: solo 6 caracteres sin números ni mayúsculas |
| **Ambiente** | Administrador creando nuevo usuario en el sistema |
| **Respuesta** | El sistema valida la contraseña contra la política de seguridad y rechaza el registro mostrando mensaje específico sobre requisitos faltantes |
| **Medida de la Respuesta** | 100% de contraseñas que no cumplen política (mínimo 8 caracteres, 1 mayúscula, 1 minúscula, 1 número) son rechazadas |

---

| Escenario de Calidad | EC-003 |
|----------------------|--------|
| **Atributo de Calidad** | Seguridad |
| **Fuente del Estímulo** | Estudiante A autenticado |
| **Estímulo** | Intento de consultar endpoint /api/notas/estudiante/B donde B es otro estudiante |
| **Ambiente** | Sistema con base de datos MongoDB conteniendo notas de múltiples estudiantes |
| **Respuesta** | El sistema valida que el estudianteId coincida con el parámetro de la URL y retorna 403 si no coincide |
| **Medida de la Respuesta** | 100% de intentos de acceso a datos privados de otros usuarios son bloqueados |

---

| Escenario de Calidad | EC-004 |
|----------------------|--------|
| **Atributo de Calidad** | Seguridad |
| **Fuente del Estímulo** | Profesor asignado al curso |
| **Estímulo** | Modificación de nota de estudiante pasando de 3.5 a 4.2 |
| **Ambiente** | Sistema con período académico activo y notas previamente registradas |
| **Respuesta** | El sistema registra en colección AuditoriaLog: usuario que modificó, timestamp ISO 8601, nota anterior 3.5, nota nueva 4.2, curso, estudiante |
| **Medida de la Respuesta** | 100% de modificaciones de notas quedan registradas en log inmutable con todos los metadatos completos |

---

### Desempeño

| Escenario de Calidad | EC-005 |
|----------------------|--------|
| **Atributo de Calidad** | Desempeño |
| **Fuente del Estímulo** | Estudiante autenticado |
| **Estímulo** | Consulta GET a /api/estudiante/notas/materia/12345 para ver sus calificaciones |
| **Ambiente** | Sistema con 200 usuarios registrados y base de datos MongoDB con 500 notas almacenadas |
| **Respuesta** | El sistema ejecuta query con filtro por estudianteId y materiaId, retorna JSON con todas las notas del estudiante en esa materia |
| **Medida de la Respuesta** | Tiempo de respuesta menor a 2 segundos en el 95% de las consultas medido con JMeter o Postman |

---

| Escenario de Calidad | EC-006 |
|----------------------|--------|
| **Atributo de Calidad** | Desempeño |
| **Fuente del Estímulo** | Profesor autenticado |
| **Estímulo** | Consulta GET a /api/cursos/12345/estudiantes para ver lista de 100 estudiantes inscritos |
| **Ambiente** | Sistema con curso que tiene 100 estudiantes inscritos en MongoDB |
| **Respuesta** | El sistema ejecuta aggregation pipeline juntando colecciones Inscripciones y Usuarios, retorna JSON con lista completa |
| **Medida de la Respuesta** | Lista de 100 estudiantes cargada y renderizada en menos de 3 segundos |

---

### Disponibilidad

| Escenario de Calidad | EC-007 |
|----------------------|--------|
| **Atributo de Calidad** | Disponibilidad |
| **Fuente del Estímulo** | Estudiante |
| **Estímulo** | Intento de login y consulta de notas a las 3:00 AM un domingo |
| **Ambiente** | Sistema desplegado en servidor con operación continua 24/7 |
| **Respuesta** | El sistema procesa la petición y la consulta de notas normalmente retornando respuesta exitosa |
| **Medida de la Respuesta** | Sistema disponible 99.9% del tiempo durante el período académico completo (máximo 43 minutos de downtime por mes) |

---

### Escalabilidad

| Escenario de Calidad | EC-008 |
|----------------------|--------|
| **Atributo de Calidad** | Escalabilidad |
| **Fuente del Estímulo** | Múltiples usuarios simultáneos |
| **Estímulo** | Sistema procesando peticiones de 200 usuarios concurrentes: 50 consultas de notas, 30 registros de asistencia, 20 inscripciones |
| **Ambiente** | Base de datos MongoDB con 200 usuarios registrados, 50 cursos activos, 30 materias |
| **Respuesta** | El sistema procesa todas las peticiones concurrentes exitosamente utilizando pool de conexiones y sin bloqueos |
| **Medida de la Respuesta** | Degradación de rendimiento no mayor al 15% comparado con operación con 50 usuarios (tiempos de respuesta aumentan máximo 15%) |

---

| Escenario de Calidad | EC-009 |
|----------------------|--------|
| **Atributo de Calidad** | Escalabilidad |
| **Fuente del Estímulo** | Desarrollador del equipo |
| **Estímulo** | Necesidad de agregar nuevo rol Coordinador Académico con permisos específicos entre Admin y Profesor |
| **Ambiente** | Código fuente organizado en arquitectura de 4 capas: Presentación, Lógica de Negocio, Acceso a Datos, Modelo |
| **Respuesta** | Modificación requiere: 1) Agregar enum en Modelo, 2) Actualizar servicio de autorización en capa de Lógica, 3) Configurar endpoints en capa de Presentación |
| **Medida de la Respuesta** | Nuevo rol implementado en menos de 4 horas sin modificar ni romper funcionalidad de roles existentes |

---

### Integridad de Datos

| Escenario de Calidad | EC-010 |
|----------------------|--------|
| **Atributo de Calidad** | Integridad de Datos |
| **Fuente del Estímulo** | Profesor |
| **Estímulo** | Intento de registrar nota con valor 6.5 mediante POST a /api/notas |
| **Ambiente** | Sistema con validaciones activas en DTOs y capa de servicio |
| **Respuesta** | El sistema valida en DTO, lanza excepción, controlador captura y retorna HTTP 400 Bad Request con mensaje: La nota debe estar entre 0.0 y 5.0 |
| **Medida de la Respuesta** | 100% de notas fuera del rango 0.0-5.0 son rechazadas antes de persistir en MongoDB |

---

| Escenario de Calidad | EC-011 |
|----------------------|--------|
| **Atributo de Calidad** | Integridad de Datos |
| **Fuente del Estímulo** | Dos estudiantes simultáneamente |
| **Estímulo** | Dos estudiantes intentan inscribirse al mismo tiempo en un curso que tiene exactamente 1 cupo disponible |
| **Ambiente** | Sistema con curso cupoMaximo igual 30, cuposDisponibles igual 1, dos peticiones POST concurrentes a /api/inscripciones |
| **Respuesta** | MongoDB ejecuta operación findAndModify atómica con filtro cuposDisponibles mayor 0, solo una inscripción se completa exitosamente, la segunda recibe error de cupos agotados |
| **Medida de la Respuesta** | 100% de operaciones concurrentes sobre cupos mantienen consistencia sin inscripciones duplicadas ni cupos negativos |

---

| Escenario de Calidad | EC-012 |
|----------------------|--------|
| **Atributo de Calidad** | Integridad de Datos |
| **Fuente del Estímulo** | Administrador del sistema |
| **Estímulo** | Ejecución de backup completo de base de datos usando mongodump |
| **Ambiente** | Sistema con datos de 1 período académico completo: 200 usuarios, 50 cursos, 500 notas, 1000 registros de asistencia |
| **Respuesta** | Comando mongodump exporta todas las colecciones a archivos BSON, posterior mongorestore en ambiente de prueba recupera 100% de los datos correctamente |
| **Medida de la Respuesta** | Backup exitoso de toda la base de datos y restauración verificada sin pérdida de información |

---
