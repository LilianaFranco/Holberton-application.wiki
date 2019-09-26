Para modificar la página que se ve pro defecto del servidor web de Apache, seguí los siguientes pasos. 
1. Ir a la carpeta donde Apache guarda los archivos de configuración: cd /etc/apache2/sites-available/000-default.conf
2. Ver el archivo usando el comando "less nombreArchivo". 
3. Dentro del contenido del archivo anterior hay una línea que comienza por DocumentRoot. después de dichas palabras se ve la ruta donde se guarda el archivo de la página por defecto. 
4. Ir a la ruta especificada en el archivo.
5. Usar ls para ver qué hay en la ruta. Al hacerlo se encuentra el archivo index.html.