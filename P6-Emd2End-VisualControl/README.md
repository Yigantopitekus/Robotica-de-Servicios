# End2End Visual Control
En este ejercicio se solicita entrenar un modelo para el coche del siguelineas, el trabajo se divide en 2 partes,  el entrenamiento usando un dataset que nos proporciona el enunciado (o uno que generemos nosotros) y el testing.

# Dataset Combined
El ejercicio nos facilita un dataset balanceado para entrenar un modelo, consta de 50K de imagenes separadasen 10 partes, tambien hay un _label.csv_ que es una tabla con los datos clasificados, es decir:

imagen| velocidad lineal | veocidad angular

Se lee la tabla para saber como entrenar al robot respecto a cada imagen.
