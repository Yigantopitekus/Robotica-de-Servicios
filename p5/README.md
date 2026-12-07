[Screencast from 2026-12-07 00-26-04.webm](https://github.com/user-attachments/assets/77b3c1fa-9410-4dda-a6fb-85fa2cbaea5c)
[Screencast from 2026-12-07 00-26-04.webm](https://github.com/user-attachments/assets/9543b168-c52f-4949-a27c-f9fffe3189b7)
# Montecarlo Loc
En esta practica se nos pide diseñar un algoritmo de montecarlo para una aspiradora de gamma alta, que tiene que poder autolocalizarse. Para ello necesitamos modelar un conjunto de particulas, inicalmente aleatorias y simular una medida del laser para cada particula, donde cada particula simula una posible posición del robot **(x,y,yaw)** . Después se compara cada simulación de medición de láser con la medición real del laser, para asignar unos pesos a cada partícula en función del error hallado. Una vez repartidos los pesos, se aplica el algoritmo de la ruleta, donde cuanto mayor peso tenga un particula mas posibilidades hay de que se duplique. "Se gira la ruleta" tantas veces como partículas haya, en la partícula donde caiga, se duplica, y las que no hayan obtenido tiradas se eliminan.
## Registro
PAra poder relacionar las coordenadas del robot con los pixeles del mapa necesitamos 2 funciones para pasarlas de un tipo a otro. Podemos usar las mismas funciones que en la p1 que funcionaban con una matriz de transformación.
## Primer conjunto de particulas aleatorias

### Inicio
Para comenzar con el algoritmo, necesitamos generar un conjunto de particulas generadas al azar alrededor del mapa. Para ello usamos una funcion especifica para esto que usa _np.random.uniform_ para generar los pares de pixeles, que despues se pasan a coordenadas usando las funciones del registro.
Los pares se generan como pixeles, ya que conocemos las dimensiones del mapa (1012x1012), y facilita comprobar si la particula cae en un obstaculo. Tras pasarlo a coordenadas, se le genera tambien un yaw aleatorio, y se les asigna un peso igual a todas las particulas _1/N_. AL añadirlo a la lista, se pasa a coordenadas de gazebo, ya que lo requiere _WUI.showParticles()_. COmo la matriz de conversion no es perfecta, algunas de las particulas generadas aparecen dentro de un obstáculo, cerca del borde, al pasardo a coordenadas de gazebo.

### Perdido
Para detectar si el robot se ha perdido durante la ejecución, se calcula el error de la mejor particula, y si supera cierto umbral se regenera el conjunto de particulas desde 0, tal como se hace en el inicio de la ejecucion. Esto es inprescindible para controlar la localización cuanto las partículas convergen en un lugar incorrecto. Pero también hay que tener en cuenta que si el umbral es muy bajo el robot se perderá muy facilmente con lecturas ruidosas o complicadas.
<img width="891" height="608" alt="image" src="https://github.com/user-attachments/assets/a9b9071c-d9fc-4c7b-ba6d-83090be4e8fb" />

## Movimiento de las partículas y el robot

Necesitamos ser capaces de simular el movimiento de las particulas para que se asemeje al movimento del robot, para ello necesitamos un movimiento controlado.
### Robot
El movimiento del robot es un bump and go sencillo, es decir, avanza, se choca, retrocede un poco y gira. Cada una distancia determinada por un parametro se toma el estado del robot para poder realizar la simulacion del movimiento de particulas y compararlas con el laser real

[Screencast from 2026-12-06 12-20-07.webm](https://github.com/user-attachments/assets/7cc2b0c1-a49d-4cec-a1f6-6733bf6f5352)

### Partículas
Para cada distancia _dt_ + _dalpha_ que gira o recorre el robot, se aplica el mimso movimiento a cada particula del conjunto, tomando como referencia la diferencia entre posiciones consecutivas del robot. Tambien se incluye un ruido gaussiano de media 0, para simular el ruido de los actuadores durante el movimiento, aunque el ruido es pequeño el ruido es independiente para la rotacion y la translación.

## Laser Simulado
Tras simular el movimiento del robot en cada partícula, se proyectan 180 "haces", representando todos los angulos del robot, aunque para mejorar el rendimiento se puede reducir para que se hagan representen menos angulos lo que puede empeorar la precisión. La representación de cada haz es una linea recta dada una orientación a partir de la posición y orientación oiginal de la particula debijada en el mapa conocido, la linea se genera en trozos muy pequeños para poder detectar paredes aunque sean finas, la distancia del laser simulado termina al toparse con un obstáculo o al llegar al máximo del laser.

## Asignar Pesos
Para asignar los pesos, se tiene que comparar para cada partícula, la simulación del laser generada con la medicion real, se comparan las distancias de cada laser (simulado vs real) en los angulos correspondientes.El peso final de cada partícula se calcula  a partir de el error medio de todos los láseres, de tal manera que cuanto mayor error medio tenga, menor peso tendrá.

## Remuestreo
### Algoritmo de la ruleta
Para seleccionar las particulas que se duplican y las que se eliminan, se usa el algoritmo de la ruleta. Tras haber asignado los pesos, se crea un array ordenado con los pesos de cada particula. Y para seleccionar una partícula se genera un numero aleatorio con _np.random.rand(n)_ (genera n numeros aleatorios de 0 a 1), cada numero representa un giro de la ruleta. Para cada numero generado se busca en el array a que partícula pertenece, esto es buscar en que rango de valores se encuentra, cuanto mayor sea el peso, mayor es el rango de la particula.

Para que esto funcione es importante que tanto los valores generados como los valores de los pesos no sumen mas de 1, por lo que se necesita normalizar los pesos.

### Remuestreo de partículas
Tras obtener los resultados de la ruleta podemos  empezar el remuestreo. Cada partícula tiene un numero X de resultados donde la ruleta cae en ella, esa partícula se duplica X veces, y se le aplica un rido gaussiano de media 0 tanto a la orientacion como a la posicion. Si no se simulase el ruido, todas las particulas acabarian convergiendo en la misma partículacomo se puede ver en este ejemplo.

[Screencast from 2026-12-06 19-26-08.webm](https://github.com/user-attachments/assets/4b9f3360-f1f1-4ab8-aa7b-10a8d84dd923)

Siguiendo esta lógica para el resto de partículas, el resultado  es que , por probabilidad, tras algunas iteraciones, las particulas con menores peso deberían desaparecer y las  partículas convergen en una nube donde estaría el robot. En algunos casos la posicion del robot convergia en una posicion erronea y tardaba mucho en darse por perdido, por lo que añadí una opión que forzaba a que un porcentaje pequeño de las partículas del conjunto fuese aleatorio, para aumentar la posibilidad de que las partículas se movilizaran a otra posible posicióm

Con:

[Screencast from 2026-12-06 20-02-54.webm](https://github.com/user-attachments/assets/28f75a46-96a5-4539-b751-65ac704e733c)

Sin:

[Screencast from 2026-12-07 00-26-04.webm](https://github.com/user-attachments/assets/0ede7a1d-ed04-4c0b-8489-b94294ddb304)

## Estimacion de la posición del robot
Es necesario seleccionar una posible posición donde representar al robot, para ello hay que elegir la posición mas posible entre las particulas  del conjunto. En mi caso, la posicion del robot es la media de la nube de puntos respecto de la mejor hipotesis. Se descartan las partículas mas lejanas y/o con angulos mas erroneos (EJ: el 10% de las particulas mas equivocadas), y se calcula una media de las particulas mas cercanas a la partícula con mayor peso.

## Parametros
Para comprobar la robustez y el comportamiento del programa, podemos cambiar los valores de algunos parametros clave para probar varios casos.

1. N_PARTICULAS: volumen del conjunto
2. N_haces: angulos del laser que se simulan y comparan
3. SIG_ROT,SIG_TRANS: ruido del modelo de movimiento
4. JITTER_POS,JITTER_YAW: ruido en el remuestreo
5. DIST_ACTUALIZACION, ANG_ACTUALIZACION: intervalo de iteracion
6. UMBRAL_PERDIDO: umbral para declarar el robot como perdido

# Caso 1: Compromiso entre Haces y Particulas
Evidentemente cuanto mayor sean los valores, mas informacion se obtiene y el algoritmo deeria ser mejor, sin embargo, tambien aumenta el coste computacional y hace que vaya muy lento. Por otro lado si se piden my poco, el algoritmo sera muy rapido pero poco preciso.

## Muchas particulas y muhcos haces (500,180)
[Screencast from 2026-12-07 00-51-21.webm](https://github.com/user-attachments/assets/9abdf2f5-164d-4845-9e26-28f76fb667a6)
## Pocas particulas y pocos haces (50,30)

[Screencast from 2026-12-07 00-53-44.webm](https://github.com/user-attachments/assets/4f6612ed-2ebc-4b81-b7ae-4227d9b6ad5a)
## Equilibrado (100,50)

[Screencast from 2026-12-07 00-52-43.webm](https://github.com/user-attachments/assets/34e0f929-a1e6-4958-a058-d52b5aacbc31)

# Caso 2: Distancia y angulo de actualizacion
En este caso hay que tener en cuenta que cuanto menos se tarde en obtener nuevas particulas, ejor funcionara el algoritmo y mas a tiempo real será pero ocurre lo mismo que con el caso anterior. Cuanto menor sea la distancia/angulo de actualizacion, mas computo se requiere  hacer y sería necesario equilibrar el numero de particulas y haces de acuerdo al objetivo.

Además si las medidas son demasiado seguidas, las medidas van a ser muy parecidas entre iteraciones, lo que puede provocar problemas.

## Distancia y angulo altos (0.4m, 0.2 rad)
[Screencast from 2026-12-07 01-01-32.webm](https://github.com/user-attachments/assets/eb525a43-4e0b-47f9-b3ac-be67d352125d)

## Distancia y angulo bajos (0.01m, 0.005rad)-particulas y haces (100,50)

[Screencast from 2026-12-07 00-53-44.webm](https://github.com/user-attachments/assets/4f6612ed-2ebc-4b81-b7ae-4227d9b6ad5a)

En este caso las medidas se dan en un intervalo demasiado pequeño
## Distancia y angulo bajos (0.01m, 0.005rad)-particulas y haces (500,90)
[Screencast from 2026-12-07 01-05-41.webm](https://github.com/user-attachments/assets/c8352282-79e7-4d96-ab19-f61df7d8dc7d)
En este caso no se da a basto para calcular.
## Caso mas equilibrado (0.1m, 0.08rad)- (250,90)
[Screencast from 2026-12-07 01-10-17.webm](https://github.com/user-attachments/assets/72065692-59ce-4ff8-ab09-2cf60f744541)

# Caso 3: Velocidades
La velocidad que lleve el robot tambien es muy importante, si va muy lento no importa tanto porque mi programa itera en funcion de la distancia recorrida, pero si va muy rapido, pero por eso mismo, si se va muy rapido, se debe iterar con mas frecuencia y por ende hacer los calculos mas rapido.

## Velocidad alta (misma configuracion que caso 2 equilibrado)
[Screencast from 2026-12-07 01-16-00.webm](https://github.com/user-attachments/assets/93a558fe-7138-40ba-895f-91a83c0170f5)

## Velocidad alta (Menos particulas y haces)

[Screencast from 2026-12-07 01-18-10.webm](https://github.com/user-attachments/assets/3474fc2b-e89b-414b-9912-8c9a6e278c46)
En este caso, el algoritmo le sigue el ritmo al robot, pero a costa de precision (caso exagerado)

# Ejemplo final funcional
[Screencast from 2026-12-07 01-21-41.webm](https://github.com/user-attachments/assets/68782d77-4f59-46dc-bbf5-11dcdbaf198f)

