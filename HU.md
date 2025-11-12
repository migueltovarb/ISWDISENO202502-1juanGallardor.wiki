
### HU001-HU020: Administrador

| Identificador | HU001 |
|---------------|-------|
| **Título** | Crear Usuarios del Sistema |
| **Descripción** | Como administrador del sistema, quiero crear nuevos usuarios asignando nombre completo, email, username, contraseña temporal y rol para incorporar administradores, profesores y estudiantes al sistema. |
| **Criterios de aceptación** | - El administrador puede crear usuarios especificando: nombre, apellido, email, username, contraseña temporal y rol.<br>- Las contraseñas deben cumplir política: mínimo 8 caracteres, 1 mayúscula, 1 minúscula, 1 número.<br>- Email y username deben ser únicos.<br>- Usuario creado queda marcado con flag mustChangePassword en true.<br>- El sistema registra en auditoría quién creó el usuario y cuándo. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU002 |
|---------------|-------|
| **Título** | Editar Información de Usuarios |
| **Descripción** | Como administrador del sistema, quiero editar la información de usuarios existentes para mantener actualizada la información. |
| **Criterios de aceptación** | - El administrador puede editar: nombre, apellido, email, estado (Activo/Inactivo).<br>- No se permite editar username ni contraseña directamente.<br>- Email debe seguir siendo único.<br>- Los cambios quedan registrados en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU003 |
|---------------|-------|
| **Título** | Eliminar Usuarios del Sistema |
| **Descripción** | Como administrador del sistema, quiero eliminar usuarios para dar de baja personal o estudiantes. |
| **Criterios de aceptación** | - Validación de no tener asignaciones activas.<br>- No se puede eliminar el último administrador.<br>- Implementa eliminación lógica (soft delete).<br>- Requiere confirmación antes de proceder. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU004 |
|---------------|-------|
| **Título** | Listar Usuarios con Filtros |
| **Descripción** | Como administrador del sistema, quiero listar todos los usuarios con capacidad de filtrar por rol para gestionar la información. |
| **Criterios de aceptación** | - Lista completa de usuarios mostrando: nombre, username, email, rol, estado.<br>- Filtros por rol y estado.<br>- Búsqueda por nombre, username o email.<br>- Paginación de 20 usuarios por página. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU005 |
|---------------|-------|
| **Título** | Crear Materias Académicas |
| **Descripción** | Como administrador del sistema, quiero crear nuevas materias especificando código, nombre, créditos y descripción. |
| **Criterios de aceptación** | - Código único, nombre (3-100 caracteres), créditos (1-10), descripción opcional.<br>- Código alfanumérico único en el sistema.<br>- Validación de no duplicados antes de guardar. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU006 |
|---------------|-------|
| **Título** | Editar Materias Existentes |
| **Descripción** | Como administrador del sistema, quiero editar información de materias existentes para corregir errores. |
| **Criterios de aceptación** | - Editar: nombre, créditos, descripción.<br>- Código es inmutable.<br>- Advertencia si tiene cursos activos asociados.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU007 |
|---------------|-------|
| **Título** | Eliminar Materias del Sistema |
| **Descripción** | Como administrador del sistema, quiero eliminar materias para dar de baja asignaturas que ya no se ofrecen. |
| **Criterios de aceptación** | - Validar que no tenga cursos activos en período actual.<br>- Eliminación lógica para integridad histórica.<br>- Confirmación antes de proceder. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU008 |
|---------------|-------|
| **Título** | Listar Todas las Materias |
| **Descripción** | Como administrador del sistema, quiero listar todas las materias con capacidad de búsqueda. |
| **Criterios de aceptación** | - Lista mostrando: código, nombre, créditos, cantidad de cursos.<br>- Búsqueda por código o nombre.<br>- Ordenamiento por código, nombre o créditos.<br>- Paginación de 20 por página. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU009 |
|---------------|-------|
| **Título** | Crear Cursos por Período |
| **Descripción** | Como administrador del sistema, quiero crear cursos asociándolos a materia y período académico. |
| **Criterios de aceptación** | - Especificar: materia, período, código de curso, cupo máximo, horario.<br>- Validación de existencia de materia y período.<br>- Código único dentro del período.<br>- Cupo máximo mayor a cero. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU010 |
|---------------|-------|
| **Título** | Editar Información de Cursos |
| **Descripción** | Como administrador del sistema, quiero editar información de cursos existentes. |
| **Criterios de aceptación** | - Editar: cupo máximo, horario, estado.<br>- No se puede reducir cupo por debajo de inscritos actuales.<br>- Advertencia si tiene estudiantes al cambiar a Inactivo. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU011 |
|---------------|-------|
| **Título** | Eliminar Cursos del Sistema |
| **Descripción** | Como administrador del sistema, quiero eliminar cursos cancelados o creados por error. |
| **Criterios de aceptación** | - Validar que no tenga estudiantes inscritos ni notas registradas.<br>- Confirmación antes de proceder.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU012 |
|---------------|-------|
| **Título** | Listar Cursos con Filtros |
| **Descripción** | Como administrador del sistema, quiero listar cursos con filtros para gestionar la oferta académica. |
| **Criterios de aceptación** | - Mostrar: código, materia, período, profesor, cupos totales y disponibles, estado.<br>- Filtros por: período, materia, estado.<br>- Búsqueda por código o materia.<br>- Paginación de 20 por página. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU013 |
|---------------|-------|
| **Título** | Asignar Profesor a Curso |
| **Descripción** | Como administrador del sistema, quiero asignar un profesor a un curso específico. |
| **Criterios de aceptación** | - Validar rol PROFESOR y ausencia de conflictos de horario.<br>- Un curso solo puede tener un profesor principal.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU014 |
|---------------|-------|
| **Título** | Remover Profesor de Curso |
| **Descripción** | Como administrador del sistema, quiero remover la asignación de un profesor de un curso. |
| **Criterios de aceptación** | - Validar que no haya notas pendientes de revisión.<br>- Confirmación antes de proceder.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU015 |
|---------------|-------|
| **Título** | Asignar Estudiante a Curso Manualmente |
| **Descripción** | Como administrador del sistema, quiero asignar estudiantes a cursos manualmente. |
| **Criterios de aceptación** | - Validar rol ESTUDIANTE y cupos disponibles.<br>- Prevenir inscripciones duplicadas.<br>- Decrementar cupos disponibles automáticamente.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU016 |
|---------------|-------|
| **Título** | Remover Estudiante de Curso |
| **Descripción** | Como administrador del sistema, quiero remover estudiantes de cursos. |
| **Criterios de aceptación** | - Incrementar cupos disponibles.<br>- Advertir si tiene notas registradas.<br>- Marcar inscripción como Retirado si tiene notas.<br>- Confirmación requerida. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU017 |
|---------------|-------|
| **Título** | Crear Período Académico |
| **Descripción** | Como administrador del sistema, quiero crear períodos académicos definiendo fechas. |
| **Criterios de aceptación** | - Nombre, fecha inicio, fecha fin, estado.<br>- Fecha fin posterior a fecha inicio.<br>- Solo un período Activo simultáneamente.<br>- Validación de no solapamiento. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU018 |
|---------------|-------|
| **Título** | Editar Período Académico |
| **Descripción** | Como administrador del sistema, quiero editar períodos académicos existentes. |
| **Criterios de aceptación** | - Editar: nombre, fechas, estado.<br>- Validación de fechas y solapamiento.<br>- Al activar uno, desactivar el anterior. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU019 |
|---------------|-------|
| **Título** | Configurar Sistema de Calificaciones |
| **Descripción** | Como administrador del sistema, quiero definir la configuración global de calificaciones. |
| **Criterios de aceptación** | - Configurar escala (0.0-5.0), nota mínima aprobatoria (3.0).<br>- Definir clasificaciones: Bajo (0.0-2.9), Medio (3.0-3.9), Alto (4.0-4.5), Excelente (4.6-5.0).<br>- Historial de cambios de configuración. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU020 |
|---------------|-------|
| **Título** | Ver Reportes Administrativos |
| **Descripción** | Como administrador del sistema, quiero ver reportes y estadísticas generales. |
| **Criterios de aceptación** | - Dashboard con: usuarios por rol, cursos activos, materias registradas, estudiantes inscritos, tasa de ocupación.<br>- Filtrar por período académico.<br>- Respuesta en menos de 3 segundos. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

### HU021-HU031: Profesor

| Identificador | HU021 |
|---------------|-------|
| **Título** | Registrar Nota de Estudiante |
| **Descripción** | Como profesor asignado a un curso, quiero registrar la calificación de un estudiante en una evaluación. |
| **Criterios de aceptación** | - Solo en cursos asignados al profesor.<br>- Validación de rango 0.0-5.0.<br>- Validar que estudiante esté inscrito.<br>- Observación opcional (máximo 500 caracteres).<br>- Registro automático de fecha/hora.<br>- Auditoría y recálculo automático de promedio. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU022 |
|---------------|-------|
| **Título** | Editar Nota Previamente Registrada |
| **Descripción** | Como profesor asignado a un curso, quiero editar notas previamente registradas. |
| **Criterios de aceptación** | - Solo en período académico activo.<br>- Validación de rango 0.0-5.0.<br>- Guardar en auditoría: nota anterior, nota nueva, usuario, fecha.<br>- Recálculo automático de promedio.<br>- Timestamp de última modificación. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU023 |
|---------------|-------|
| **Título** | Agregar Observaciones a Notas |
| **Descripción** | Como profesor asignado a un curso, quiero agregar observaciones textuales en las notas. |
| **Criterios de aceptación** | - Observaciones opcionales de hasta 500 caracteres.<br>- Sanitización de texto.<br>- Visibles para el estudiante.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU024 |
|---------------|-------|
| **Título** | Ver Lista de Estudiantes del Curso |
| **Descripción** | Como profesor asignado a un curso, quiero ver la lista completa de estudiantes inscritos. |
| **Criterios de aceptación** | - Mostrar: nombre, código, email, promedio actual.<br>- Ordenar alfabéticamente por apellido.<br>- Búsqueda por nombre o código.<br>- Actualización en tiempo real. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU025 |
|---------------|-------|
| **Título** | Registrar Asistencia de Estudiantes |
| **Descripción** | Como profesor asignado a un curso, quiero registrar la asistencia de estudiantes por fecha. |
| **Criterios de aceptación** | - Estados: Presente, Ausente, Tarde.<br>- Fecha dentro del período académico.<br>- No permitir fechas futuras.<br>- Registro automático de profesor y timestamp. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU026 |
|---------------|-------|
| **Título** | Editar Registros de Asistencia |
| **Descripción** | Como profesor asignado a un curso, quiero editar registros de asistencia. |
| **Criterios de aceptación** | - Cambiar estado entre Presente, Ausente, Tarde.<br>- Dentro del período activo.<br>- Registro en auditoría con estado anterior y nuevo.<br>- Recálculo de porcentajes. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU027 |
|---------------|-------|
| **Título** | Ver Reporte de Asistencia |
| **Descripción** | Como profesor asignado a un curso, quiero ver reportes de asistencia. |
| **Criterios de aceptación** | - Reporte por estudiante: total clases, presencias, ausencias, tardes, porcentaje.<br>- Reporte por fecha mostrando quiénes faltaron.<br>- Filtrar por rango de fechas.<br>- Exportar a CSV (opcional). |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU028 |
|---------------|-------|
| **Título** | Crear Evaluaciones del Curso |
| **Descripción** | Como profesor asignado a un curso, quiero crear evaluaciones definiendo tipo, nombre y fecha. |
| **Criterios de aceptación** | - Tipos: Quiz, Taller, Examen, Proyecto.<br>- Nombre obligatorio (hasta 100 caracteres).<br>- Fecha dentro del período académico.<br>- Descripción opcional (hasta 500 caracteres). |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU029 |
|---------------|-------|
| **Título** | Editar Evaluaciones Existentes |
| **Descripción** | Como profesor asignado a un curso, quiero editar evaluaciones existentes. |
| **Criterios de aceptación** | - Editar: nombre, fecha, descripción.<br>- Tipo es inmutable.<br>- Advertencia si hay notas registradas.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU030 |
|---------------|-------|
| **Título** | Asignar Porcentajes a Tipos de Evaluación |
| **Descripción** | Como profesor asignado a un curso, quiero asignar porcentaje de peso a cada tipo de evaluación. |
| **Criterios de aceptación** | - Porcentajes entre 0 y 100 para cada tipo.<br>- Suma debe ser exactamente 100.<br>- Recálculo automático de promedios al guardar.<br>- Registro en auditoría. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU031 |
|---------------|-------|
| **Título** | Crear Contenido del Curso |
| **Descripción** | Como profesor asignado a un curso, quiero crear y publicar contenido académico. |
| **Criterios de aceptación** | - Título (hasta 200 caracteres), descripción (hasta 5000 caracteres), tipo (Tema/Recurso/Lectura).<br>- Estado: Publicado o Borrador.<br>- Solo contenido Publicado visible para estudiantes.<br>- Campo de orden para reorganización. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

### HU032-HU043: Estudiante

| Identificador | HU032 |
|---------------|-------|
| **Título** | Ver Notas por Materia |
| **Descripción** | Como estudiante inscrito en cursos, quiero consultar todas mis notas por cada materia. |
| **Criterios de aceptación** | - Lista de materias inscritas.<br>- Por materia: tipo evaluación, calificación, fecha, observaciones.<br>- Solo ver propias notas.<br>- Ordenar por fecha (más recientes primero).<br>- Mostrar promedio actual y estado. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU033 |
|---------------|-------|
| **Título** | Ver Detalle de Cada Nota |
| **Descripción** | Como estudiante inscrito en cursos, quiero ver el detalle completo de cada nota. |
| **Criterios de aceptación** | - Detalle expandido: tipo, calificación, fecha, observaciones.<br>- Nombre de evaluación si está asociada.<br>- Indicar si fue modificada con fecha de modificación.<br>- Mostrar porcentaje que representa en nota final. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU034 |
|---------------|-------|
| **Título** | Ver Promedio por Materia |
| **Descripción** | Como estudiante inscrito en cursos, quiero ver el promedio individual de cada materia. |
| **Criterios de aceptación** | - Promedio calculado con dos decimales.<br>- Clasificación: Bajo, Medio, Alto, Excelente.<br>- Código de color para identificación visual.<br>- Sin calificar si no hay notas. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU035 |
|---------------|-------|
| **Título** | Ver Promedio General |
| **Descripción** | Como estudiante inscrito en cursos, quiero ver mi promedio general de todas las materias. |
| **Criterios de aceptación** | - Promedio general del período actual con dos decimales.<br>- Clasificación correspondiente.<br>- Cantidad de materias aprobadas vs reprobadas.<br>- Cálculo en tiempo real. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU036 |
|---------------|-------|
| **Título** | Ver Estado de Aprobación por Materia |
| **Descripción** | Como estudiante inscrito en cursos, quiero ver si estoy aprobando o reprobando cada materia. |
| **Criterios de aceptación** | - Estado automático: Aprobado (mayor igual 3.0), Reprobado (menor 3.0).<br>- Indicador visual claro.<br>- En curso si no hay notas.<br>- Actualización automática al registrar notas. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU037 |
|---------------|-------|
| **Título** | Ver Clasificación de Promedio |
| **Descripción** | Como estudiante inscrito en cursos, quiero ver la clasificación de mi promedio. |
| **Criterios de aceptación** | - Clasificación por materia y general.<br>- Rangos: Bajo (0.0-2.9), Medio (3.0-3.9), Alto (4.0-4.5), Excelente (4.6-5.0).<br>- Código de colores: Rojo, Amarillo, Azul, Verde.<br>- Actualización en tiempo real. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU038 |
|---------------|-------|
| **Título** | Ver Registro de Asistencia |
| **Descripción** | Como estudiante inscrito en cursos, quiero consultar mi registro completo de asistencia por curso. |
| **Criterios de aceptación** | - Fechas con estado: Presente, Ausente, Tarde.<br>- Resumen: total clases, presencias, ausencias, tardes, porcentaje.<br>- Ordenar cronológicamente.<br>- Filtrar por curso. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU039 |
|---------------|-------|
| **Título** | Ver Fechas de Asistencias e Inasistencias |
| **Descripción** | Como estudiante inscrito en cursos, quiero ver fechas específicas de mis asistencias e inasistencias. |
| **Criterios de aceptación** | - Lista detallada con día y estado.<br>- Filtrar por: Todas, Solo ausencias, Solo presencias, Solo tardes.<br>- Ordenar ascendente o descendentemente.<br>- Código de colores por estado. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU040 |
|---------------|-------|
| **Título** | Inscribir Materias Disponibles |
| **Descripción** | Como estudiante activo, quiero inscribir materias disponibles en el período activo. |
| **Criterios de aceptación** | - Ver cursos disponibles: materia, código, profesor, horario, cupos.<br>- Validar cupos disponibles y ausencia de inscripción duplicada.<br>- Validar conflictos de horario.<br>- Decrementar cupos automáticamente.<br>- Crear documento de Inscripción. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU041 |
|---------------|-------|
| **Título** | Ver Horario de Clases |
| **Descripción** | Como estudiante inscrito, quiero ver mi horario semanal de clases. |
| **Criterios de aceptación** | - Grilla semanal (días vs horas).<br>- Por celda: materia, código, profesor, aula.<br>- Solo cursos inscritos activos.<br>- Colores distintos por materia.<br>- Imprimir o descargar (opcional). |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU042 |
|---------------|-------|
| **Título** | Ver Contenido de Cursos |
| **Descripción** | Como estudiante inscrito, quiero acceder al material publicado por el profesor. |
| **Criterios de aceptación** | - Solo contenido estado Publicado.<br>- Mostrar: título, descripción, tipo, fecha publicación.<br>- Ordenar según orden del profesor.<br>- Expandir para ver contenido completo.<br>- Búsqueda por título. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU043 |
|---------------|-------|
| **Título** | Calcular Nota Mínima para Aprobar |
| **Descripción** | Como estudiante inscrito, quiero calcular qué nota necesito en evaluaciones pendientes para aprobar. |
| **Criterios de aceptación** | - Mostrar notas actuales y evaluaciones pendientes.<br>- Calcular nota mínima necesaria considerando porcentajes.<br>- Indicar si es matemáticamente imposible aprobar.<br>- Verificar si nota requerida es alcanzable (menor igual 5.0).<br>- Resultado con dos decimales. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

### HU044-HU053: Sistema General

| Identificador | HU044 |
|---------------|-------|
| **Título** | Iniciar Sesión en el Sistema |
| **Descripción** | Como usuario registrado, quiero iniciar sesión con mis credenciales. |
| **Criterios de aceptación** | - Login con username/email y contraseña.<br>- Mensaje genérico si credenciales incorrectas.<br>- Redirigir a cambio de contraseña si mustChangePassword igual true.<br>- Bloqueo 5 minutos después de 3 intentos fallidos. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU045 |
|---------------|-------|
| **Título** | Cerrar Sesión |
| **Descripción** | Como usuario autenticado, quiero cerrar mi sesión de forma segura. |
| **Criterios de aceptación** | - Botón de logout visible desde cualquier pantalla.<br>- Limpiar información de sesión local.<br>- Redirigir a pantalla de login.<br>- No quedan datos sensibles almacenados. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU046 |
|---------------|-------|
| **Título** | Cambiar Contraseña desde Perfil |
| **Descripción** | Como usuario autenticado, quiero cambiar mi contraseña desde mi perfil. |
| **Criterios de aceptación** | - Ingresar contraseña actual para validación.<br>- Nueva contraseña dos veces (confirmación).<br>- Política: 8 caracteres, 1 mayúscula, 1 minúscula, 1 número.<br>- Nueva contraseña diferente de actual.<br>- Actualizar flag mustChangePassword a false. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU047 |
|---------------|-------|
| **Título** | Cambio Obligatorio de Contraseña Temporal |
| **Descripción** | Como usuario nuevo, quiero cambiar mi contraseña temporal en el primer login. |
| **Criterios de aceptación** | - Si mustChangePassword igual true, redirigir automáticamente después de login.<br>- No permitir acceso a otras funcionalidades hasta cambiar.<br>- Mensaje explicativo sobre obligatoriedad.<br>- Aplicar misma política de contraseña.<br>- Actualizar flag a false después del cambio. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU048 |
|---------------|-------|
| **Título** | Cálculo Automático de Promedio por Materia |
| **Descripción** | Como sistema, quiero calcular automáticamente el promedio de cada materia al registrar o modificar notas. |
| **Criterios de aceptación** | - Trigger automático al crear o editar nota.<br>- Considerar todas las notas del estudiante en el curso.<br>- Aplicar porcentajes de peso de cada tipo de evaluación.<br>- Promedio con dos decimales.<br>- Si no hay notas, promedio es null.<br>- Proceso transaccional. |
| **Wireframe** | (No aplica - Backend) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU049 |
|---------------|-------|
| **Título** | Cálculo Automático de Promedio General |
| **Descripción** | Como sistema, quiero calcular automáticamente el promedio general cuando cambia promedio de materia. |
| **Criterios de aceptación** | - Trigger automático al actualizar promedio de materia.<br>- Promedio aritmético de promedios de todas las materias del período.<br>- Solo materias con al menos una nota.<br>- Promedio con dos decimales.<br>- Proceso transaccional eficiente con aggregation pipeline. |
| **Wireframe** | (No aplica - Backend) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU050 |
|---------------|-------|
| **Título** | Validación de Rango de Notas |
| **Descripción** | Como sistema, quiero validar que todas las notas estén en el rango 0.0-5.0 antes de guardarlas. |
| **Criterios de aceptación** | - Validación en DTO.<br>- Validación adicional en servicio.<br>- Excepción con mensaje descriptivo si fuera de rango.<br>- HTTP 400 Bad Request en controlador.<br>- Redondeo automático a dos decimales. |
| **Wireframe** | (No aplica - Backend) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU051 |
|---------------|-------|
| **Título** | Clasificación Automática de Promedios |
| **Descripción** | Como sistema, quiero clasificar automáticamente cada promedio según rangos configurados. |
| **Criterios de aceptación** | - Asignar clasificación al calcular promedio.<br>- Rangos: Bajo (0.0-2.9), Medio (3.0-3.9), Alto (4.0-4.5), Excelente (4.6-5.0).<br>- Servicio centralizado reutilizable.<br>- Almacenar clasificación con promedio.<br>- Actualización automática al cambiar promedio. |
| **Wireframe** | (No aplica - Backend) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU052 |
|---------------|-------|
| **Título** | Registro Automático en Log de Auditoría |
| **Descripción** | Como sistema, quiero registrar automáticamente modificaciones de notas en log de auditoría. |
| **Criterios de aceptación** | - Entrada automática en cada crear/editar/eliminar nota.<br>- Contenido: usuario, fecha/hora, tipo acción, entidad afectada, valores anterior y nuevo.<br>- Colección separada AuditoriaLog en MongoDB.<br>- Logs inmutables.<br>- No afectar rendimiento (asíncrono). |
| **Wireframe** | (No aplica - Backend) |
| **Autor** | Juan Pablo Gallardo Rojas |

---

| Identificador | HU053 |
|---------------|-------|
| **Título** | Búsqueda Global de Entidades |
| **Descripción** | Como usuario del sistema, quiero buscar y filtrar estudiantes, profesores, materias y cursos. |
| **Criterios de aceptación** | - Búsqueda global por: nombre, apellido, email, username, código (usuarios); código, nombre (materias); código, materia, profesor (cursos).<br>- Case-insensitive con regex.<br>- Resultados agrupados por tipo.<br>- Máximo 5 resultados por categoría en vista rápida.<br>- Paginación de 20 elementos.<br>- Respuesta en menos de 2 segundos con índices MongoDB. |
| **Wireframe** | (Pendiente) |
| **Autor** | Juan Pablo Gallardo Rojas |

---
