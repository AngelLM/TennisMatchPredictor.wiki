# Entrenando el modelo - Regresión Logística Regularizada

1. [Introducción](#introducción)
1. [Entrenando el modelo](#entrenando-el-modelo)
   1. [Regresión Logística Regularizada Estándar](#regresión-logística-regularizada-estándar)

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


## Entrenando el modelo
Para el entrenamiento del modelo utilizaré [Octave](https://www.gnu.org/software/octave/), un programa/lenguaje de programación para realizar cálculos numéricos.

### Regresión Logística Regularizada Estándar
He apodado a este apartado "Estándar" porque para este caso no utilizaré ningún otra feature que no sean las 16 que existen en nuestro dataset. 

He creado el programa [LogisticRegression.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/LogisticRegression.m) y las funciones:
* [sigmoid.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/sigmoid.m): Devuelve el resultado de la [función sigmoide](https://es.wikipedia.org/wiki/Funci%C3%B3n_sigmoide)
* [costFuncionReg.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/costFunctionReg.m): Devuelve el Coste y el Gradiente para la regresión logística regularizada.
* [predict.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/predict.m): Devuelve la predicción del resultado de un partido utilizando los parámetros θ entrenados.

En caso de querer profundizar en el funcionamiento de las funciones, recomiendo echar un vistazo al código de éstas. En cada una de las funciones, encontraréis comentarios explicando paso a paso lo que hace.

Aunque también está detallado en el código, el funcionamiento del programa [LogisticRegression.m](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Octave/LogisticRegression/LogisticRegression.m) es el siguiente:

1. Cargamos nuestra base de datos. Como es un fichero CSV utilizaremos la función _csvread_:
```
data = csvread('../../Database/addapteddatabase.csv');
```

2. Descartamos la primera fila del dataset, ya que es la correspondiente a las cabeceras.
```
data = data(2:end, :);
```

3. Añadimos a todas las filas el término x₀ (bias term) que es 1.
```
data = [ones(size(data,1),1) data];
```

4. Calculamos el número de muestras existente en nuestro dataset.
```
totalSamples =  length(data);
```

5. Creamos el vector _rowList_ que tendrá ordenados de manera aleatoria los índices del 1 a _totalSamples_. Este vector nos servirá para dividir de manera aleatoria el dataset en 3 sets de datos: Training Set, Cross Validation Set y Test Set.
```
rowList = randperm(totalSamples);
```

6. Separamos el dataset: 60% Training Set, 20% Cross Validation Set y 20% Test Set. ¿Por qué hacemos esto? Porque utilizaremos el Training Set para optimizar los valores de los parámetros θ. Usaremos el Cross Validation Set para encontrar el valor del parámetro de regularización (λ) que minimice el error de predicción. Y por último utilizaremos el Test Set para calcular la precisión final del modelo. Utilizando distintos sets de datos para cada una de estas acciones, evitamos el sobreajuste (overfit).
```
dataTrain = data(rowList(1:totalSamples*0.6), :);
dataVal = data(rowList(totalSamples*0.6+1:totalSamples*0.8), :);
dataTest = data(rowList(totalSamples*0.8+1:end), :);
```

7. Creamos las matrices _X_, _Xval_ y _Xtest_, que almacenarán las features de los distintos datasets.
```
X = dataTrain(:, [1:17]);
Xval = dataVal(:, [1:17]);
Xtest = dataTest(:, [1:17]);
```

8. Creamos las matrices _y_, _yval_ y _ytest_, que almacenarán los resultados (labels) de los distintos datasets.
```
y = dataTrain(:, 18);
yval = dataVal(:, 18);
ytest = dataTest(:, 18);
```

9. Inicializamos el vector _initial_theta_ con ceros. Y creamos el objeto _options_ que contendrá los parámetros necesarios para ejecutar más adelante la función _fminunc_.
```
initial_theta = zeros(size(X, 2), 1);
options = optimset('GradObj', 'on', 'MaxIter', 400);
```

10. La variable _iter_ reflejará el número de iteraciones que queramos ejecutar el bucle para encontrar el mejor valor de λ. Las variables _opt_theta_, _J_, _errorval_ y _lambdas_ guardarán los valores de theta, J, errorval y lambda en cada iteración respectivamente. Inicializamos la variable _lambda_ con el valor que nosotros consideremos, por ejemplo 0.001.
```
iter=20;
opt_theta = zeros(size(X, 2), iter);
J = zeros(iter,1);
errorval = zeros(iter,1);
lambdas = zeros(iter,1);
lambda = 0.001;
```

11. Creamos un bucle donde utilizando el Training Set optimizaremos los valores de los parámetros θ en función del parámetro de regularización λ. Después calcularemos el error de predicción utilizando el Cross Validation Set. Por último duplicaremos el valor de _lambda_.
```
for i = 1:iter
    [opt_theta(:,i), J(i), exit_flag] = fminunc(@(t)(costFunctionReg(t, X, y, lambda)), initial_theta, options);
    pval = predict(opt_theta(:,i), Xval);
    errorval(i) = sum((pval-yval).^2)/(2*length(yval));
    lambdas(i) = lambda;
    lambda = lambda * 2;
endfor
```

12. Una vez terminado el bucle, buscamos el valor más bajo en el vector _errorval_ y asignamos a _theta_ el valor de los parámetros θ correspondientes a ese valor más bajo de _errorval_.
```
[minval, iminval] = min(errorval);
theta = opt_theta(:,iminval);
```
Si representamos gráficamente los valores de _errorval_ en función del número de iteraciones, obtenemos un gráfico similar a este:
<img src="https://raw.githubusercontent.com/AngelLM/TennisMatchPredictor/master/Octave/LogisticRegression/CrossValidationError_LogisticRegressionRegularized.jpg" height="400">

En él, se puede observar como en la iteración nº16 la variable _errorval_ alcanza un mínimo. El código anteriormente mencionado, busca este mínimo y busca en qué iteración ha ocurrido para utilizar esos valores de los parámetros θ.

13. Por último utilizamos los valores optimizados de θ y el Test Set para comprobar la precisión de nuestro modelo.
```
ptest = predict(theta, Xtest);
fprintf('Test Accuracy: %f\n', mean(double(ptest == ytest)) * 100);
```
