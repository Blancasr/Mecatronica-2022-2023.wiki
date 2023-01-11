#ORUGOBOT
Esta sección ilustra alguna parte del trabajo realizado para hacer el trabajo final de esta asignatura. El trabajo consiste en hacer un robot eductaivo desde cero, creando e imprimiendo en 3D las piezas necesarias para conseguirlo. Nuestra idea final tras unas cuantas propuestas fue un robot que consiguiese desplazarse de alguna forma peculiar que no fuesen unas ruedas, por lo que encontramos la idea de crear un robot Oruga, que se moviese como un gusano , generando el movimietno tipico de estos de contracción y estiramiento con ayuda de una serie de servo-motores.

### DISEÑO
En el diseño inicialmente yo me encargué de crear algun modelo de las piezas base. La primera aproximación que hice tenía los servomotores incrustados dentro de la pieza y cada pieza estaba conectada a las aspas del siguiente motor. Este croquis lo hice de forma poco técnica con un programa de dibujo general:
![image](https://user-images.githubusercontent.com/79047431/211902598-16536b73-f3a0-4296-b2eb-061a64f09dd3.png)

El diseño que usamos finalmente fue el segundo que generamos entre todos , dónde el motor estaba en la superficie de la pieza , sujeteda por un enganche cuadrado. Esta solución fue importante ya que con el planteamiento del motor incrustado los cables habrian tenido que meterse por algun orifio especial y la complejidad de las piezas habria sido innecesaria. Este diseño final lo hice con InkScape con las medidas reales de los motores para así poder generar posteriormente la pieza tridimensional en FreeCad:
![boceto_base](https://user-images.githubusercontent.com/79047431/211903195-ce946b81-1ee1-4833-9158-fc1d4bdea1c4.svg)
![boceto_agarre](https://user-images.githubusercontent.com/79047431/211903570-09a0c9f6-6fc8-4c86-8cea-bb42e2b41a92.svg)

Este boceto entonces fue el que usamos para generar las figuras en 3D:
![pieza_final_front](https://user-images.githubusercontent.com/79047431/211903525-63dc1b41-a8b5-4b1c-8854-95b27320ee89.png)

Una vez habíamos imprimido unas cuantas de estas piezas y probamos el código vimos que había varios elementos que no habíamos tenido en cuenta: priemro vimos que al ser la base semicircular perdíamos estabilidad hacia los lados del robot, por lo que tuvimos que encontrar una solución para no necesitar de imprimir de nuevo todas las piezas. Para solucionar esta inestabilidad pegamos a la base varios palillos de forma transversal a la colocacion de las piezas y así conseguimos que el robot no se balancease hacia los lados:
![pegatinas_antideslizantes](https://user-images.githubusercontent.com/79047431/211904110-0c581a65-261b-4fba-96f1-4c10a8e1b966.JPG)
Además de proporcionarnos la estabilidad que necesitábamos varias personas posterioirmente nos comentaron que los palillos daban el aspecto de una oruga con los pelillos que tienen al rededor del cuerpo , por lo que además conseguimos que nuestra solución resultase atractiva.

Otro problema que nos encontramos fue que en el diseño que hice inicialmente no tuve en cuenta el radio de giro de las piezas en funcion del largo de la pieza de conexión entre eslabones. Esto generaba que en ciertos angulos relativos entre piezas las bases se chocasen entre ellas. Para solucionar esto simplemente modificamos los angulos de inicio y final de movimiento para que nunca llegasen a chocar.

Tras ver estos dos problemas fundamentales decidí hacer una pieza directamente en 3D que siguiese el mismo concepto pero arreglase estas dificultades. Para ello la base en vez de semicircular es cilíndrica y el largo de la pieza de conexión se ha tenido en cuenta para el giro relativo.
![Captura de pantalla de 2023-01-11 21-39-49](https://user-images.githubusercontent.com/79047431/211913223-122072b8-6e67-422a-be6d-8e38a445afcd.png)
![Captura de pantalla de 2023-01-11 21-40-00](https://user-images.githubusercontent.com/79047431/211913238-34bb6ba3-1139-4145-be8a-fd9108ba3f6b.png)


 