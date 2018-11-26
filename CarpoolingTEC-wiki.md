### Proyecto III - CarpoolingTEC

#### Historias de Usuario

1. Yo como estudiante quiero registrarme en la aplicación por medio del perfil de Facebook. (US#1).
2. Yo como estudiante quiero que la aplicación lea el código de barras para registrar mi número de carnet. (US#2)
3. Yo como estudiante quiero seleccionar la ubicación de mi residencia en el mapa. (US#3)
4. Yo como estudiante quiero ingresar a la aplicación para habilitar el servicio de carpooling. (US#4)
5. Yo como estudiante quiero ver el tiempo de espera restante y el desplazamiento en tiempo real del conductor en el mapa. (US#5)
6. Yo como estudiante quiero que al finalizar cada viaje pueda calificar al conductor. (US#6)
7. Yo como estudiante quiero ver la calificación promedio que he recibido de los conductores. (US#7)
8. Yo como estudiante quiero que la aplicación me notifique cuando un conductor me ha agregado como amigo. (US#8)
9. Yo como estudiante quiero ver una lista de conductores amigos y la puntuación promedio de cada uno. (US#9)
10. Yo como conductor quiero registrarme en la aplicación por medio del perfil de LinkedIn.  (US#10)
11. Yo como conductor quiero que la aplicación lea el código de barras para registrar mi número de carnet. (US#11)
12. Yo como conductor quiero seleccionar la ubicación de mi residencia en el mapa. (US#12) 
13. Yo como conductor quiero agregar amigos por medio del lector de código de barras, para poder pasar por ellos. (US#13)
14. Yo como conductor quiero ver la ruta que debo seguir en el mapa y ver en tiempo real el desplazamiento del vehículo. (US#14)
15. Yo como conductor quiero indicar la cantidad de espacios disponibles que llevo para escoger la modalidad del viaje. (US#15)
16. Yo como conductor quiero ver el tiempo estimado para llegar al recinto de la universidad. (US#16)
17. Yo como conductor quiero que al finalizar cada viaje pueda calificar a los estudiantes. (US#17)
18. Yo como conductor quiero ver la calificación promedio que he recibido de los estudiantes. (US#18)
19. Yo como conductor quiero ver una lista de estudiantes amigos y la puntuación promedio de cada uno. (US#19)

------

#### Features

1. Registro por facebook (US#1)
2. Leer código de barras del carnet de estudiante (US#2)
3. Seleccionar ubicación de residencia del estudiante (US#3)
4. Habilitar servicio de carpooling (US#4)
5. Mostrar tiempo de espera restante (US#5)
6. Mostrar desplazamiento del conductor en tiempo real al estudiante(US#5)
7. Calificar al conductor (US#6)
8. Mostrar calificación promedio del estudiante (US#7)
9. Notificar al estudiante cuando ha sido añadido como amigo (US#8)
10. Mostrar lista de conductores amigos (US#9)
11. Registro por LinkedIn (US#10)
12. Leer código de barras del carnet del conductor (US#11)
13. Seleccionar ubicación de residencia del conductor (US#12)
14. Agregar amigos (US#13)
15. Mostrar ruta en el mapa (US#14)
16. Mostrar desplazamiento en tiempo real al conductor (US#14)
17. Recibir cantidad de espacios disponibles en el vehículo (US#15)
18. Recibir modalidad de viaje escogida por el conductor (US#15)
19. Mostrar tiempo estimado de llegada a la universidad (US#16)
20. Calificar a los estudiantes (US#17)
21. Mostrar calificación promedio del conductor (US#18)
22. Mostrar lista de estudiantes amigos (US#19)

------

#### Descomposición en tareas

US#1

- Buscar e implementar una biblioteca que pueda verificar con la base de datos de Facebook, la cuenta de un usuario y que la aplicación le permita registrarse de esta forma .
- Establecer que un requisito antes de poder acceder a las funcionalidades de la aplicación  sea registrarse, esto involucra el espacio en blanco para escribir la cuenta y el botón de “Sign in”.

US#2

- Buscar e implementar biblioteca que permita que desde la aplicación se pueda leer código de barras.
- Registrar la información obtenida a partir del código de barras, en el servidor de XML.

US#3

- Habilitar la opción de que los puntos establecidos en mapa puedan saber si son presionados
- Cuando los puntos se han presionados en el mapa, que registre el punto como lugar de residencia del estudiante.

US#4

- Definir un modo, en el que solo se pueda acceder a la información que ha sido almacenada, como calificación de amigos , calificación del estudiante y el top 5 de choferes con más viajes
- Otro modo, en que que se indique que se requiere el servicio de carpooling.
- En el modo de solicitud de Carpooling, se debe poder seleccionar si se el estudiante quiere ser recogido por cualquier estudiante o uno que esté en su lista de amigos. 

US#5

- Mostrar el tiempo de espera restante para que llegue el conductor en la pantalla.
- Mostrar el desplazamiento en tiempo real del conductor en el mapa.

US#6

- Dar la opción de finalizar el viaje al estudiante.
- Habilitar y mostrar la opción de calificar al conductor con puntuaciones de 1-5, donde 5 es el mayor grado de satisfacción.

US#7

- Calcular la calificación promedio que ha recibido el estudiante por parte de los conductores con los que ha realizado viajes.
- Mostrar al estudiante la calificación promedio que tiene.

US#8

- Incluir un panel de notificaciones en la aplicación.
- Notificar al estudiante cuando un conductor lo agrega como amigo.

US#9

- Crear una lista de conductores que han sido agregados como amigos.
- Mostrar la lista de choferes amigos y la calificación de cada uno.

US#10

- Buscar e implementar una biblioteca que pueda verificar con la base de datos de LinkedIn, la cuenta de un usuario y que la aplicación le permita registrarse de esta forma.
- Establecer que un requisito antes de poder acceder a las funcionalidades de la aplicación  sea registrarse, esto involucra el espacio en blanco para escribir la cuenta y el botón de “Sign in”.

US#11

- Buscar biblioteca que permita que desde la aplicación se pueda leer código de barras.
- Registrar la información obtenida a partir del código de barras, en el servidor de XML.

US#12

- Habilitar la opción de que los puntos establecidos en mapa puedan saber si son presionados
- Cuando los puntos se han presionados en el mapa, que registre el punto como lugar de residencia del conductor.

US#13

- Buscar biblioteca que permita que desde la aplicación se pueda leer código de barras.
- Registrar la información obtenida a partir del código de barras, en el servidor de XML en el apartado de amigos.

US#14

- Escoger un algoritmo de establecer la ruta más corta e implementarlo para que analice los datos generados en el grafo y que muestre la elección de ruta.
- Animar que el carro se mueva cada ciertos segundos en el tiempo.

US#15

- Solicitar al conductor que indique la cantidad de espacios disponibles que lleva para asignar la modalidad de viaje.
- Dar la opción de que el estudiante escoja la modalidad de viaje (sin desvíos o viaje de amigos).
- Viaje sin desvíos: buscar en la ruta de viaje, los estudiantes a los cuales pueda recoger sin alterar la ruta previamente establecida.
- Viaje de amigos: Permitir que el estudiante seleccione los amigos de su lista previamente definida, a los cuales desea pasar recogiendo.

US#16

- Calcular el tiempo estimado de llegada al estudiante, tomando en cuenta el peso de los grafos
- Mostar gráficamente que decrece el tiempo estimado de llegada cada vez que se llega a un punto dentro de la ruta.

US#17

- Dar la opción de finalizar el viaje al conductor.
- Habilitar y mostrar la opción de calificar al estudiante con puntuaciones de 1-5, donde 5 es el mayor grado de satisfacción.

US#18

- Calcular la calificación promedio que ha recibido el estudiante por parte de los conductores con los que ha realizado viajes.
- Mostrar al estudiante la calificación promedio que tiene.

US#19

- Crear una lista de estudiantes que han sido agregados como amigos.
- Mostrar la lista de estudiantes amigos y la calificación de cada uno.

------

#### Diagrama de clases

![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/classDiagram.PNG)

**Figura 1. Diagrama de clases**

------

#### Diagrama de componentes
![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/componentDiagram.PNG)

**Figura 2. Diagrama de componentes**
------

#### Diagrama de secuencia
![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/DS1.PNG)

**Figura 3. Diagrama de Secuencia US#1**

![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/DS2.PNG)

**Figura 4. Diagrama de Secuencia US#2**

![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/DS13.PNG)

**Figura 5. Diagrama de Secuencia US#13**

![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/DS14.PNG)

**Figura 6. Diagrama de Secuencia US#14**
------

#### Diagrama de arquitectura

![](https://github.com/yen31b/ProyectoIII_CarpoolingTEC/blob/master/Diagramas/arquitectura.PNG)

**Figura 7. Diagrama de arquitectura**
------

#### Descripción de las estructuras de datos desarrolladas
ArrayList:

Se utilizó para poder acceder y guardar  datos de manera rápida tales como las posiciones en pixeles del eje x y eje y de la imágenes del carro que se desplaza así como la ruta escogida como la más corta. También se utlizó para enlazar mediante un algoritmo los vértices del grafo, que cada vértice es un string, por ende se creó arraylist de strings.

Matriz:

Se utilizó las matriz para colocar de forma gráfica los diferentes puntos que conforman los vértices de cada grafo, mediante una fórmula que toma en cuenta la fila o columna, y asigna un tamaño que ocupa en fila y columna en la pantalla del celular, esto se hace se forma aleatoria para que cada vez que se inicie la app genere un mapa nuevo. 

Grafos:

Se utlizó los grafos para varias funciones, primero almacenar los supuestos lugares del mapa en el grafo, así como rutas entre cada lugar, es importante recalcar que se implementó un grafo pesado dirigido, es decir, cada una de las aristas de este grafo tiene un peso asignado de manera aleatoria. Además basado en estos pesos, se utilizó el algoritmo de Dijkstra para obtener la ruta más corta, entre un punto de origen y el TEC. 

------

#### Descripción de los algoritmos desarrollados
changePos():

Este algoritmo se encarga de mover la imagen del carro  por cada ubicación que forma parte de la ruta más corta de un punto al TEC, la ruta más corta obtenida a partir del algoritmo Dijkstra, gracias a la librería esta se puede obtener en formato de una lista, entonces separamos en posiciones en X y en Y, entonces movemos la imagen del carro con un for hasta que llegue a la primera posición de la lista, y con un for continúa a las siguiente. 

createGraph():

En este algorimo se crea dos listas leyendo una fila y la siguiente fila de esta manera se crean aristas entre cada dato de esas listas, asignando un peso entre cada vértice de forma aleatoria.


------

#### Bitácora

#### 

| Actividad                                                | Fecha      |
| -------------------------------------------------------- | ---------- |
| Historias de usuario                                     | 2/11/2018  |
| Historias de usuario, descomposición en tareas, features | 3/11/2018  |
| Wiki                                                     | 10/11/2018 |
| Creación de issues                                       | 10/11/2018 |
| Creación de project management                           | 10/11/2018 |
| Diagrama de clases                                       | 11/11/2018 |
| Diagrama de secuencia, componentes, arquitectura         | 15/11/2018 |
| Cambios a la wiki                                        | 25/10/2018 |