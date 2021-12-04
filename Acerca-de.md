# Acerca de
Este es un sistema para la administración de citas de un consultorio médico. Las funciones con las que cuenta el sistema son las siguientes: <br>
1. **Dar de alta doctores.** Permite registrar doctores del consultorio médico, requiere de los siguientes datos:
> * Nombre completo
> * Especialidad <br>

El sistema generará automáticamente un identificador único que permita relacionarlo en la sección de citas del mismo sistema.
2. **Dar de alta pacientes.** Permite registrar a los pacientes que acudan al consultorio médico, requiere de los siguientes datos:
> * Nombre completo <br>

El sistema generará automáticamente un identificador único que permita relacionarlo en la sección de citas del mismo sistema.
3. **Crear una cita con fecha y hora.** Se podrán crear múltiples citas que se registrarán, requiere de los siguientes datos:
> * Fecha y hora de la cita.
> * Motivo de la cita. <br>

El sistema generará automáticamente un identificador único que permita relacionarlo en el mismo sistema.<br>

El sistema también permitirá a los usuarios relacionar las citas con un médico y un paciente, los cuales deben de estar registrados.

4. El sistema tiene acceso restringido por **usuario y contraseña** lo que permite tener control de acceso.

5. Todos los datos de las citas, doctores y pacientes se almacenan en archivos de texto plano separados por comas (CSV).