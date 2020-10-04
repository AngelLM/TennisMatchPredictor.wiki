#Entrenando el modelo - Regresión Logística Regularizada

1. [Introducción](#introducción)
1. [Entrenando el modelo](#entrenando-el-modelo)
   1. [Regresión Logística Regularizada Estándar](regresión-logística-regularizada-estándar)

##Introducción
La Regresión Logística busca encontrar los mejores valores de los parámetros del sistema (θ) para obtener una función hθ(x) que se ajuste al modelo.

Dicho de otra manera, busca encontrar los valores de θ que hacen que la función hθ(x)=θ₀+θ₁x₁+θ₂x₂+...+θₙxₙ sea capaz de predecir, con la mayor precisión posible, el resultado del partido.

X representa el vector de las features donde:
* x₁ : Ranking Jugador A
* x₂ : Puntos Jugador A
* x₃ : Edad Jugador A
* x₄ : Diestro Jugador A
* ...
* x₁₅ : Racha Derrotas Jugador B
* x₁₆ : Ratio Victorias Superficie Jugador B

Por lo tanto, los parámetros θ no son más que los pesos que tienen cada una de las features a la hora de predecir el resultado de un partido. Una vez que entrenemos el modelo y obtengamos los valores para θ, podremos utilizarlos para predecir el resultado de cualquier partido del cual tengamos los valores de las features (X).


## Entrenando el modelo
Para el entrenamiento del modelo utilizaré [Octave](https://www.gnu.org/software/octave/), un programa/lenguaje de programación para realizar cálculos numéricos.

### Regresión Logística Regularizada Estándar
He apodado a este apartado "Estándar" porque para este caso no utilizaré ningún otra feature que no sean las 16 que existen en nuestro dataset. 

He creado el programa [LogisticRegression.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/LogisticRegression.m) y las funciones:
* [sigmoid.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/sigmoid.m): Devuelve el resultado de la [función sigmoide](https://es.wikipedia.org/wiki/Funci%C3%B3n_sigmoide)
* [costFuncionReg.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/costFunctionReg.m): Devuelve el Coste y el Gradiente para la regresión logística regularizada.
* [predict.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/predict.m): Devuelve la predicción del resultado de un partido utilizando los parámetros θ entrenados.

En caso de querer profundizar en el funcionamiento de las funciones, recomiendo echar un vistazo al código de éstas. En cada una de las funciones, encontraréis comentarios explicando paso a paso lo que hace.

El funcionamiento del programa [LogisticRegression.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/LogisticRegression.m) es el siguiente:



