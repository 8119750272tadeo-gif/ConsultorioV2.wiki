<img width="704" height="515" alt="Captura de pantalla 2026-01-29 213653" src="https://github.com/user-attachments/assets/d9831447-1f51-4825-aa16-2ebcf2512acc" />

Descripción de clases.
Clase ConsultorioV2: clase principal del sistema, contiene el método main y controla el flujo general del programa. 
Variables principales
-	Listamedicos: almacena los medicos registrados. 
-	Listapacientes: almacena los pacientes registrados. 
-	Listacita: almacena las citas creadas. 
Métodos principales
-	menu(): muestra el menú de opciones.
-	aplicarAccion(int accion): Ejecuta la opción seleccionada.
-	darAltaMedico(): Registra un médico.
-	darAltaPaciente(): Registra un paciente.
-	crearCita(): Registra una cita médica.
-	mostrarMedicos(): Muestra médicos registrados.
-	mostrarPacientes(): Muestra pacientes registrados.
-	mostrarCitas(): Muestra citas registradas.
Clase Medico: representa a un médico. 
Variables: nombre y especialidad. 
Clase Paciente: representa a un paciente.
Variables: nombre y edad. 
Clase Cita: representa una cita médica. 
Variables: medico, paciente, hora y fecha. 
Clase Usuario: se encarga de validar las credenciales que tienen acceso al sistema. 
Variables: Usuario y contraseña.
