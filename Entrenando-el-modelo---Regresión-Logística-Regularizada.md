# Entrenando el modelo - Regresión Logística Regularizada
1. [Introducción](#introducción)
1. [Regresión Logística Regularizada Estándar](#regresión-logística-regularizada-estándar)
   1. [Regresión Logística Regularizada Estándar: Entrenamiento](#regresión-logística-regularizada-estándar-entrenamiento)
   1. [Regresión Logística Regularizada Estándar: Análisis de resultados](#regresión-logística-regularizada-estándar-análisis-de-resultados)

## Introducción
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

Para el entrenamiento del modelo utilizaré [Octave](https://www.gnu.org/software/octave/), un programa/lenguaje de programación para realizar cálculos numéricos.


## Regresión Logística Regularizada Estándar
He apodado a este apartado "Estándar" porque para este caso no utilizaré ningún otra feature que no sean las 16 que existen en nuestro dataset. 
### Regresión Logística Regularizada Estándar: Entrenamiento

He creado el programa [LogisticRegression.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/LogisticRegression.m) y las funciones:
* [sigmoid.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/sigmoid.m): Devuelve el resultado de la [función sigmoide](https://es.wikipedia.org/wiki/Funci%C3%B3n_sigmoide)
* [costFuncionReg.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/costFunctionReg.m): Devuelve el Coste y el Gradiente para la regresión logística regularizada.
* [predict.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/predict.m): Devuelve la predicción del resultado de un partido utilizando los parámetros θ entrenados.

En caso de querer profundizar en el funcionamiento de las funciones, recomiendo echar un vistazo al código de éstas. En cada una de las funciones, encontraréis comentarios explicando paso a paso lo que hace.

Aunque también está detallado en el código, el funcionamiento del programa [LogisticRegression.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/LogisticRegression.m) es el siguiente:

**1\.** Cargamos nuestra base de datos. Como es un fichero CSV utilizaremos la función _csvread_:
```
data = csvread('../../Database/addapteddatabase.csv');
```

**2\.** Descartamos la primera fila del dataset, ya que es la correspondiente a las cabeceras.
```
data = data(2:end, :);
```

**3\.** Añadimos a todas las filas el término x₀ (bias term) que es 1.
```
data = [ones(size(data,1),1) data];
```

**4\.** Calculamos el número de muestras existente en nuestro dataset.
```
totalSamples =  length(data);
```

**5\.** Creamos el vector _rowList_ que tendrá ordenados de manera aleatoria los índices del 1 a _totalSamples_. Este vector nos servirá para dividir de manera aleatoria el dataset en 3 sets de datos: Training Set, Cross Validation Set y Test Set.
```
rowList = randperm(totalSamples);
```

**6\.** Separamos el dataset: 60% Training Set, 20% Cross Validation Set y 20% Test Set. ¿Por qué hacemos esto? Porque utilizaremos el Training Set para optimizar los valores de los parámetros θ. Usaremos el Cross Validation Set para encontrar el valor del parámetro de regularización (λ) que minimice el error de predicción. Y por último utilizaremos el Test Set para calcular la precisión final del modelo. Utilizando distintos sets de datos para cada una de estas acciones, evitamos el sobreajuste (overfit).
```
dataTrain = data(rowList(1:totalSamples*0.6), :);
dataVal = data(rowList(totalSamples*0.6+1:totalSamples*0.8), :);
dataTest = data(rowList(totalSamples*0.8+1:end), :);
```

**7\.** Creamos las matrices _X_, _Xval_ y _Xtest_, que almacenarán las features de los distintos datasets.
```
X = dataTrain(:, [1:17]);
Xval = dataVal(:, [1:17]);
Xtest = dataTest(:, [1:17]);
```

**8\.** Creamos las matrices _y_, _yval_ y _ytest_, que almacenarán los resultados (labels) de los distintos datasets.
```
y = dataTrain(:, 18);
yval = dataVal(:, 18);
ytest = dataTest(:, 18);
```

**9\.** Inicializamos el vector _initial_theta_ con ceros. Y creamos el objeto _options_ que contendrá los parámetros necesarios para ejecutar más adelante la función _fminunc_.
```
initial_theta = zeros(size(X, 2), 1);
options = optimset('GradObj', 'on', 'MaxIter', 400);
```

**10\.** La variable _iter_ reflejará el número de iteraciones que queramos ejecutar el bucle para encontrar el mejor valor de λ. Las variables _opt_theta_, _J_, _errorval_ y _lambdas_ guardarán los valores de theta, J, errorval y lambda en cada iteración respectivamente. Inicializamos la variable _lambda_ con el valor que nosotros consideremos, por ejemplo 0.001.
```
iter=20;
opt_theta = zeros(size(X, 2), iter);
J = zeros(iter,1);
errorval = zeros(iter,1);
lambdas = zeros(iter,1);
lambda = 0.001;
```

**11\.** Creamos un bucle donde utilizando el Training Set optimizaremos los valores de los parámetros θ en función del parámetro de regularización λ. Después calcularemos el error de predicción utilizando el Cross Validation Set. Por último duplicaremos el valor de _lambda_.
```
for i = 1:iter
    [opt_theta(:,i), J(i), exit_flag] = fminunc(@(t)(costFunctionReg(t, X, y, lambda)), initial_theta, options);
    pval = predict(opt_theta(:,i), Xval);
    errorval(i) = sum((pval-yval).^2)/(2*length(yval));
    lambdas(i) = lambda;
    lambda = lambda * 2;
endfor
```

**12\.** Una vez terminado el bucle, buscamos el valor más bajo en el vector _errorval_ y asignamos a _theta_ el valor de los parámetros θ correspondientes a ese valor más bajo de _errorval_.
```
[minval, iminval] = min(errorval);
theta = opt_theta(:,iminval);
```
Si representamos gráficamente los valores de _errorval_ en función del número de iteraciones, obtenemos un gráfico similar a este:

<img src="https://raw.githubusercontent.com/AngelLM/TennisMatchPredictor/master/Octave/LogisticRegression/CrossValidationError_LogisticRegressionRegularized.jpg" height="400">

En él, se puede observar como en la iteración nº16 la variable _errorval_ alcanza un mínimo. El código anteriormente mencionado, busca este mínimo y busca en qué iteración ha ocurrido para utilizar esos valores de los parámetros θ.

**13\.** Por último utilizamos los valores optimizados de θ y el Test Set para comprobar la precisión de nuestro modelo.
```
ptest = predict(theta, Xtest);
fprintf('Test Accuracy: %f\n', mean(double(ptest == ytest)) * 100);
```

### Regresión Logística Regularizada Estándar: Análisis de resultados
En este caso hemos obtenido una precisión del **66.691402%**. Nada mal para ser el primer intento.

Recordemos que lo que buscábamos desde el principio, eran los valores de los parámetros θ que harían que nuestra función de predicción fuese lo más precisa posible. Veamos cuáles han sido esos valores:
```  
θ₀ = -0.03496322     : Bias
θ₁ = -0.00290798     : Ranking Jugador A
θ₂ = 0.00030133      : Puntos Jugador A
θ₃ = -0.02674494     : Edad Jugador A
θ₄ = 0.01039696      : Diestro Jugador A
θ₅ = 0.03735292      : Zurdo Jugador A
θ₆ = 0.02870782      : Racha Victorias Jugador A
θ₇ = -0.04103969     : Racha Derrotas Jugador A
θ₈ = 1.50143541      : Ratio Victorias Superficie Jugador A
θ₉ = 0.00282096      : Ranking Jugador B
θ₁₀ = -0.00032136    : Puntos Jugador B
θ₁₁ = 0.02843427     : Edad Jugador B
θ₁₂ = -0.06058348    : Diestro Jugador B
θ₁₃ = -0.05983081    : Zurdo Jugador B
θ₁₄ = -0.01568041    : Racha Victorias Jugador B
θ₁₅ = 0.04271144     : Racha Derrotas Jugador B
θ₁₆ = -1.41035826    : Ratio Victorias Superficie Jugador B

z = θ₀+θ₁x₁+θ₂x₂+θ₃x₃+θ₄x₄+θ₅x₅+θ₆x₆+θ₇x₇+θ₈x₈+θ₉x₉+θ₁₀x₁₀+θ₁₁x₁₁+θ₁₂x₁₂+θ₁₃x₁₃+θ₁₄x₁₄+θ₁₅x₁₅+θ₁₆x₁₆+θ₁₇x₁₇
hθ(x) = sigmoid(z)
● Si hθ(x) ≥ 0.5 entonces Jugador A gana (y Jugador B pierde)
● Si hθ(x) < 0.5 entonces Jugador B pierde (y Jugador B gana)
```
<img src="https://ml4a.github.io/images/figures/sigmoid.png">

En el gráfico anterior, podemos observar como la función sigmoide toma valores ≥ 0.5 cuando z>=0 y valores <0.5 cuando z<0.

Por lo tanto, de los valores de los parámetros θ obtenidos podemos sacar las siguientes conclusiones:
1. La probabilidad de que el jugador A gane será mayor cuanto menor sea su número en ranking. Siendo 1 el mejor ranking.
2. La probabilidad de que el jugador A gane será mayor cuantos más puntos tenga.
3. La probabilidad de que el jugador A gane será mayor cuanto menos años tenga el jugador.
4. La probabilidad de que el jugador A gane será mayor si es zurdo que si es diestro.
5. La probabilidad de que el jugador A gane será mayor cuanto mayor sea su racha de victorias.
6. La probabilidad de que el jugador A gane será menor cuanto mayor sea su racha de derrotas.
7. La racha de derrotas penaliza más en la probabilidad de ganar del jugador A que lo que beneficia una racha de victorias.
8. La probabilidad de que el jugador A gane será mayor cuanto mayor sea su ratio de victorias en la superficie de juego.
9. La probabilidad de que el jugador A gane será menor cuanto mayor sea el número en ranking del jugador B. Siendo 1 el mejor ranking.
10. La probabilidad de que el jugador A gane será menor cuantos más puntos tenga el jugador B.
11. La probabilidad de que el jugador A gane será mayor cuanto más años tenga el jugador B.
12. La probabilidad de que el jugador A gane no se ve muy afectada por la mano dominante del jugador B.
13. La probabilidad de que el jugador A gane será menor cuanto mayor sea la racha de victorias del jugador B.
14. La probabilidad de que el jugador A gane será mayor cuanto mayor sea la racha de derrotas del jugador B.
15. La probabilidad de que el jugador A gane será menor cuanto mayor sea el ratio de victorias en la superficie de juego del jugador B.
16. En igualdad de condiciones, el modelo le da la victoria al jugador B.

Algunas de las conclusiones a las que llegamos pueden no ser del todo acertadas (la nº 12 o la nº 16, por ejemplo) pero casi todas ellas tienen mucho sentido. Lo mejor de esto, es que en ningún momento nosotros le hemos indicado si uno de las features debería disminuir o aumentar la probabilidad de victoria, no le hemos dicho en ningún momento como tiene que interpretar cada uno de los valores que le hemos pasado. 

Lo realmente interesante de todo esto es que el modelo ha llegado a estas conclusiones únicamente a través del entrenamiento. Y, pese a que algunas conclusiones a las que ha llegado no son del todo acertadas, ha conseguido una tasa de acierto del **66.691402%**.
