
<hr>
<h2>Requisitos No Funcionales</h2>
<h3>Total: 12 RNF </h3>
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

