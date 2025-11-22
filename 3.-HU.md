# Historias de Usuario

**Sistema de Gestión de Estudiantes y Notas**  
**Total: 15 Historias de Usuario**

---

## Administrador (7 HU)

---

### HU01 - Crear Usuarios

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU01 |
| **Título** | Crear Usuarios del Sistema |
| **Como** | Administrador del sistema |
| **Quiero** | Crear usuarios asignando nombre, email, username, contraseña y rol |
| **Para** | Incorporar administradores, profesores y estudiantes al sistema |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ El formulario debe incluir campos: nombre, apellido, email, username, contraseña, confirmar contraseña, rol
- ✓ Email debe tener formato válido (contener @) y ser único en el sistema
- ✓ Username debe tener mínimo 4 caracteres, ser alfanumérico, y único en el sistema
- ✓ Contraseña debe cumplir: mínimo 8 caracteres, al menos 1 mayúscula, 1 minúscula, 1 número
- ✓ Campo "confirmar contraseña" debe coincidir con contraseña
- ✓ Roles disponibles en dropdown: ADMIN, PROFESOR, ESTUDIANTE
- ✓ Todos los campos son obligatorios
- ✓ Si email o username ya existen, mostrar error específico: "El email ya está registrado" o "El username ya existe"
- ✓ Al crear exitosamente, mostrar mensaje: "Usuario creado correctamente"
- ✓ Sistema registra automáticamente: fecha de creación, usuario que creó
- ✓ La contraseña se debe almacenar encriptada en la base de datos
- ✓ Redirigir a la lista de usuarios después de crear

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
La encriptación de contraseñas debe usar BCrypt con factor de trabajo mínimo de 10.

---

### HU02 - Listar Usuarios

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU02 |
| **Título** | Listar Usuarios del Sistema |
| **Como** | Administrador del sistema |
| **Quiero** | Ver la lista de todos los usuarios registrados |
| **Para** | Gestionar y revisar los usuarios del sistema |
| **Prioridad** | Alta |
| **Estimación** | 5 puntos |

**Criterios de Aceptación:**

- ✓ Mostrar tabla con columnas: Nombre Completo, Username, Email, Rol, Estado
- ✓ Nombre completo debe mostrar: apellido + nombre
- ✓ Rol debe mostrarse con badge de color (ej: Admin-rojo, Profesor-azul, Estudiante-verde)
- ✓ Estado debe mostrar: Activo (verde) o Inactivo (gris)
- ✓ Incluir filtro dropdown por rol con opciones: Todos, Admin, Profesor, Estudiante
- ✓ Incluir barra de búsqueda que filtre por: nombre, apellido, email o username
- ✓ La búsqueda debe ser en tiempo real (sin necesidad de botón buscar)
- ✓ Mostrar 20 usuarios por página con controles de paginación
- ✓ Indicar total de usuarios encontrados: "Mostrando 20 de 45 usuarios"
- ✓ Si no hay usuarios, mostrar mensaje: "No se encontraron usuarios"
- ✓ Cada fila debe tener botones de acción: Ver detalle, Editar (opcional), Activar/Desactivar
- ✓ Ordenar por defecto alfabéticamente por apellido

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
La búsqueda en tiempo real debe tener un debounce de 300ms para optimizar consultas.

---

### HU03 - Crear Curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU03 |
| **Título** | Crear Curso |
| **Como** | Administrador del sistema |
| **Quiero** | Crear cursos especificando nombre y descripción |
| **Para** | Organizar las asignaturas que se dictarán |
| **Prioridad** | Alta |
| **Estimación** | 5 puntos |

**Criterios de Aceptación:**

- ✓ Formulario debe incluir campos: nombre del curso (obligatorio), descripción (opcional)
- ✓ Nombre del curso debe tener entre 3 y 100 caracteres
- ✓ Descripción puede tener hasta 500 caracteres
- ✓ El nombre del curso no debe estar duplicado (validar unicidad)
- ✓ Si el nombre ya existe, mostrar error: "Ya existe un curso con ese nombre"
- ✓ Sistema genera automáticamente un código único alfanumérico (ej: "CUR-2025-001")
- ✓ Estado inicial del curso debe ser: Activo
- ✓ Registrar automáticamente: fecha de creación, usuario administrador que lo creó
- ✓ Al crear exitosamente, mostrar mensaje: "Curso creado con código: CUR-2025-001"
- ✓ Redirigir a la pantalla de asignación de profesor para ese curso
- ✓ Validar que los campos no contengan solo espacios en blanco

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
El código debe seguir el formato: CUR-{AÑO}-{SECUENCIAL} donde el secuencial es autoincremental.

---

### HU04 - Asignar Profesor a Curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU04 |
| **Título** | Asignar Profesor a Curso |
| **Como** | Administrador del sistema |
| **Quiero** | Asignar un profesor a cada curso |
| **Para** | Que pueda gestionar las notas de sus estudiantes |
| **Prioridad** | Alta |
| **Estimación** | 5 puntos |

**Criterios de Aceptación:**

- ✓ Mostrar lista de cursos activos sin profesor asignado
- ✓ Al seleccionar un curso, mostrar dropdown con usuarios que tienen rol PROFESOR
- ✓ El dropdown debe mostrar: nombre completo del profesor + email
- ✓ Validar que el usuario seleccionado tenga estado Activo
- ✓ Validar que el usuario seleccionado tenga rol PROFESOR (validación backend)
- ✓ Un curso solo puede tener UN profesor asignado a la vez
- ✓ Si el curso ya tiene profesor, mostrar mensaje: "Este curso ya tiene profesor asignado: [nombre]"
- ✓ Opción para "Reasignar profesor" que permita cambiar el profesor actual
- ✓ Al reasignar, solicitar confirmación: "¿Está seguro de cambiar al profesor?"
- ✓ Al asignar exitosamente, mostrar: "Profesor [nombre] asignado correctamente al curso [nombre curso]"
- ✓ Registrar en auditoría: curso, profesor asignado, fecha, admin que hizo la asignación
- ✓ Enviar notificación al profesor (opcional): "Has sido asignado al curso X"
- ✓ Actualizar lista de cursos para mostrar el profesor asignado

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Considerar implementar notificaciones por email en versiones futuras.

---

### HU05 - Asignar Estudiantes a Curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU05 |
| **Título** | Asignar Estudiantes a Curso |
| **Como** | Administrador del sistema |
| **Quiero** | Asignar estudiantes a los cursos disponibles |
| **Para** | Que puedan acceder a las notas de ese curso |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ Mostrar lista de cursos activos con su profesor asignado
- ✓ Al seleccionar un curso, mostrar dos listas: "Estudiantes disponibles" y "Estudiantes asignados"
- ✓ Lista de disponibles debe mostrar solo usuarios con rol ESTUDIANTE y estado Activo
- ✓ Lista de disponibles NO debe incluir estudiantes ya asignados a ese curso
- ✓ Cada estudiante debe mostrar: nombre completo, código/username, email
- ✓ Incluir barra de búsqueda para filtrar estudiantes por nombre o código
- ✓ Permitir selección múltiple de estudiantes (checkboxes)
- ✓ Botón "Asignar seleccionados" para agregar estudiantes al curso
- ✓ Validar que no se puedan asignar estudiantes duplicados (validación backend)
- ✓ Al asignar, crear registro de inscripción con: curso, estudiante, fecha de asignación, estado: Activo
- ✓ Mostrar mensaje de confirmación: "X estudiantes asignados correctamente"
- ✓ Lista de "Estudiantes asignados" debe actualizarse en tiempo real
- ✓ Opción para remover estudiantes con confirmación: "¿Está seguro de quitar a [nombre] del curso?"
- ✓ Al remover, validar si el estudiante tiene notas registradas, mostrar advertencia
- ✓ Registrar en auditoría cada asignación/remoción de estudiante

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Implementar interfaz dual-list box para mejor UX en la asignación masiva.

---

### HU06 - Listar Cursos

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU06 |
| **Título** | Listar Cursos con Asignaciones |
| **Como** | Administrador del sistema |
| **Quiero** | Ver todos los cursos con sus asignaciones |
| **Para** | Gestionar la organización académica |
| **Prioridad** | Media |
| **Estimación** | 5 puntos |

**Criterios de Aceptación:**

- ✓ Mostrar tabla con columnas: Código, Nombre, Profesor, Cantidad Estudiantes, Estado
- ✓ Columna Código debe mostrar el código único generado (ej: CUR-2025-001)
- ✓ Columna Profesor debe mostrar: nombre completo o "Sin asignar" si no tiene
- ✓ Columna Cantidad debe mostrar: número de estudiantes inscritos (ej: "15 estudiantes")
- ✓ Estado debe mostrar: Activo (verde) o Inactivo (gris) con badge
- ✓ Incluir filtro por estado: Todos, Activos, Inactivos
- ✓ Incluir barra de búsqueda que filtre por: nombre del curso o código
- ✓ Cada fila debe tener botones: Ver detalle, Asignar profesor, Asignar estudiantes
- ✓ Al hacer clic en "Ver detalle" abrir modal o página con:
  - Información completa del curso
  - Nombre y email del profesor asignado
  - Lista completa de estudiantes inscritos
  - Cantidad de evaluaciones creadas
  - Promedio general del curso
- ✓ Ordenar por defecto por fecha de creación (más recientes primero)
- ✓ Mostrar 20 cursos por página con paginación
- ✓ Indicar total: "Mostrando 20 de 35 cursos"

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
El modal de detalle debe cargar datos de forma lazy para optimizar rendimiento.

---

### HU07 - Ver Reportes Académicos

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU07 |
| **Título** | Ver Reportes Académicos |
| **Como** | Administrador del sistema |
| **Quiero** | Ver reportes estadísticos del sistema |
| **Para** | Conocer el estado académico general |
| **Prioridad** | Media |
| **Estimación** | 13 puntos |

**Criterios de Aceptación:**

- ✓ Dashboard debe mostrar cards con las siguientes métricas:
  - Total de estudiantes registrados (con icono)
  - Total de profesores registrados (con icono)
  - Total de cursos activos (con icono)
  - Total de cursos inactivos
- ✓ Card de "Promedio General Institucional":
  - Calcular promedio de todos los estudiantes activos
  - Mostrar con dos decimales
  - Mostrar clasificación con color (Bajo/Medio/Alto/Excelente)
- ✓ Sección "Mejores Cursos":
  - Listar top 5 cursos con mejor promedio
  - Mostrar: nombre curso, profesor, promedio, cantidad de estudiantes
- ✓ Sección "Cursos que requieren atención":
  - Listar cursos con promedio menor a 3.0
  - Mostrar: nombre curso, profesor, promedio, cantidad reprobados
- ✓ Gráfico de barras: "Distribución de estudiantes por clasificación"
  - Eje X: Bajo, Medio, Alto, Excelente
  - Eje Y: Cantidad de estudiantes
- ✓ Indicador de "Tasa de aprobación general":
  - Porcentaje de estudiantes con promedio ≥ 3.0
  - Visualización con gauge o barra de progreso
- ✓ Todas las estadísticas deben calcularse en tiempo real
- ✓ Tiempo de carga del dashboard completo: menos de 3 segundos
- ✓ Opción para "Actualizar datos" (botón de refresh)
- ✓ Mostrar fecha y hora de última actualización

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Utilizar agregaciones de MongoDB para optimizar las consultas estadísticas. Considerar implementar caché para reportes con actualización cada 5 minutos.

---

## Profesor (5 HU)

---

### HU08 - Ver Estudiantes del Curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU08 |
| **Título** | Ver Estudiantes del Curso |
| **Como** | Profesor asignado a un curso |
| **Quiero** | Ver la lista de estudiantes asignados a mis cursos |
| **Para** | Conocer quiénes están bajo mi responsabilidad |
| **Prioridad** | Alta |
| **Estimación** | 5 puntos |

**Criterios de Aceptación:**

- ✓ Solo mostrar cursos donde yo estoy asignado como profesor
- ✓ Mostrar dropdown o tabs para seleccionar entre mis cursos
- ✓ Al seleccionar un curso, mostrar tabla con:
  - Nombre completo (apellido, nombre)
  - Código/Username del estudiante
  - Email
  - Promedio actual del curso (con dos decimales)
  - Estado: Aprobando (≥3.0) o Reprobando (<3.0)
- ✓ Columna Estado debe tener indicador visual:
  - Verde con check para Aprobando
  - Rojo con X para Reprobando
  - Gris con guion para "Sin calificar"
- ✓ Columna Promedio debe mostrar:
  - Número con dos decimales
  - Clasificación con color (Bajo/Medio/Alto/Excelente)
  - "Sin calificar" si no tiene notas aún
- ✓ Ordenar por defecto alfabéticamente por apellido
- ✓ Incluir opción para ordenar por: nombre, promedio (mayor a menor, menor a mayor)
- ✓ Incluir búsqueda por nombre, apellido o código
- ✓ Mostrar resumen del curso arriba de la tabla:
  - Total estudiantes
  - Promedio del curso
  - Cantidad aprobando / reprobando
- ✓ Cada fila debe tener botón "Ver detalle" que muestre todas las notas del estudiante
- ✓ Si el curso no tiene estudiantes asignados, mostrar: "No hay estudiantes inscritos en este curso"

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Implementar lazy loading si el curso tiene más de 50 estudiantes.

---

### HU09 - Crear Evaluación con Porcentaje

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU09 |
| **Título** | Crear Evaluación con Porcentaje |
| **Como** | Profesor asignado a un curso |
| **Quiero** | Crear evaluaciones asignando un porcentaje de valor |
| **Para** | Definir cuánto vale cada nota en la calificación final |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ Seleccionar primero el curso de mis cursos asignados
- ✓ Formulario debe incluir:
  - Nombre de evaluación (obligatorio, 3-100 caracteres)
  - Porcentaje (obligatorio, número entre 1 y 100)
  - Descripción (opcional, hasta 300 caracteres)
  - Fecha de la evaluación (opcional)
- ✓ Validar que el nombre no esté duplicado dentro del mismo curso
- ✓ Mostrar indicador visual de "Porcentaje utilizado" vs "Porcentaje disponible":
  - Ejemplo: "Has usado 70% de 100% - Quedan 30% disponibles"
  - Usar barra de progreso visual
- ✓ Validar que la suma de porcentajes NO exceda 100%
- ✓ Si intento agregar un porcentaje que exceda 100%, mostrar error:
  - "No puedes agregar X%, solo quedan Y% disponibles"
- ✓ Permitir crear evaluaciones aunque no sume 100% aún (en progreso)
- ✓ Al guardar, mostrar mensaje: "Evaluación creada: [nombre] - [porcentaje]%"
- ✓ Mostrar lista de evaluaciones ya creadas con: nombre, porcentaje, cantidad de notas registradas
- ✓ Cada evaluación debe tener opciones: Editar, Eliminar
- ✓ Al editar porcentaje, recalcular automáticamente los promedios afectados
- ✓ Al eliminar evaluación, validar:
  - Si tiene notas registradas, mostrar advertencia: "Esta evaluación tiene X notas. ¿Seguro de eliminar?"
  - Al confirmar, eliminar evaluación Y todas sus notas asociadas
- ✓ Mostrar advertencia visual si la suma NO es 100%:
  - "⚠️ El total de porcentajes debe sumar 100% antes de calcular promedios finales"
- ✓ NO permitir que se cierren evaluaciones si la suma no es exactamente 100%

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Validar en backend que la suma sea exactamente 100.0 (no 99.99 ni 100.01) antes de permitir cierre del curso.

---

### HU10 - Registrar Nota en Evaluación

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU10 |
| **Título** | Registrar Nota en Evaluación |
| **Como** | Profesor asignado a un curso |
| **Quiero** | Registrar la calificación de un estudiante en una evaluación específica |
| **Para** | Llevar el registro de su desempeño |
| **Prioridad** | Alta |
| **Estimación** | 13 puntos |

**Criterios de Aceptación:**

- ✓ Seleccionar curso de mis cursos asignados
- ✓ Validar que el curso tenga evaluaciones creadas que sumen 100%
- ✓ Si las evaluaciones NO suman 100%, mostrar advertencia pero permitir registro parcial
- ✓ Mostrar dos opciones de vista:
  - **Vista por estudiante:** Selecciono estudiante y registro todas sus notas
  - **Vista por evaluación:** Selecciono evaluación y registro notas de todos los estudiantes
- ✓ En vista por estudiante:
  - Dropdown para seleccionar estudiante del curso
  - Mostrar lista de evaluaciones con inputs para registrar cada nota
  - Mostrar al lado de cada input: porcentaje de la evaluación
  - Mostrar debajo de cada input: aporte al promedio en tiempo real
- ✓ En vista por evaluación:
  - Dropdown para seleccionar evaluación
  - Mostrar tabla con: estudiante, input para nota, aporte calculado
  - Opción de "Guardar todas" al final
- ✓ Input de nota debe:
  - Aceptar solo números decimales
  - Validar rango 0.0 - 5.0
  - Mostrar error inmediato si está fuera de rango: "La nota debe estar entre 0.0 y 5.0"
  - Permitir máximo dos decimales
- ✓ Calcular y mostrar en tiempo real el aporte: nota × (porcentaje/100)
  - Ejemplo: Nota 4.5 en evaluación 30% → Aporte: 1.35
- ✓ Al guardar una nota:
  - Registrar: estudiante, curso, evaluación, nota, fecha/hora actual, profesor
  - Mostrar confirmación: "Nota registrada correctamente"
- ✓ Si el estudiante ya tiene nota en esa evaluación, mostrar advertencia:
  - "Este estudiante ya tiene nota X.X en esta evaluación. ¿Desea sobrescribirla?"
- ✓ Calcular automáticamente el promedio del estudiante después de guardar
- ✓ Mostrar promedio actualizado inmediatamente
- ✓ Validar que el estudiante esté inscrito en el curso (seguridad backend)
- ✓ Opción para agregar observación opcional (hasta 200 caracteres)

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Implementar validación de redondeo automático a 2 decimales. El cálculo del aporte debe mostrarse con 2 decimales también.

---

### HU11 - Editar Nota Registrada

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU11 |
| **Título** | Editar Nota Registrada |
| **Como** | Profesor asignado a un curso |
| **Quiero** | Editar notas previamente registradas |
| **Para** | Corregir errores de digitación |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ Solo puedo editar notas de mis cursos asignados (validación backend)
- ✓ Mostrar lista de notas registradas con:
  - Estudiante
  - Evaluación
  - Nota actual
  - Fecha de registro
  - Icono de "editado" si ya fue modificada
- ✓ Al hacer clic en editar, mostrar modal con:
  - Información de la nota: estudiante, evaluación, porcentaje
  - Nota actual (pre-cargada en el input)
  - Input para nueva nota
  - Observación actual y opción para modificarla
- ✓ Validar nueva nota en rango 0.0 - 5.0
- ✓ Mostrar comparación visual:
  - "Nota anterior: X.X → Nota nueva: Y.Y"
  - "Aporte anterior: Z.Z → Aporte nuevo: W.W"
- ✓ Solicitar confirmación antes de guardar:
  - "¿Está seguro de cambiar la nota de X.X a Y.Y?"
- ✓ Al confirmar, guardar en auditoría:
  - Usuario (profesor)
  - Fecha y hora exacta del cambio
  - Nota anterior
  - Nota nueva
  - Estudiante afectado
  - Evaluación
  - Curso
  - Razón del cambio (opcional)
- ✓ Marcar la nota con timestamp de "Última modificación"
- ✓ Recalcular automáticamente el promedio del estudiante
- ✓ Mostrar notificación al estudiante: "Tu nota en [evaluación] ha sido actualizada" (opcional)
- ✓ Mostrar mensaje de éxito: "Nota actualizada correctamente"
- ✓ Actualizar la tabla de notas sin recargar la página

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Los registros de auditoría deben almacenarse en una colección separada e inmutable.

---

### HU12 - Ver Reporte de Notas del Curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU12 |
| **Título** | Ver Reporte de Notas del Curso |
| **Como** | Profesor asignado a un curso |
| **Quiero** | Ver el reporte completo de notas de mi curso |
| **Para** | Analizar el rendimiento general |
| **Prioridad** | Media |
| **Estimación** | 13 puntos |

**Criterios de Aceptación:**

- ✓ Seleccionar curso de mis cursos asignados
- ✓ Mostrar tabla matricial con:
  - **Filas:** Estudiantes (ordenados alfabéticamente)
  - **Columnas:** Evaluaciones creadas + Promedio Final
  - **Celdas:** Notas o "Sin calificar"
- ✓ Cada celda de nota debe mostrar:
  - Nota con dos decimales
  - Color de fondo según clasificación
- ✓ Columna de Promedio Final debe mostrar:
  - Promedio ponderado calculado
  - Estado: Aprobado (verde) o Reprobado (rojo)
  - "Incompleto" si faltan evaluaciones
- ✓ Fila de resumen al final con:
  - Promedio de cada evaluación
  - Promedio general del curso
  - Nota más alta del curso
  - Nota más baja del curso
- ✓ Panel de estadísticas mostrando:
  - **Total estudiantes:** X
  - **Estudiantes aprobando:** Y (porcentaje)
  - **Estudiantes reprobando:** Z (porcentaje)
  - **Promedio del curso:** W.WW
  - **Clasificación del curso:** Alta/Media/Baja
- ✓ Gráfico de distribución:
  - Barras o pastel mostrando cantidad de estudiantes por clasificación
- ✓ Incluir filtros:
  - Ver solo aprobados
  - Ver solo reprobados
  - Ver solo estudiantes sin calificar
- ✓ Opción para exportar a Excel/CSV (opcional)
- ✓ Opción para imprimir el reporte
- ✓ Tiempo de carga: menos de 3 segundos
- ✓ Al hacer clic en una nota, poder editarla directamente desde la tabla

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Utilizar librerías como Apache POI para exportación a Excel. Implementar vista responsiva para tablas grandes.

---

## Estudiante (3 HU)

---

### HU13 - Consultar Mis Notas

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU13 |
| **Título** | Consultar Mis Notas por Curso |
| **Como** | Estudiante inscrito en cursos |
| **Quiero** | Ver todas mis notas organizadas por curso |
| **Para** | Conocer mi desempeño académico |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ Solo puedo ver MIS propias notas (validación de seguridad backend)
- ✓ Si intento acceder a notas de otro estudiante, retornar error 403 Forbidden
- ✓ Mostrar lista de mis cursos inscritos con cards o accordions
- ✓ Cada curso debe mostrar:
  - Nombre del curso
  - Código del curso
  - Nombre del profesor
  - Promedio actual con dos decimales
  - Estado: Aprobando/Reprobando/Incompleto
- ✓ Al expandir un curso, mostrar tabla con mis notas:
  - Evaluación
  - Nota obtenida
  - Porcentaje de la evaluación
  - Aporte al promedio final
  - Fecha de registro
  - Observaciones del profesor (si hay)
- ✓ Ejemplo de fila:
  - Parcial 1 | 4.5 | 30% | Aporta: 1.35 | 15/03/2025 | "Buen trabajo"
- ✓ Si una nota fue modificada, mostrar icono de "editado" con tooltip:
  - "Última modificación: [fecha]"
- ✓ Al final de cada curso, mostrar resumen:
  - Total acumulado hasta ahora
  - Evaluaciones pendientes
  - Porcentaje faltante
- ✓ Ejemplo: "Acumulado: 3.2 de 4.5 posible (faltan 55% de evaluaciones)"
- ✓ Indicador visual de progreso: barra mostrando porcentaje evaluado
- ✓ Usar código de colores para clasificación:
  - Rojo: 0.0-2.9 (Bajo)
  - Amarillo: 3.0-3.9 (Medio)
  - Azul: 4.0-4.5 (Alto)
  - Verde: 4.6-5.0 (Excelente)
- ✓ Ordenar cursos por: estado (reprobando primero) o alfabéticamente
- ✓ Si no tengo cursos inscritos, mostrar: "No estás inscrito en ningún curso actualmente"
- ✓ Si un curso no tiene notas, mostrar: "Aún no hay notas registradas en este curso"

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Implementar actualización en tiempo real usando WebSockets cuando el profesor registre una nueva nota (opcional).

---

### HU14 - Ver Promedio Ponderado por Curso

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU14 |
| **Título** | Ver Promedio Ponderado por Curso |
| **Como** | Estudiante inscrito en cursos |
| **Quiero** | Ver mi promedio ponderado de cada curso |
| **Para** | Saber si estoy aprobando |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ Mostrar para cada curso un card destacado con el promedio
- ✓ Fórmula de cálculo: Promedio = Σ(nota × porcentaje/100)
- ✓ Ejemplo de cálculo mostrado:
  - Parcial 1: 4.5 × 30% = 1.35
  - Taller: 4.0 × 20% = 0.80
  - Examen: 3.5 × 50% = 1.75
  - **Promedio Final = 3.90**
- ✓ Mostrar promedio con exactamente dos decimales
- ✓ Mostrar clasificación con badge de color:
  - Bajo (0.0-2.9): Rojo
  - Medio (3.0-3.9): Amarillo
  - Alto (4.0-4.5): Azul
  - Excelente (4.6-5.0): Verde
- ✓ Mostrar estado de aprobación:
  - ✅ "Aprobando" si promedio ≥ 3.0 (verde)
  - ❌ "Reprobando" si promedio < 3.0 (rojo)
  - ⏳ "Incompleto" si faltan evaluaciones por calificar (gris)
- ✓ Si el curso tiene evaluaciones que NO suman 100%:
  - Calcular promedio parcial
  - Mostrar advertencia: "⚠️ Promedio parcial (faltan evaluaciones por definir)"
  - Mostrar: "Evaluado: X% - Pendiente: Y%"
- ✓ Si no tengo ninguna nota registrada en el curso:
  - Mostrar: "Sin calificar"
  - No mostrar número de promedio
- ✓ Incluir indicador visual de progreso:
  - Gauge circular mostrando el promedio de 0 a 5
  - Coloreado según clasificación
- ✓ Tooltip explicativo al pasar mouse sobre el promedio:
  - "Tu promedio se calcula sumando: nota × peso de cada evaluación"
- ✓ Actualización automática cuando el profesor registre/edite notas

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
Usar librería de gráficos como Chart.js o ApexCharts para el gauge visual.

---

### HU15 - Ver Promedio General

| Campo | Descripción |
|-------|-------------|
| **Identificador** | HU15 |
| **Título** | Ver Promedio General de Todos los Cursos |
| **Como** | Estudiante inscrito en cursos |
| **Quiero** | Ver mi promedio general de todos mis cursos |
| **Para** | Conocer mi rendimiento académico global |
| **Prioridad** | Alta |
| **Estimación** | 8 puntos |

**Criterios de Aceptación:**

- ✓ Mostrar card destacado en dashboard principal con:
  - Título: "Tu Promedio General"
  - Promedio con dos decimales en tamaño grande
  - Clasificación con badge de color
  - Estado general (Aprobando/Reprobando)
- ✓ Fórmula de cálculo: Promedio General = Σ(promedios de cursos) / cantidad de cursos
- ✓ Solo incluir en el cálculo cursos que tengan al menos una nota registrada
- ✓ Ejemplo de cálculo:
  - Matemáticas: 4.2
  - Programación: 3.8
  - Bases de Datos: 4.5
  - **Promedio General = (4.2 + 3.8 + 4.5) / 3 = 4.17**
- ✓ Mostrar clasificación del promedio general:
  - Bajo (0.0-2.9)
  - Medio (3.0-3.9)
  - Alto (4.0-4.5)
  - Excelente (4.6-5.0)
- ✓ Mostrar estadísticas adicionales:
  - **Total cursos inscritos:** X
  - **Cursos aprobando:** Y (verde)
  - **Cursos reprobando:** Z (rojo)
  - **Cursos incompletos:** W (gris)
- ✓ Mostrar distribución visual:
  - Gráfico de pastel o barras con: aprobados vs reprobados
- ✓ Mostrar indicador de rendimiento:
  - "Tasa de aprobación: X%" = (cursos aprobando / total cursos) × 100
- ✓ Listar los cursos con mejor y peor desempeño:
  - **Mejor curso:** [nombre] - [promedio]
  - **Curso que requiere atención:** [nombre] - [promedio]
- ✓ Si NO tengo ningún curso con notas:
  - Mostrar: "Sin calificar aún"
  - No mostrar número de promedio
  - Mensaje: "Tus notas aparecerán aquí cuando los profesores las registren"
- ✓ Actualización automática en tiempo real cuando cambien notas
- ✓ Incluir gauge visual grande mostrando promedio de 0 a 5
- ✓ Opción para ver histórico de promedios (gráfico de línea) - OPCIONAL
- ✓ Opción para descargar certificado de notas - OPCIONAL

**Wireframe:**  
_(Pendiente)_

**Notas Adicionales:**  
El dashboard debe ser la página principal después del login para estudiantes. Considerar agregar gráfico histórico de evolución del promedio en futuras versiones.

---

**Fecha:** Noviembre 2025  
**Autor:** Juan Pablo Gallardo Rojas  
**Universidad:** Universidad Cooperativa de Colombia