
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
