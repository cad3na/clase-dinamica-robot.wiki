# Problemas de compatibilidad con las versiones del software

Puede que justo despues de la instalación no tengas la ultima versión de Jupyter, o alguno de los paquetes necesarios, pero esto se resuelve facilmente.

1. Abre la terminal en Mac o Linux o Simbolo de sistema en Windows (recuerda, tecla de Windows, escribe ```cmd```, Enter).
2. Escribe el comando ```conda update conda``` y presiona Enter.
3. Da un Enter adicional cuando te pregunte si quieres actualizar los paquetes necesarios.
4. Escribe el comando ```conda update --all```.
5. Da un Enter adicional cuando te pregunte si quieres actualizar los paquetes necesarios.

Con esto obtendrás las versiones mas actuales disponibles del software.

Tambien es posible que el ejecutable de imagemagick no este disponible para el interprete de python por default, para esto tienes que:

1. Localizar la carpeta de utilidades dentro del repositorio de la clase.
2. Abrir el notebook ```Parche Imagemagick.ipynb```.
3. Ejecutar el notebook completo, en el orden adecuado.

Con esto deberá quedar registrado el lugar de instalación de imagemagick para la librería de graficación matplotlib.