Configuracion del proyecto 
- Clonar el repositorio desde GitHub. 
- Abrir el proyecto en Netbeans o cualquier IDEA compatible con Maven. 
- Verificar que Java y Maven estén correctamente configurados. 

Ejecucion del programa 
desde la terminal: 
```bash
java -jar target/ConsultorioV2-1-0-SNAPSHOT.jar 

El proyecto utiliza Maven-shade.plugin para generar un JAR con todas las dependencias incluidas. el proyecto utiliza una carpeta llamada db para almacenar los archivos doctores.txt, pacientes.txt, citas.txt estos archivos están ignorados por Git mediante un archivo .gitignore.
