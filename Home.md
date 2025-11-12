<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema de Gestión Académica (SIGEA)</h1>
<p><strong>Proyecto:</strong> Sistema de Gestión de Estudiantes y Notas<br>
<strong>Autor:</strong> Juan Pablo Gallardo Rojas<br>
<strong>Tecnología:</strong> Spring Boot 3.x + MongoDB 6.x + Java 17<br>
<strong>Universidad:</strong> Universidad Cooperativa de Colombia<br>
<strong>Fecha:</strong> Noviembre 2025</p>
<hr>
<h2>Tabla de Contenidos</h2>
<ol>
<li><a href="https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#requisitos-funcionales">Requisitos Funcionales</a></li>
<li><a href="https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#requisitos-no-funcionales">Requisitos No Funcionales</a></li>
<li><a href="https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#historias-de-usuario">Historias de Usuario</a></li>
<li><a href="https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#escenarios-de-calidad">Escenarios de Calidad</a></li>
</ol>
<hr>
<h2>Requisitos Funcionales</h2>
<h3>Administrador (20 RF)</h3>
<h4>Gestión de Usuarios</h4>
<ul>
<li><strong>RF01:</strong> Crear usuarios (Admin, Profesor, Estudiante) asignando nombre, email, username, contraseña temporal y rol</li>
<li><strong>RF02:</strong> Editar información de usuarios existentes (nombre, email, estado activo/inactivo)</li>
<li><strong>RF03:</strong> Eliminar usuarios del sistema</li>
<li><strong>RF04:</strong> Listar todos los usuarios del sistema con filtros por rol</li>
</ul>
<h4>Gestión de Materias</h4>
<ul>
<li><strong>RF05:</strong> Crear materias especificando código, nombre, créditos y descripción</li>
<li><strong>RF06:</strong> Editar información de materias existentes</li>
<li><strong>RF07:</strong> Eliminar materias del sistema</li>
<li><strong>RF08:</strong> Listar todas las materias disponibles</li>
</ul>
<h4>Gestión de Cursos</h4>
<ul>
<li><strong>RF09:</strong> Crear cursos asociándolos a una materia, período académico y definiendo cupo máximo</li>
<li><strong>RF10:</strong> Editar información de cursos existentes (horarios, cupos, estado)</li>
<li><strong>RF11:</strong> Eliminar cursos del sistema</li>
<li><strong>RF12:</strong> Listar todos los cursos con filtros por período y materia</li>
</ul>
<h4>Asignaciones</h4>
<ul>
<li><strong>RF13:</strong> Asignar profesores a cursos específicos</li>
<li><strong>RF14:</strong> Remover profesores de cursos</li>
<li><strong>RF15:</strong> Asignar estudiantes a cursos manualmente</li>
<li><strong>RF16:</strong> Remover estudiantes de cursos</li>
</ul>
<h4>Gestión de Períodos Académicos</h4>
<ul>
<li><strong>RF17:</strong> Crear períodos académicos definiendo nombre, fecha inicio y fecha fin</li>
<li><strong>RF18:</strong> Editar períodos académicos existentes</li>
<li><strong>RF19:</strong> Definir configuración de calificaciones del sistema (escala de notas, porcentajes, nota mínima aprobatoria)</li>
</ul>
<h4>Reportes</h4>
<ul>
<li><strong>RF20:</strong> Ver reportes generales del sistema (cantidad de usuarios, cursos activos, estadísticas)</li>
</ul>
<hr>
<h3>Profesor (11 RF)</h3>
<h4>Gestión de Notas</h4>
<ul>
<li><strong>RF21:</strong> Registrar notas individuales para estudiantes en sus cursos asignados</li>
<li><strong>RF22:</strong> Editar notas previamente registradas (dentro del período permitido)</li>
<li><strong>RF23:</strong> Agregar observaciones textuales a cada nota registrada</li>
<li><strong>RF24:</strong> Ver lista completa de estudiantes inscritos en sus cursos</li>
</ul>
<h4>Gestión de Asistencia</h4>
<ul>
<li><strong>RF25:</strong> Registrar asistencia de estudiantes por fecha y curso</li>
<li><strong>RF26:</strong> Editar registros de asistencia previos</li>
<li><strong>RF27:</strong> Ver reporte de asistencia por estudiante y por curso</li>
</ul>
<h4>Gestión de Evaluaciones</h4>
<ul>
<li><strong>RF28:</strong> Crear evaluaciones especificando tipo (Quiz, Taller, Examen, Proyecto), nombre y fecha</li>
<li><strong>RF29:</strong> Editar evaluaciones existentes</li>
<li><strong>RF30:</strong> Asignar porcentaje de peso a cada tipo de evaluación en el curso</li>
<li><strong>RF31:</strong> Crear contenido del curso (temas, recursos, material de apoyo)</li>
</ul>
<hr>
<h3>Estudiante (12 RF)</h3>
<h4>Consulta de Notas</h4>
<ul>
<li><strong>RF32:</strong> Ver todas sus notas por materia inscrita</li>
<li><strong>RF33:</strong> Ver detalle de cada nota incluyendo fecha de registro, tipo de evaluación y observaciones del profesor</li>
<li><strong>RF34:</strong> Ver promedio calculado por cada materia</li>
<li><strong>RF35:</strong> Ver promedio general de todas las materias</li>
<li><strong>RF36:</strong> Ver estado de aprobación por materia (Aprobado/Reprobado)</li>
<li><strong>RF37:</strong> Ver clasificación de su promedio (Bajo/Medio/Alto/Excelente)</li>
</ul>
<h4>Consulta de Asistencia</h4>
<ul>
<li><strong>RF38:</strong> Ver su registro completo de asistencia por curso</li>
<li><strong>RF39:</strong> Ver fechas específicas de asistencias e inasistencias</li>
</ul>
<h4>Gestión Académica</h4>
<ul>
<li><strong>RF40:</strong> Inscribir materias disponibles según oferta del período académico</li>
<li><strong>RF41:</strong> Ver horario de clases de todas sus materias inscritas</li>
<li><strong>RF42:</strong> Ver contenido de los cursos en los que está inscrito (material, temas)</li>
</ul>
<h4>Herramientas de Cálculo</h4>
<ul>
<li><strong>RF43:</strong> Calcular nota mínima necesaria en evaluaciones pendientes para aprobar una materia</li>
</ul>
<hr>
<h3>General (10 RF)</h3>
<h4>Sesión de Usuario</h4>
<ul>
<li><strong>RF44:</strong> Iniciar sesión con username/email y contraseña</li>
<li><strong>RF45:</strong> Cerrar sesión activa</li>
<li><strong>RF46:</strong> Cambiar contraseña desde el perfil personal</li>
<li><strong>RF47:</strong> Cambio obligatorio de contraseña temporal en primer inicio de sesión</li>
</ul>
<h4>Cálculos Automáticos</h4>
<ul>
<li><strong>RF48:</strong> Calcular automáticamente promedio por materia al registrar/modificar notas</li>
<li><strong>RF49:</strong> Calcular automáticamente promedio general del estudiante</li>
<li><strong>RF50:</strong> Validar que todas las notas estén en el rango 0.0 a 5.0</li>
<li><strong>RF51:</strong> Clasificar automáticamente el promedio según rangos definidos (Bajo: 0.0-2.9, Medio: 3.0-3.9, Alto: 4.0-4.5, Excelente: 4.6-5.0)</li>
</ul>
<h4>Auditoría</h4>
<ul>
<li><strong>RF52:</strong> Registrar en log cada modificación de notas con usuario, fecha/hora, valor anterior y nuevo valor</li>
</ul>
<h4>Búsqueda</h4>
<ul>
<li><strong>RF53:</strong> Buscar y filtrar estudiantes, profesores, materias y cursos</li>
</ul>
<hr>
<h2>Requisitos No Funcionales</h2>
<h3>Total: 12 RNF Obligatorios</h3>
<hr>
<h3>Seguridad (4 RNF)</h3>
<p><strong>RNF01 - Control de Acceso por Roles (RBAC)</strong><br>
El sistema debe implementar autorización basada en roles. Solo el administrador puede crear usuarios. Los profesores únicamente pueden modificar notas de sus cursos asignados. Los estudiantes solo pueden consultar su propia información académica.</p>
<p><strong>Medida:</strong> Pruebas de autorización exitosas para cada rol intentando acceder a recursos no permitidos</p>
<hr>
<p><strong>RNF02 - Seguridad de Contraseñas</strong><br>
Las contraseñas deben cumplir con una política de seguridad: mínimo ocho caracteres, incluir al menos una letra mayúscula, una letra minúscula y un número.</p>
<p><strong>Medida:</strong> Validación funcional en el proceso de creación y cambio de contraseñas</p>
<hr>
<p><strong>RNF03 - Privacidad de Notas</strong><br>
Los datos de calificaciones son confidenciales y solo pueden ser accedidos por el estudiante propietario de esas notas, el profesor asignado al curso correspondiente y los administradores del sistema.</p>
<p><strong>Medida:</strong> Pruebas de control de acceso verificando que roles no autorizados reciban error 403 Forbidden</p>
<hr>
<p><strong>RNF04 - Auditoría de Modificaciones</strong><br>
El sistema debe mantener un registro de auditoría para cada modificación de notas. Este registro debe incluir el usuario que realizó la modificación, la fecha y hora exacta, el valor anterior de la nota y el nuevo valor asignado.</p>
<p><strong>Medida:</strong> Colección de auditoría en MongoDB con documentos timestamped verificables</p>
<hr>
<h3>Desempeño / Rendimiento (2 RNF)</h3>
<p><strong>RNF05 - Tiempo de Respuesta - Consultas Simples</strong><br>
Las operaciones de consulta simples como visualización de notas propias o listado de cursos deben completarse en menos de dos segundos bajo condiciones normales de operación.</p>
<p><strong>Medida:</strong> Pruebas con Postman o JMeter midiendo tiempo de respuesta promedio de al menos diez peticiones</p>
<hr>
<p><strong>RNF06 - Carga de Listas</strong><br>
La carga y visualización de listas que contengan hasta cien registros, como lista de estudiantes de un curso o lista de materias disponibles, debe completarse en un tiempo máximo de tres segundos.</p>
<p><strong>Medida:</strong> Pruebas de carga con conjuntos de datos de cien registros reales</p>
<hr>
<h3>Disponibilidad (1 RNF)</h3>
<p><strong>RNF07 - Disponibilidad del Sistema</strong><br>
El sistema debe mantener una disponibilidad del noventa y nueve punto nueve por ciento, operando de manera continua las veinticuatro horas del día los siete días de la semana. Esta disponibilidad es necesaria porque los estudiantes pueden tener entregas o consultas de notas fuera del horario académico tradicional.</p>
<p><strong>Medida:</strong> Monitoreo de uptime durante el período de pruebas del proyecto, con registro de caídas del sistema si las hubiera</p>
<hr>
<h3>Escalabilidad (2 RNF)</h3>
<p><strong>RNF08 - Capacidad de Usuarios</strong><br>
El sistema debe ser capaz de manejar hasta doscientos usuarios registrados en la base de datos sin presentar degradación notable en el rendimiento de las operaciones habituales.</p>
<p><strong>Medida:</strong> Pruebas de carga con una base de datos poblada con doscientos usuarios simulados</p>
<hr>
<p><strong>RNF09 - Diseño en Capas</strong><br>
El código debe organizarse siguiendo una arquitectura en capas claramente definida: Capa de Presentación con controllers REST, Capa de Lógica de Negocio con services, Capa de Acceso a Datos con repositories, y Capa de Modelo con documents. Esta separación facilita el mantenimiento y la extensibilidad futura del sistema.</p>
<p><strong>Medida:</strong> Revisión de la estructura del proyecto verificando la correcta separación de responsabilidades</p>
<hr>
<h3>Integridad de Datos (3 RNF)</h3>
<p><strong>RNF10 - Validación de Datos</strong><br>
Todas las entradas de datos provenientes de los usuarios deben ser validadas antes de persistirse en MongoDB. Las validaciones incluyen el rango de notas entre cero punto cero y cinco punto cero, formatos válidos de correo electrónico, y longitudes apropiadas de campos de texto.</p>
<p><strong>Medida:</strong> Pruebas con datos inválidos verificando que el sistema los rechace apropiadamente</p>
<hr>
<p><strong>RNF11 - Consistencia de Datos</strong><br>
Las operaciones críticas que modifican múltiples documentos relacionados, como la inscripción de un estudiante a un curso que debe actualizar tanto el documento del estudiante como el del curso, deben garantizar consistencia mediante transacciones o validaciones adecuadas.</p>
<p><strong>Medida:</strong> Pruebas de casos límite verificando que los datos permanezcan consistentes</p>
<hr>
<p><strong>RNF12 - Respaldo de Datos</strong><br>
Los datos almacenados en MongoDB deben ser respaldables mediante herramientas estándar como mongodump, garantizando que la información académica pueda recuperarse en caso de pérdida accidental.</p>
<p><strong>Medida:</strong> Documentación del procedimiento de respaldo y prueba exitosa de restauración desde un backup</p>
<hr>
<h3>Resumen de RNF por Atributo de Calidad</h3>

Atributo de Calidad | Cantidad | RNF
-- | -- | --
Seguridad | 4 | RNF01-RNF04
Desempeño/Rendimiento | 2 | RNF05-RNF06
Disponibilidad | 1 | RNF07
Escalabilidad | 2 | RNF08-RNF09
Integridad de Datos | 3 | RNF10-RNF12
TOTAL | 12 |  


<hr>
<h2>Resumen del Proyecto</h2>
<h3>Requisitos Totales</h3>
<ul>
<li><strong>Requisitos Funcionales:</strong> 53 RF</li>
<li><strong>Requisitos No Funcionales:</strong> 12 RNF</li>
<li><strong>Historias de Usuario:</strong> 53 HU</li>
<li><strong>Escenarios de Calidad:</strong> 12 EC</li>
</ul>
<h3>Stack Tecnológico</h3>
<ul>
<li><strong>Backend:</strong> Spring Boot 3.x + Java 17</li>
<li><strong>Base de Datos:</strong> MongoDB 6.x</li>
</ul>
<h3>Arquitectura</h3>
<ul>
<li><strong>Patrón:</strong> Arquitectura en Capas (4 capas)
<ul>
<li>Capa de Presentación (Controllers REST)</li>
<li>Capa de Lógica de Negocio (Services)</li>
<li>Capa de Acceso a Datos (Repositories)</li>
<li>Capa de Modelo (Documents/Entities)</li>
</ul>
</li>
</ul>
<hr>
<p><strong>Última actualización:</strong> Noviembre 2025<br>
<strong>Autor:</strong> Juan Pablo Gallardo Rojas<br>
<strong>Universidad:</strong> Universidad Cooperativa de Colombia</p></body></html><!--EndFragment-->
</body>
</html># Sistema de Gestión Académica (SIGEA)

**Proyecto:** Sistema de Gestión de Estudiantes y Notas  
**Autor:** Juan Pablo Gallardo Rojas  
**Tecnología:** Spring Boot 3.x + MongoDB 6.x + Java 17  
**Universidad:** Universidad Cooperativa de Colombia  
**Fecha:** Noviembre 2025

---

## Tabla de Contenidos

1. [[Requisitos Funcionales](https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#requisitos-funcionales)](#requisitos-funcionales)
2. [[Requisitos No Funcionales](https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#requisitos-no-funcionales)](#requisitos-no-funcionales)
3. [[Historias de Usuario](https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#historias-de-usuario)](#historias-de-usuario)
4. [[Escenarios de Calidad](https://claude.ai/chat/50e9bbc5-57b8-4053-bd58-5540350b5ba1#escenarios-de-calidad)](#escenarios-de-calidad)

---

## Requisitos Funcionales

### Administrador (20 RF)

#### Gestión de Usuarios
- **RF01:** Crear usuarios (Admin, Profesor, Estudiante) asignando nombre, email, username, contraseña temporal y rol
- **RF02:** Editar información de usuarios existentes (nombre, email, estado activo/inactivo)
- **RF03:** Eliminar usuarios del sistema
- **RF04:** Listar todos los usuarios del sistema con filtros por rol

#### Gestión de Materias
- **RF05:** Crear materias especificando código, nombre, créditos y descripción
- **RF06:** Editar información de materias existentes
- **RF07:** Eliminar materias del sistema
- **RF08:** Listar todas las materias disponibles

#### Gestión de Cursos
- **RF09:** Crear cursos asociándolos a una materia, período académico y definiendo cupo máximo
- **RF10:** Editar información de cursos existentes (horarios, cupos, estado)
- **RF11:** Eliminar cursos del sistema
- **RF12:** Listar todos los cursos con filtros por período y materia

#### Asignaciones
- **RF13:** Asignar profesores a cursos específicos
- **RF14:** Remover profesores de cursos
- **RF15:** Asignar estudiantes a cursos manualmente
- **RF16:** Remover estudiantes de cursos

#### Gestión de Períodos Académicos
- **RF17:** Crear períodos académicos definiendo nombre, fecha inicio y fecha fin
- **RF18:** Editar períodos académicos existentes
- **RF19:** Definir configuración de calificaciones del sistema (escala de notas, porcentajes, nota mínima aprobatoria)

#### Reportes
- **RF20:** Ver reportes generales del sistema (cantidad de usuarios, cursos activos, estadísticas)

---

### Profesor (11 RF)

#### Gestión de Notas
- **RF21:** Registrar notas individuales para estudiantes en sus cursos asignados
- **RF22:** Editar notas previamente registradas (dentro del período permitido)
- **RF23:** Agregar observaciones textuales a cada nota registrada
- **RF24:** Ver lista completa de estudiantes inscritos en sus cursos

#### Gestión de Asistencia
- **RF25:** Registrar asistencia de estudiantes por fecha y curso
- **RF26:** Editar registros de asistencia previos
- **RF27:** Ver reporte de asistencia por estudiante y por curso

#### Gestión de Evaluaciones
- **RF28:** Crear evaluaciones especificando tipo (Quiz, Taller, Examen, Proyecto), nombre y fecha
- **RF29:** Editar evaluaciones existentes
- **RF30:** Asignar porcentaje de peso a cada tipo de evaluación en el curso
- **RF31:** Crear contenido del curso (temas, recursos, material de apoyo)

---

### Estudiante (12 RF)

#### Consulta de Notas
- **RF32:** Ver todas sus notas por materia inscrita
- **RF33:** Ver detalle de cada nota incluyendo fecha de registro, tipo de evaluación y observaciones del profesor
- **RF34:** Ver promedio calculado por cada materia
- **RF35:** Ver promedio general de todas las materias
- **RF36:** Ver estado de aprobación por materia (Aprobado/Reprobado)
- **RF37:** Ver clasificación de su promedio (Bajo/Medio/Alto/Excelente)

#### Consulta de Asistencia
- **RF38:** Ver su registro completo de asistencia por curso
- **RF39:** Ver fechas específicas de asistencias e inasistencias

#### Gestión Académica
- **RF40:** Inscribir materias disponibles según oferta del período académico
- **RF41:** Ver horario de clases de todas sus materias inscritas
- **RF42:** Ver contenido de los cursos en los que está inscrito (material, temas)

#### Herramientas de Cálculo
- **RF43:** Calcular nota mínima necesaria en evaluaciones pendientes para aprobar una materia

---

### General (10 RF)

#### Sesión de Usuario
- **RF44:** Iniciar sesión con username/email y contraseña
- **RF45:** Cerrar sesión activa
- **RF46:** Cambiar contraseña desde el perfil personal
- **RF47:** Cambio obligatorio de contraseña temporal en primer inicio de sesión

#### Cálculos Automáticos
- **RF48:** Calcular automáticamente promedio por materia al registrar/modificar notas
- **RF49:** Calcular automáticamente promedio general del estudiante
- **RF50:** Validar que todas las notas estén en el rango 0.0 a 5.0
- **RF51:** Clasificar automáticamente el promedio según rangos definidos (Bajo: 0.0-2.9, Medio: 3.0-3.9, Alto: 4.0-4.5, Excelente: 4.6-5.0)

#### Auditoría
- **RF52:** Registrar en log cada modificación de notas con usuario, fecha/hora, valor anterior y nuevo valor

#### Búsqueda
- **RF53:** Buscar y filtrar estudiantes, profesores, materias y cursos

---

## Requisitos No Funcionales

### Total: 12 RNF Obligatorios

---

### Seguridad (4 RNF)

**RNF01 - Control de Acceso por Roles (RBAC)**  
El sistema debe implementar autorización basada en roles. Solo el administrador puede crear usuarios. Los profesores únicamente pueden modificar notas de sus cursos asignados. Los estudiantes solo pueden consultar su propia información académica.

**Medida:** Pruebas de autorización exitosas para cada rol intentando acceder a recursos no permitidos

---

**RNF02 - Seguridad de Contraseñas**  
Las contraseñas deben cumplir con una política de seguridad: mínimo ocho caracteres, incluir al menos una letra mayúscula, una letra minúscula y un número.

**Medida:** Validación funcional en el proceso de creación y cambio de contraseñas

---

**RNF03 - Privacidad de Notas**  
Los datos de calificaciones son confidenciales y solo pueden ser accedidos por el estudiante propietario de esas notas, el profesor asignado al curso correspondiente y los administradores del sistema.

**Medida:** Pruebas de control de acceso verificando que roles no autorizados reciban error 403 Forbidden

---

**RNF04 - Auditoría de Modificaciones**  
El sistema debe mantener un registro de auditoría para cada modificación de notas. Este registro debe incluir el usuario que realizó la modificación, la fecha y hora exacta, el valor anterior de la nota y el nuevo valor asignado.

**Medida:** Colección de auditoría en MongoDB con documentos timestamped verificables

---

### Desempeño / Rendimiento (2 RNF)

**RNF05 - Tiempo de Respuesta - Consultas Simples**  
Las operaciones de consulta simples como visualización de notas propias o listado de cursos deben completarse en menos de dos segundos bajo condiciones normales de operación.

**Medida:** Pruebas con Postman o JMeter midiendo tiempo de respuesta promedio de al menos diez peticiones

---

**RNF06 - Carga de Listas**  
La carga y visualización de listas que contengan hasta cien registros, como lista de estudiantes de un curso o lista de materias disponibles, debe completarse en un tiempo máximo de tres segundos.

**Medida:** Pruebas de carga con conjuntos de datos de cien registros reales

---

### Disponibilidad (1 RNF)

**RNF07 - Disponibilidad del Sistema**  
El sistema debe mantener una disponibilidad del noventa y nueve punto nueve por ciento, operando de manera continua las veinticuatro horas del día los siete días de la semana. Esta disponibilidad es necesaria porque los estudiantes pueden tener entregas o consultas de notas fuera del horario académico tradicional.

**Medida:** Monitoreo de uptime durante el período de pruebas del proyecto, con registro de caídas del sistema si las hubiera

---

### Escalabilidad (2 RNF)

**RNF08 - Capacidad de Usuarios**  
El sistema debe ser capaz de manejar hasta doscientos usuarios registrados en la base de datos sin presentar degradación notable en el rendimiento de las operaciones habituales.

**Medida:** Pruebas de carga con una base de datos poblada con doscientos usuarios simulados

---

**RNF09 - Diseño en Capas**  
El código debe organizarse siguiendo una arquitectura en capas claramente definida: Capa de Presentación con controllers REST, Capa de Lógica de Negocio con services, Capa de Acceso a Datos con repositories, y Capa de Modelo con documents. Esta separación facilita el mantenimiento y la extensibilidad futura del sistema.

**Medida:** Revisión de la estructura del proyecto verificando la correcta separación de responsabilidades

---

### Integridad de Datos (3 RNF)

**RNF10 - Validación de Datos**  
Todas las entradas de datos provenientes de los usuarios deben ser validadas antes de persistirse en MongoDB. Las validaciones incluyen el rango de notas entre cero punto cero y cinco punto cero, formatos válidos de correo electrónico, y longitudes apropiadas de campos de texto.

**Medida:** Pruebas con datos inválidos verificando que el sistema los rechace apropiadamente

---

**RNF11 - Consistencia de Datos**  
Las operaciones críticas que modifican múltiples documentos relacionados, como la inscripción de un estudiante a un curso que debe actualizar tanto el documento del estudiante como el del curso, deben garantizar consistencia mediante transacciones o validaciones adecuadas.

**Medida:** Pruebas de casos límite verificando que los datos permanezcan consistentes

---

**RNF12 - Respaldo de Datos**  
Los datos almacenados en MongoDB deben ser respaldables mediante herramientas estándar como mongodump, garantizando que la información académica pueda recuperarse en caso de pérdida accidental.

**Medida:** Documentación del procedimiento de respaldo y prueba exitosa de restauración desde un backup

---

### Resumen de RNF por Atributo de Calidad

| Atributo de Calidad | Cantidad | RNF |
|---------------------|----------|-----|
| Seguridad | 4 | RNF01-RNF04 |
| Desempeño/Rendimiento | 2 | RNF05-RNF06 |
| Disponibilidad | 1 | RNF07 |
| Escalabilidad | 2 | RNF08-RNF09 |
| Integridad de Datos | 3 | RNF10-RNF12 |
| **TOTAL** | **12** | |

---

## Historias de Usuario

### Total: 53 Historias de Usuario

---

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

## Resumen del Proyecto

### Requisitos Totales
- **Requisitos Funcionales:** 53 RF
- **Requisitos No Funcionales:** 12 RNF
- **Historias de Usuario:** 53 HU
- **Escenarios de Calidad:** 12 EC

### Stack Tecnológico
- **Backend:** Spring Boot 3.x + Java 17
- **Base de Datos:** MongoDB 6.x

### Arquitectura
- **Patrón:** Arquitectura en Capas (4 capas)
  - Capa de Presentación (Controllers REST)
  - Capa de Lógica de Negocio (Services)
  - Capa de Acceso a Datos (Repositories)
  - Capa de Modelo (Documents/Entities)

---

**Última actualización:** Noviembre 2025  
**Autor:** Juan Pablo Gallardo Rojas  
**Universidad:** Universidad Cooperativa de Colombia