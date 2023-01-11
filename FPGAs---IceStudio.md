# Diseño digital FPGAs - IceStudio
En las sesiones de diseño digital con IceStudio aprenderemos a programar una FPGA (Alhambra II) con la ayuda del programa ICeStudio, que es una herramienta libre con la que podremos aprender cómo crear circuitos para programar comportamientos puramente con hardware.

Las **FPGAs** son placas que nos permiten crear ciertas conexiones dentro de las mismas para generar circuitos internos y así comportameintos sin escribir líneas de código , como estamos acostrumbrados los programadores Software.

En nuestra placa **Alhambra II** disponemos de la FPGA en cuestión, acompañada de puertos de alimentación y conexión hacia el ordenador del que recibirá el programa y varios botones, interruptores y LEDs para probar. Además tenemos una serie de pines digitales y analógicos para poder controlar distintos elementos que no están ya embedidos en la placa.

**IceStudio** es un programa libre que incluye todas las herramientas necesarias para crear estos circuitos.En la primera sesión trataremos de instalar este programa , que podemos encontrar en : https://github.com/FPGAwars/icestudio/wiki. Una vez tenemos instalado el programa deberemos configurar cual es la placa de la que disponemos y descargar e instalar varias colecciones y ejemplos que nos serán utiles en un futuro ( estas están tambien en el link anterior).

### SESION 2
En la segunda sesión aprenderemos el uso básico de las herramietnas y coleccions de IceStudio. Entre estas herramientas podemos encontrar constantes , entradas, salidas, cables, comentarios etc. Un elemento útil respecto a los cables es que cuando tenemos muchos cables enrevesados estos nos nublaran un poco el entendimiento del circuito por lo que podemos usar etiquetas que conecten varias partes del ciruito sin demasiadas lineas en medio. Los comentarios se escriben en Markdown y se pueden desplazar por todo el espacio de trabajo. Las entradas y salidas van en función a nuestra placa y los elementos que hayamos conectado a ella por lo que en las entradas y salidas según la configuración de nuestra alhambra nos aparecerán mas o menos elementos. Además para ver como los 'objetos' de las colecciones funcionan/ están creados internamiente podemos pinchar encima de cada uno de ellos y ver como están configurados; a veces habrá algun trozo de elemento que estará escrito con código sftware como pueden ser los valores de las constantes, pero todo sigue siendo puramente Hardware.

Todos los ejercicios que he podidio realizar están en la pestaña de código dentro de la carpeta IceStudio/domadores_de_bits

### SESION 3
En esta sesión de prácticas hemos visto como crear señales y utilizar el tiempo en nuestros circuitos gracias al reloj del sistema , que nos dotará de la capacidad de establecer pulsos y así frecuencias a las que encender/apagar luces y otros muchas funcionalidades.

Todos los ejercicios que he podidio realizar están en la pestaña de código dentro de la carpeta IceStudio/domadores_de_bits
