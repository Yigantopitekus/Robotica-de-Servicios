# End2End Visual Control
En este ejercicio se nos pide entrenar una red neuronal para seguir los circuitos del coche siguelineas en lugar de una solución algoritmica, parara que en funcion de la imagen que vea el coche, el modelo sea capaz de asignar una velocidad lineal y angular adecuadas para la situación actual.

El modelo se va a entrenar por un lado con un dataset proporcionado por el usuario, 
# Dataset Combined
El ejercicio nos facilita un dataset balanceado para entrenar un modelo, consta de 50K de imagenes separadasen 10 partes, tambien hay un _label.csv_ que es una tabla con los datos clasificados, es decir:

imagen| velocidad lineal | veocidad angular

Se lee la tabla para saber como entrenar al robot respecto a cada imagen. El dataset contiene informacion de los 4 circuitos, y al estar balanceado contiene tipos de imagenes  de manera uniforme, es decir, la misma cantidad de cada tipo de imagen: recta,curva suave izquierda,curva brusca derecha etc... 

## Entrenamiento
Para este primer caso vamos a usar la red convolucional PilotNet, con PyTorch, a la red le vamos a mandar la camara del coche y nos tiene que devolver una velocidad lineal y la angular.

### Preparacion de datos
Como el dataset ya viene balanceado tampoco hay que hacer la gran cosa pero si conviene tener cuidado al emplearlo. Para empezar, la entrada de imagenes para PilotNet debe ser  en RGB y en 200x66, que es el tamaño de referencia que indica PilotNet de NVIDIA. 
Por otro lado **v** y **w** se normalizan de 0 a 1 para que ninguna tenga mas peso que la otra, pero es importante deshacerlo al exportar para que el modelo de valores reales

### División de datos
Para poder testear el modelo, usamos un 80% de los datos para entrenar y un 20% de los datos para testear, las muestras se separan "al azar", usando un _random_state_, pero el resultado seria igual si su valor no varía, esto permita que sea reproducible.

### Red Neuronal
Se utiliza PilotNet, una red neuronal convolucional (CNN) desarrollada por NVIDIA para la conducción autónoma mediante aprendizaje End-to-End. La red recibe una imagen de la cámara (RGB, 200x66 píxeles), extrae características visuales mediante capas convolucionales y las procesa mediante capas conectadas para obtener dos salidas: la velocidad lineal (v) y la velocidad angular (w). De esta manera, aprende directamente a relacionar las imágenes del entorno con las acciones de conducción, sin necesidad de detectar explícitamente las líneas del circuito.

En nuestro caso concreto, se añade una capa Dropout con un valor de 0.3 para reducir el sobreajuste. Durante el entrenamiento, desactiva aleatoriamente el 30 % de las activaciones de la capa, evitando que la red dependa demasiado de neuronas concretas para buscar una mejor generalización. Durante la validación y el test no se usa.

Tambien se usa _Early Stopping_ que significa que si durante PATIENT=5 Epoch la red no mejora los resultados de validación, se para el entrenamiento.

### Entrenamiento
La fase de entrenamiento es un bucle donde se pasan lotes de imagenes y el modelo intenta predecir la v y w adecuadas, se comparan con los valores del experto y se calcula el error con una función de pérdiada en función del error, se ajustan los pesos de la red neuronal.

La función de perdida escogida en la MSE (media de errores cuadrados), asífunción es que va a intentar corregir los errores muy grandes mas que los pequeños. Esta parte, como se ha dicho antes, se hace con v y w normalizadas para que ninguna pese mas que la otra.

Se usa el optimiazador Adam, el optimizador decide como cambiar el peso a partir del error. Este en concreto ajusta los pesos por separado. Usa un _learning_rate_ de 0.001, si fuese muy grande intentaria corregir en exceso y si fuese muy bajo le costaria mas aprender (mas lento)

Otra cosa que se ha mencionado tambien, es que al final de cada epoca se mide el error de las imagenes de validacion, si no mejora en 5 epocas seguidas se para.

### Validacion
La validacion se basa en el MSE, MAE y R²

- MSE: Error cuadratico medio
- MAE: Error medio absoluto, cuanto se desvia de media la prediccion, cuanto mas baja mejor
- R²: Proporcion de variación de los datos que el modelo puede predecir, va de 0 a 1, si es 1 lo hace perfecto y si es 0 no es mejor que hacerlo al azar.

### Test
Se usan las mismas metricas que en la validació, pero en lugar de cada Epoch, se realzia una vez usando el dataset de Test
```
v: MSE 0.0249 | MAE 0.0702 | R2 0.9747
w: MSE 0.0103 | MAE 0.0686 | R2 0.9872
```
R² de 0,975 y 0,987 es un resultado sólido. Al ser un dataset balanceado con muchas curvas, w varía mucho más , y con más dispersión el error absoluto crece aunque el modelo sea bueno respecto a los otros datasets. Por eso R² es la métrica justa entre datasets. Que 
### Resultados

https://github.com/user-attachments/assets/cac447e1-274f-41b1-b6ed-1609e6d7a07e

Es un resultado bastante sólido, pero se le puede poner algunas pegas, por ejemplo, en algunas curvas llega a oscilar un poco donde se sale y entra otra vez a la curva repetidamente, o caundo se vuelve a incorporar a la recta[Screencast from 2026-12-16 19-33-24.webm](https://github.com/user-attachments/assets/c53ee3fc-38d6-420a-8525-2523eca8a335)

# Dataset Desbalanceado
El siguiente paso para probar un modelo entrenado es hacer nuestro propio dataset, pero primero vamos a estudiar el comportamiento del modelo usando un dataset sin balancear. Los datos recaudados para este dataset son aproximadamente 31K imagenes de los 3 circuitos, recorrido por defecto y empezando mirando al otro lado. Y se prueba en simple circuit.

## Entrenamiento
Los parametros de entrenamiento de este caso son similares, los cambios estan en la preparacion de los datos, en especial la recopilación.

### Recopilacion de los datos
Para formar el dataset he usado la soulcion de el sigelineas algoritmica, donde cada N=5 iteraciones se guarda la imagen de la calcula junto con los valores generados por el control, esto se registra en un data.csv para mantener los datos ordenados. Es importante no hacerlo en cada iteracion ya que seria malgastar espacio y tiempo porque muchas imagenes serian casi iguales y no aportarian informacion nueva. Para obtener aun mas datos, se recorren los circuitos del derecho y del revés.Al no estar balanceado, debería haber muchas mas imagenes de trazas rectas ya que son las mas comunes en los circuitos, y menos curvas, por lo que el comportamiento del dron podria empeorar.

<img width="1089" height="640" alt="Distribución de clases del dataset original(1)" src="https://github.com/user-attachments/assets/1c0fc1ab-8552-4cdc-832f-50282d217f98" />

Esta es la distribución de clases que se ha encontrado, en este escenario no se aplica.

## Test
Se usan las mismas metricas que en la validación, pero en lugar de cada Epoch, se realzia una vez usando el dataset de Test
```
v: MSE 0.0111 | MAE 0.0431 | R2 0.9873
w: MSE 0.0058 | MAE 0.0350 | R2 0.9361
```
Es cierto que MSE y MAE bajan, pero en buena parte porque el problema es más fácil, más de la mitad de las imágenes son rectas. El dato relevante es R² de w, que baja de 0,987 a 0,936 que significa que hay un 6% de datos mas que el modelo no puede predecir.

## Resultados

https://github.com/user-attachments/assets/2207c48c-5507-44e6-98da-a72f7d67f0d4

# Dataset Balanceado (Undersampling)
Para tratar de seguir mejorando el resultado, vamos a analizar los datos obtenidos del dataset anterior para clasificar las imagenes enn 5 clases en funcion de el valor de **w**:
1. brusco_derecha: w < -0.35
2. suave_derecha:-0.35 ≤ w < -0.05
3. recto:-0.05 ≤ w ≤ 0.05
4. suave_izquierda: 0.05 < w ≤ 0.35
5. brusco_izquierda:  w > 0.35

En total salió lo siguiente:
| Clase | Original | Undersampling |
|---|---:|---:|
| recto | 17.807 | 2.456 |
| suave_izquierda | 4.720 | 2.456 |
| suave_derecha | 4.379 | 2.456 |
| brusco_derecha | 2.566 | 2.456 |
| brusco_izquierda | 2.456 | 2.456 |
| **Total** | **31.928** | **12.280** |

La idea del undersampling es quitar muestras de las clases que mas tienen hasta que se igualen con las que menos tienen, la lógica detras de esto es que si predomina una sola clase sobre el resto, lo mas probable es que haya muchisimas muestras que no aportan informacion nueva ya que son extremadamente similares a otras, lo que puede hacer que el modelo se "acostumbre" a esos casos ya que es de lo que mas hay. Por otro lado hay que tener cuidado porque haciendo esto se podría perder informacion valiosa.

## Test
Se usan las mismas metricas que en la validació, pero en lugar de cada Epoch, se realzia una vez usando el dataset de Test
```
v: MSE 0.0208 | MAE 0.0551 | R2 0.9765
w: MSE 0.0052 | MAE 0.0398 | R2 0.9408
```
Las métricas no dan una mejora clara.Los errores de v empeoran y w queda prácticamente igual.  Al descartar el gran cantidad  de los datos  sobre todo rectas (17.807 → 2.456), que son justo donde la velocidad es más alta y estable, así que v sufre. En w, que es lo que gobierna la dirección, se mantiene el nivel con menos datos.
## Resultados

[Screencast from 2026-12-16 19-33-24.webm](https://github.com/user-attachments/assets/daf4a3da-75aa-42d0-b356-ea7ec26ce2f1)

Se puede ver una mejora en el funcionamiento sobre todo a la hora de tomar las curvas, donde las oscilaciones son menos notables y la reincorporación a la traza recta es mas suave y rapida.


# Dataset Balanceado (Oversampling)

Para este otro tipo de balanceo, vamos a repetir aleatoriamente los datos  de las clases con menos muestras para que tengan la misma cantidad que las clases mas grandes. Lo ideal seria grabar mas muestras de los casos requeridos en lugar de repetirlas, pero por comodidad y sencillez vamos a hacerlo de esta manera. Debería quedar algo así:

| Clase | Original | Oversampling |
|---|---:|---:|
| recto | 17.807 | 17.807 |
| suave_izquierda | 4.720 | 17.807 |
| suave_derecha | 4.379 | 17.807 |
| brusco_derecha | 2.566 | 17.807 |
| brusco_izquierda | 2.456 | 17.807 |
| **Total** | **31.928** | **89035** |

Se genera un dataset muy grande de unas 90k imagenes, aunque es cierto que las repetidas no aportan nueva informacion, aportan mas frecuencia de las clases con menor volumen en el entrenamiento, haciendo que todas tengan la misma relevancia, y evita que una sola clase tome el control del comportamiento del modelo. Otra manera mejor de hacerlo seria modificar las imagenes repetidas con cambios de luz, ruido, etc... para mayor diversidad, pero en Unibotics el escenario es bastante monotono por lo que no tendria un impacto relevante. Si se va ha entrenar al modelo de esta manera hay que tener en mente el overfitting, al haber muchas imagenes repetidas, el modelo puede memorizar ciertas escenas evitando que generalice, para ello usamos el early stopping.


Para el entrenamiento es importante no usar las imagenes repetidas para el test/validacion, por lo que antes de separarlos, se crea el test y la validacion con las imagenes originales no duplicadas.

## Test
Se usan las mismas metricas que en la validació, pero en lugar de cada Epoch, se realzia una vez usando el dataset de Test

```
v: MSE 0.0096 | MAE 0.0419 | R2 0.9847
w: MSE 0.0044 | MAE 0.0365 | R2 0.9506
```

Es el mejor en MSE de v y w y el mejor R² de w hasta ahora. MSE baja  pero el MAE casi no se mueve. Es decir, el error típico no cambia, lo que se reduce son los errores grandes. Además, usar solo imágenes originales en validación evita que el modelo "gane" por memorizar duplicados.

## Resultados

https://github.com/user-attachments/assets/593800f6-9b2e-429d-a84e-d6bb0b097872

# Robustez
En este apartado partimos de el modelo de oversampling, y al dataset le añadimos datos de robustez donde el coche inicia en una posición erronea, ej: orientado hacia fuera, desplazado de la linea etc...Esto permite al modelo que se recupere en caso de que se salga de la línea.

[Screencast from 2026-12-19 19-36-11.webm](https://github.com/user-attachments/assets/2c268282-1fb9-4abb-8ac9-ea4b88cdf975)

Es un resultado funcional, pero aún oscila un poco, esto se debe a que la parte del dataset correspondiente a la recuperacion es muy pequeña, se soluciona fácilmente grabando mas muestras pero por cuestion de tiempo y principalmente problemas de espacio no he podido grabar más.
