# Diagrama de flujo de la aplicación
Disponible en [este documento](https://utmedu-my.sharepoint.com/:b:/g/personal/al02920419_tecmilenio_mx/EQHrH9CwSBpNutPgZmwKyr8ByO1m30fepeup8dbt1DJuyQ?e=Rq9axk). <br>

# Clases del sistema
1. **Doctores.** Contiene los atributos de identificador único, nombre y especialidad. Los métodos que contiene son los _setters_ (para guardar datos en los atributos de la clase) y _getters_ (para obtener información de los atributos de la clase). <br>
2. **Paciente.** Contiene los atributos de identificador único y nombre. Los métodos que contiene son los _setters_ (para guardar datos en los atributos de la clase) y _getters_ (para obtener información de los atributos de la clase). <br>
3. **Cita.** Contiene los atributos de identificador único, fecha de la cita, hora de la cita, el ID del paciente de la cita, el ID del doctor que lo atenderá y el motivo de esta. Los métodos que contiene son los _setters_ (para guardar datos en los atributos de la clase) y _getters_ (para obtener información de los atributos de la clase). <br>
4. **Main.** Contiene las instrucciones principales para el usuario, tiene un método para mostrar el menú y en el método principal realiza todas las operaciones que solicita el usuario.
5. **Loader.** Contiene métodos para abrir y cerrar los documentos de texto, así como métodos para verificar su existencia y reemplazar los no existentes, además obtiene la información de estos documentos para que estén disponibles en el sistema.