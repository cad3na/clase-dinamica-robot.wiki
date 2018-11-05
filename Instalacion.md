Las prácticas de la clase requieren que se tenga instalado el ambiente de desarrollo de Jupyter.

La manera mas fácil de instalarlo es por medio de la distribución para desarrollo cientifico Anaconda, distribuida libremente en la siguiente [página](https://www.anaconda.com/download/) o bien buscando **anaconda python** en Google:

![pantalla1](./screen_google.png)

> Asegurate de descargar la versión de Anaconda que tiene Python 3.4 o 3.5).

![pantalla2](./screen_python_3.png)

# Instalación

1. Descarga el paquete de instalación.
2. Sigue las instrucciones en la pantalla.
3. Disfruta!

Para la instalación de los siguientes paquetes es recomendable actualizar todos los programas instalados por Anaconda, esto se puede hacer con un par de comandos; primero se abre el programa Anaconda prompt, instalado por Anaconda, y despues se teclea el comando ```conda update conda```. Una vez que haya terminado de calcular los cambios (si son necesarios), preguntará si se desean actualizar algunos programas, tan solo hay que teclear Enter para decir que si. Cuando se termine de actualizar ```conda```, se actualiza el resto de los programas por medio del comando ```conda update --all```.

Para instalar ```nodejs```, necesario para algunos de los programas, se ejecuta el comando ```conda install nodejs```.

Para instalar la libreria de control, ejecutar el comando ```pip install control```.

Para instalar la libreria de widgets interactivos, ejecutar el comando ```conda install -c conda-forge ipywidgets``` y una vez que termine, ```jupyter labextension install @jupyter-widgets/jupyterlab-manager```.

Para instalar la libreria de graficación interactiva, ejecutar el comando ```conda install -c conda-forge ipympl``` y una vez que termina, ```jupyter labextension install jupyter-matplotlib```.

# Uso del software

Para abrir el ambiente de desarrollo Jupyter Lab, es necesario abrir el programa Anaconda prompt y teclear el comando ```jupyter lab```.
