## Uso básico de la interfaz
En las clases de esta semana hemos aprendido a utilizar la herrramienta de diseño 3D FreeCad

![FreeCAD-logo](https://user-images.githubusercontent.com/79047431/195672207-27e2eb4c-6b50-4c66-86fa-9c40cb138411.jpg)

La primera sesión consistió en aprender a navegar por la interfaz y usar las herramientas para hacer geometría constructiva , de manera que podrmos crear sólidos que superpondremos y asi podremos aplicarles operaciones booleanas para hacer una diferencia y así crear agujeros , o sumar varios volumenes para crear geometrías complejas.

Para comenzar apuntaré una lista de atajos que nos serán utiles en un futuro:
- Al seleccionar una parte/objeto y darle a la barra espaciadora podremos ocultar este (para volverlo a ver volveremos a presionar esta tecla seleccionando el objeto desde el menú de objetos
- presionar v + f hace que la vista del proyecto se aleje para ver todos los objetos
- presionar v + s hace que la vista se acerque al objeto seleccionado
- Botón derecho para quitar dejar de usar la herramienta que estamos usando

### RETOS GEOMETRIA CONSTRUCTIVA
#### Reto 1: Vista en mosaico 
Cargamos el ejemplo del domo y hacemos 3 vistas diferentes , una vista frontal, una ortogonal y una planta con el botón de *vista nueva* de la pestaña *ver* y en la pestaña de ventana clickaremos en la opcion de **mosaico**. Con estas opciones podremos ver las tres vistas de un rápido vistazo.
![Captura de pantalla de 2022-10-17 10-27-49](https://user-images.githubusercontent.com/79047431/196128182-44a699ff-e95e-4b45-b674-8100d199915b.png)
#### Reto 3: Pieza de mecano
Crearemos una pieza de mecano con 5 taladros y unas medidas concretas utilizando geometría constructiva.Para ello crearemos un cubo que transformaremos con las medidas adecuadas; a continuación crearemos varios cilindros con el diametro correspondienta al que tendrán los taladros y , tras colocarlos en los sitios indicados haremos una diferencia:
![Captura de pantalla de 2022-10-17 10-44-19](https://user-images.githubusercontent.com/79047431/196132038-cd629f57-0d16-4662-900a-bdfa9c039a98.png)
#### Reto 4: Porta Pendrives
Este retos se parece mucho al anterior, en el que usaremos al geometria constructiva para hacer una pieza porta pendrives de unas medidas concretas. De la misma manera crearemos un varios cubos que combinaremos con diferencias para crear los agujeros necesarios:
![Captura de pantalla de 2022-11-02 23-40-41](https://user-images.githubusercontent.com/79047431/199616054-b32e003f-b82a-4089-8919-a455daff56bd.png)
#### Reto 5: Castillo
![Captura de pantalla de 2022-11-02 23-39-26](https://user-images.githubusercontent.com/79047431/199616103-b8777e47-af0a-401e-a09f-d31b50a3c673.png)
 

## Sketcher
La segunda sesión se centró en aprender a usar el sketcher de Freecad , con el que podremos crear bocetos de figuras , que posteriormente podremos extruir y así crear volumenes con formas más complejas.



La herramientas que más hemos usado son las siguientes:


- Herramienta de línea ![Captura de pantalla de 2022-10-13 20-06-30](https://user-images.githubusercontent.com/79047431/195672938-107453ad-de9e-4cd3-a587-60609be02d06.png) y multilinea ![Captura de pantalla de 2022-10-13 20-06-48](https://user-images.githubusercontent.com/79047431/195672997-0ace93c2-0866-42a5-b551-1ae16a27abc9.png)
- Herramientas de Círculos ![Captura de pantalla de 2022-10-13 20-08-16](https://user-images.githubusercontent.com/79047431/195673271-fe878c66-789f-4835-a7c8-6e2b622028e1.png) y Rectángulos ![Captura de pantalla de 2022-10-13 20-08-23](https://user-images.githubusercontent.com/79047431/195673352-aa7e9515-5f2b-4aaa-b5b8-8184527bdbab.png)
- Restricciones: con estas podremos hacer que las formas que establecemos cumplan ciertas características; algunas de ellas:
   - Restriccion de coincidencia: dos puntos estarán en una misma posición ![Captura de pantalla de 2022-10-13 20-14-19](https://user-images.githubusercontent.com/79047431/195674884-3c0983c5-0139-4df1-8181-200374286b58.png)
   - Restriccion de punto a objeto: ya sea un objeto, arista o eje ![Captura de pantalla de 2022-10-13 20-15-48](https://user-images.githubusercontent.com/79047431/195674966-6885485c-7292-4837-95be-cdeaf4247c78.png)
   - Resttriccion de igualdad: hará que dos elementos tengan el mismo tamaño ![Captura de pantalla de 2022-10-13 20-16-10](https://user-images.githubusercontent.com/79047431/195675022-f0c26dcb-98d2-4f72-b40c-78ae0c684611.png)
   - Restriccion de diámetro: establecer el diámtro de un círculo ![Captura de pantalla de 2022-10-13 20-16-21](https://user-images.githubusercontent.com/79047431/195675089-dd7ba7ee-f393-4d89-b338-615dae668a2d.png)
   - Restriccion de simetría: establecerá una simetría entre 2 ptos y un eje u otro punto ![Captura de pantalla de 2022-10-13 20-16-14](https://user-images.githubusercontent.com/79047431/195675163-4044fd6d-8886-4d67-87d2-205c63a95795.png)
   - Restriccion de tamaño: podremos asignarle un tamaño exacto a un segmento ![Captura de pantalla de 2022-10-13 20-16-18](https://user-images.githubusercontent.com/79047431/195675198-a260ccc8-892d-4c32-9066-0b0d37aea868.png)
   - Restricciones de horizontalidad  ![Captura de pantalla de 2022-10-13 20-16-02](https://user-images.githubusercontent.com/79047431/195675239-6703cbce-3a76-40a8-a1c7-ce9172f17126.png) y verticalidad ![Captura de pantalla de 2022-10-13 20-15-53](https://user-images.githubusercontent.com/79047431/195675286-13c04603-8b65-4da4-94c4-f736aa944432.png)
   - Restriccion de ángulo: obliga a dos ejes a formar un cierto ángulo ![Captura de pantalla de 2022-10-13 20-16-28](https://user-images.githubusercontent.com/79047431/195675323-8aae5032-d434-4480-9904-585d215d1d73.png)

### RETOS CON SKETCHER/CROQUIS
#### Reto1: Moneda de corazón
En este ejercicio haremos un corazón con sketcher gracias a la herramienta de **curvas** y las **restricciones de simetría** que harán que el corazón tenga buen aspecto. Una vez hemos creado este corazón lo extruimos a cierta altura, creamos un cilindro de un grosor algo menor y haremos una diferencia entre ambos , creando un vaciado:

![Captura de pantalla de 2023-01-11 19-13-34](https://user-images.githubusercontent.com/79047431/211892642-623b629b-07e9-4d03-b471-060e6615b88b.png)


#### Reto2: cabeza de robot
Este ejrcicio se paree mucho al anterioir , pero en este caso el croquis que haremos tendrá más de una forma , en esta caso se compone de un rectángulo , dos circulos simulando los ojos y una curva que representa la boca del robot:
![Captura de pantalla de 2023-01-11 19-20-00](https://user-images.githubusercontent.com/79047431/211892994-e15b274d-fb94-402b-9c19-8628f2d9334e.png)

Una vez tenemos el dibujo nos iremos a la pestaña **parts** y extruiremos el sketch:

![Captura de pantalla de 2023-01-11 19-19-00](https://user-images.githubusercontent.com/79047431/211893006-374dba9b-6f06-44aa-bc2c-05d959ce6d07.png)

#### Reto3: Pieza de mecano
Esta pieza es la misma que hicimos en los retos de geometria contructiva , pero ahora con la capizadad de hacer un dibujo con todas las especificaciones nos resultará mucho mas sencillo. Creamos el sketch con las medidas necesarias:
![Captura de pantalla de 2023-01-11 19-25-04](https://user-images.githubusercontent.com/79047431/211893375-0865d492-d3d3-4a22-9255-b765b230a1e2.png)
Finalemnte extruimos la figura en *parts* para crear la figura tridimensional final:
![Captura de pantalla de 2023-01-11 19-25-41](https://user-images.githubusercontent.com/79047431/211893501-15f3025e-262e-4b32-9409-3584aa77b6a6.png)

#### Reto4: Soporte para móvil
Esta pieza sigue el mismo procedimiento que la anterioir , con la única diferencia de que el dibujo lo hemos hecho en el plano XZ en vez de en el XY :
![Captura de pantalla de 2023-01-11 19-30-32](https://user-images.githubusercontent.com/79047431/211893730-160d6ba3-cdae-403f-9029-1271a25e45ed.png)
![Captura de pantalla de 2023-01-11 19-31-18](https://user-images.githubusercontent.com/79047431/211893743-d711ba3c-7d1d-45cd-bf2e-c8ec6c403bef.png)


#### Reto5: Ficha
En este reto se pedía hacer una ficha simple de juego de mesa pero como el ejemplo presentado me parecía demasiado simple decidí hacer un alfil de ajedrez. Para ello he hecho el perfil del alfil con las curvas del croquis en el plano XZ:

![Captura de pantalla de 2023-01-11 19-42-59](https://user-images.githubusercontent.com/79047431/211894099-5052bfc4-868b-4372-9b0c-b32cdbf22291.png)

Para finalmente crear la pieza final usamos la herramienta de extrusión rotacional a lo largo de un eje ![Captura de pantalla de 2023-01-11 19-58-22](https://user-images.githubusercontent.com/79047431/211894257-a09fe245-86e3-483a-a939-f0d8b66f2a4e.png). En este caso he extruido esta pieza a lo largo del eje Z 360º , por lo que el resultado final queda como un alfil de ajedrez:
![Captura de pantalla de 2023-01-11 19-43-39](https://user-images.githubusercontent.com/79047431/211894443-c14aa49e-4531-4e17-8a6a-1a09c12bbec7.png)






