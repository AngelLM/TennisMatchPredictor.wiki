# Escogiendo el algoritmo de aprendizaje
1. [Información sobre el dataset](#información-sobre-el-dataset)
2. [Algoritmos de clasificación supervisada](#algoritmos-de-clasificación-supervisada)
3. [Algoritmo de aprendizaje escogido](#algoritmo-de-aprendizaje-escogido)

## Información sobre el dataset]()
Las características de nuestro set de datos, que hemos ido creando en los pasos [Recopilando los datos](https://github.com/AngelLM/TennisMatchPredictor/wiki/Recopilando-los-datos) y [Analizando los datos](https://github.com/AngelLM/TennisMatchPredictor/wiki/Analizando-los-datos), son las siguientes:
* _**Nº de ejemplos totales (m)**_: 101070
* _**Propiedades o features (x)**_: 16
* _**Objetivo o target (y)**_: Gana A / Gana B

Como para todo partido de ejemplo tenemos su resultado, utilizaremos un algoritmo de aprendizaje **supervisado**.

El resultado solamente puede tomar dos valores: o bien "Gana A" o "Gana B". O lo que es lo mismo: "Gana A" o "No gana A" ("1" o "0"). Por lo tanto estamos ante un problema de **clasificación binaria**.

Por lo tanto, para construir el modelo, utilizaremos un **algoritmo de clasificación supervisada**.

## Algoritmos de clasificación supervisada
Existen varios algoritmos de clasificación supervidada (y a cada día que pasa aparecen nuevos algoritmos). De todos ellos he hecho una pequeña selección de los más comunes (y de los que se algo al respecto, claro):
* _**Regresión Logística**_: Sencillo de implementar, rápido de entrenar y altamente interpretable. Su precisión suele ser menor que otros algoritmos.
* _**Arboles de decisión**_: Fácil de entender, pero a mi gusto, dificil de implementar para este problema.
* _**Redes Neuronales**_: Está de moda, su precisión suele ser buena. No es muy interpretable (no sabremos bien cómo ha llegado al resultado).
* _**Máquinas de Vector Soporte**_: Funciona bastante bien si las clases están bien separadas. Entrenarlo puede llevar mucho tiempo si el dataset es grande.


## Algoritmo de aprendizaje escogido
A la vista de lo anterior, he decidido utilizar en primer lugar la **Regresión Logística**. 

Si los resultados que obtenga no me parecen lo suficientemente buenos, probaré a utilizar **Redes Neuronales**. 

Si aún con esas no obtengo buenos resultados, trataré de utilizar algún otro algoritmo de clasificación supervisada.



