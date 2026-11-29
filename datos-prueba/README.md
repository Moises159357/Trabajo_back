# Datos de prueba

Estos archivos contienen ejemplos estaticos de los campos usados por las entidades y DTOs. No se cargan automaticamente en la aplicacion; copia el contenido que necesites en el body de una peticion.

Los IDs de las relaciones son de ejemplo: deben existir en tu base de datos. Para crear una cita, registra primero el paciente y el oftalmologo. El archivo de historial clinico representa la entidad actual; el proyecto no tiene un endpoint/DTO para registrarlo.

`usuarios.json` es solo una referencia de la entidad: el campo `password` debe contener un hash valido y no hay un endpoint de registro de usuarios en la aplicacion.
