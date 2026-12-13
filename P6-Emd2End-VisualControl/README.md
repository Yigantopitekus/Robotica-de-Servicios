# End2End Visual Control
En este ejercicio se nos pide entrenar una red neuronal para seguir los circuitos del coche siguelineas en lugar de una solución algoritmica, parara que en funcion de la imagen que vea el coche, el modelo sea capaz de asignar una velocidad lineal y angular adecuadas para la situación actual.

El modelo se va a entrenar por un lado con un dataset proporcionado por el usuario, 
# Dataset Combined
El ejercicio nos facilita un dataset balanceado para entrenar un modelo, consta de 50K de imagenes separadasen 10 partes, tambien hay un _label.csv_ que es una tabla con los datos clasificados, es decir:

imagen| velocidad lineal | veocidad angular

Se lee la tabla para saber como entrenar al robot respecto a cada imagen. El dataset contiene informacion de los 4 circuitos, y al estar balanceado no contiene tipos de imagenes  de manera uniforme, es decir, la misma cantidad de cada tipo de imagen: recta,curva suave izquierda,curva brusca derecha etc...
