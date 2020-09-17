# Recopilando los datos
1. [Introducción](#introduccion)
2. [¿Qué datos me gustaría obtener?](#qué-datos-me-gustaría-obtener)
3. [Primer intento: Web Scrapping a lo bestia](#primer-intento-web-scrapping-a-lo-bestia)
4. [Segundo intento: Web Scrapping menos bestia](#segundo-intento-web-scrapping-menos-bestia)
5. [Tercer intento: Un golpe de suerte](#tercer-intento-un-golpe-de-suerte)

## Introducción
Para generar un modelo de aprendizaje automático, lo primordial es tener una base de datos con la que entrenarlo. Sin esta base de datos no puedo empezar a trabajar, por lo que el primer paso será obtenerla.

En estos tiempos, en internet puedes encontrar bases de datos de casi cualquier cosa, aunque la mayoría de veces no esté presentada tal y como la necesitas.
Sería ideal poder descargar un archivo de datos .csv con todos los parámetros que necesitas para entrenar al modelo, todos bien formateados y listos para utilizar. Pero no nos engañemos, rara vez nos vamos a encontrar con eso (y mucho menos de manera gratuita).

La gran mayoría de veces, nos vamos a encontrar con páginas web de acceso gratuito que publican los datos, pero que no dan la opción de descargarlos. En este caso podríamos liarnos a copiar manualmente los datos que considerásemos de utilidad (gastando un tiempo valiosísimo en una tarea repetitiva).
Para evitar esta tarea monótona, podemos automatizarla utilizando web-scraping.

Web Scrapping es una técnica que se utiliza para extraer información de páginas web utilizando un programa que simula la navegación web. Usando esta técnica, podremos extraer todos los datos que queramos de una página web, para después crear nuestra propia base de datos.

Existen muchas páginas web que ofrecen de manera gratuita los registros y estadísticas de los partidos de tenis (así como de otros deportes, bolsa, etc). De entre todas las que he encontrado, me he decidido por [Ultimate Tennis Statistics](https://www.ultimatetennisstatistics.com/) que ofrece públicamente los registros de partidos de tenis disputados desde 1968. 

Concretamente, esta página ofrece la posibilidad de descargar las bases de datos de cada jugador en formato .csv, pero en principio vamos a suponer que esta opción no existiese y así poder abordar el tema del Web Scrapping.

## ¿Qué datos me gustaría obtener?

Como ya he dicho, mis conocimientos sobre el tenis son más bien escasos, pero leyendo un poco sobre el tema, hay una serie de datos que creo que son más útiles que otros y son los que, en principio, quiero utilizar para entrenar el modelo (siempre que pueda obtenerlos)
Estos serían, para cada jugador:
* Posición en el ranking
* ELO
* Ratio de victorias en cada superficie
* Racha de victorias
* Racha de derrotas
* Edad
* Mano con la que juega
No todos los datos se podrán obtener de manera directa, por lo que una vez obtenido nuestro set de datos, habrá que procesarlo y calcular los que nos falten.

## Primer intento: Web Scrapping a lo bestia
La idea sería navegar de manera automática por todos los perfiles de los jugadores disponibles en la web, recogiendo de todos ellos los datos de los partidos disputados.

Para ello, [he programado un pequeño script en Python](https://github.com/AngelLM/TennisMatchPredictor/blob/master/WebScrapping/getData.py) que, utilizando Selenium, emula la navegación por la página web. No voy a detenerme a explicar mucho el código, pero a grandes rasgos, este es su funcionamiento:

1. Creo un bucle for, para recorrer una variable “id”
```python
for id in range(1,11094):
```
2. Para cada “id” visito la página “"https://www.ultimatetennisstatistics.com/playerProfile?playerId=" + id “
```python
    profile = webdriver.FirefoxProfile()
    profile.set_preference('permissions.default.image', 2)
    driver = webdriver.Firefox(profile)
    url = "https://www.ultimatetennisstatistics.com/playerProfile?playerId=" + str(id)
    driver.get(url)
```
3. El script interacciona con la página para que me muestre la pestaña “Matches”, muestre todos los partidos en una sola tabla y aplique los filtros necesarios.
```python
    driver.find_element_by_id("matchesPill").click()
    EC.presence_of_element_located((By.CLASS_NAME, "infos"))
    EC.text_to_be_present_in_element((By.CLASS_NAME, "infos"), "Showing")
    playerMatches = driver.find_element_by_class_name("infos").get_attribute("innerText").split()[5]
    if playerMatches == "0":
      continue
    driver.find_elements_by_class_name("dropdown-toggle")[12].click()
    driver.find_elements_by_class_name("dropdown-item-button")[3].click()

    filterMenuButton = driver.find_elements_by_class_name("dropdown-toggle")[13]
    filterMenuButton.click()
    filters = filterMenuButton.find_element_by_xpath("./..").find_element_by_class_name("dropdown-menu").find_elements_by_tag_name("li")
    filtersValues = [True, True, True, False, True, True, False, True, False, False, False, False, False]

    for i in range(12):
        if (filtersValues[i]==True and not(filters[i].find_element_by_tag_name("input").get_attribute("checked")=="true")) or (filtersValues[i]==False and filters[i].find_element_by_tag_name("input").get_attribute("checked")=="true"):
            filters[i].click()
```
4. Se localiza el nombre del jugador, la tabla de los partidos y las filas de esta tabla.
```python
    playerName = driver.find_element_by_tag_name("h3").get_attribute("innerText")[:-1]
    matchesTable = driver.find_element_by_id("matchesTable").find_element_by_tag_name("tbody")
    matches = matchesTable.find_elements_by_tag_name("tr")
```
5. Para cada fila de la tabla se recogen los datos del partido y se escriben en un fichero.
```python
    for match in matches:
        matchDetails = match.find_elements_by_tag_name("td");
        date = matchDetails[0].get_attribute("innerText")
        tournament = matchDetails[1].get_attribute("innerText")
        surface = matchDetails[2].get_attribute("innerText")
        round = matchDetails[3].get_attribute("innerText")

        if len(matchDetails[5].find_elements_by_class_name("rankings-badge"))!=2:                               # Check if there is Rank/Elo info for both players, if there is not, continue with the following match
            continue

        if matchDetails[4].get_attribute("innerText").find("W")>1:
            win = "W"
            rankingsA = (" " + re.sub(r"\([^)]*\)","",matchDetails[5].find_elements_by_class_name("rankings-badge")[0].get_attribute("innerText")) + " ").split("\n")
            rankingsB = (" " + re.sub(r"\([^)]*\)","",matchDetails[5].find_elements_by_class_name("rankings-badge")[1].get_attribute("innerText")) + " ").split("\n")
        else:
            win = "L"
            rankingsA = (" " + re.sub(r"\([^)]*\)","",matchDetails[5].find_elements_by_class_name("rankings-badge")[1].get_attribute("innerText")) + " ").split("\n")
            rankingsB = (" " + re.sub(r"\([^)]*\)","",matchDetails[5].find_elements_by_class_name("rankings-badge")[0].get_attribute("innerText")) + " ").split("\n")

        rankExists = False
        eloExists = False
        for ranking in rankingsA:
            if ranking.find("Rank")!=-1:
                rank=ranking.strip()[5:]
                rankExists = True
            elif ranking.find("Elo")!=-1:
                elo = ranking.strip()[4:]
                eloExists = True
        if rankExists==False:
            rank = "-1"
        if eloExists==False:
            elo = "-1"

        rankExists = False
        eloExists = False
        for ranking in rankingsA:
            if ranking.find("Rank")!=-1:
                oponentRank=ranking.strip()[5:]
                rankExists = True
            elif ranking.find("Elo")!=-1:
                oponentElo=ranking.strip()[4:]
                eloExists = True
        if rankExists==False:
            oponentRank = "-1"
        if eloExists==False:
            oponentElo = "-1"

        oponentName=re.sub(r"\([^)]*\)","",matchDetails[5].find_element_by_tag_name("a").get_attribute("innerText")).strip()

        f.write(date + ", " + tournament + ", " +  surface + ", " + round + ", " + win + ", " + playerName +", " + rank + ", " + elo + ", " +  oponentName + ", " + oponentRank + ", " + oponentElo + "\n")
```
Funcionar, funciona. Pero existen varios problemas:
* El primero y más importante: el tiempo de adquisición. Ejecutando el script en mi ordenador, consigo obtener los datos de 3 partidos/segundo. Si suponemos que existen 10000 jugadores desde 1967 y que cada uno tiene de media 300 partidos jugados, necesitaría cerca de 11,5 días para recabar toda la información. Sin contar con posibles problemas en la ejecución del script. 
* El otro es que pensé que el valor más alto para el “id” de un jugador era 11094, pero más tarde descubrí que el id 45000 también existía. Si añadimos 30000 jugadores más a la lista, nos pondríamos cerca de los 35 días solo en la adquisición de datos. Aunque esto no es del todo cierto, ya que he visto que muchos de los id del 11094 al 45000 no están asociados a jugadores o bien no se tienen los registros de sus partidos.

Sean 10000 o 45000 jugadores, el tiempo de adquisición sigue siendo muy alto, por lo que esta manera de minar datos no me sirve.


## Segundo intento: Web Scrapping menos bestia.
Una vez hemos visto que recopilar los datos que necesitamos llevaría demasiado tiempo (aunque podríamos hacerlo), vamos a intentar hacerlo de otro modo más rápido.

Como comenté en la introducción, esta página web nos da la posibilidad de descargar los resultados de los partidos de cada jugador en formato CSV.

Para ello [he programado otro script](https://github.com/AngelLM/TennisMatchPredictor/blob/master/WebScrapping/getCSV.py), que al igual que el anterior, itera la variable “id” para recorrer todas las páginas de los jugadores y descargar el fichero CSV. La particularidad de este script, es que ejecuta un código en JavaScript para descargar el fichero. Este código, que ahora veremos, es una modificación del código que se ejecuta en la página web cuando pulsas el botón de descarga del CSV.

Este es el funcionamiento:
1. Creo una instancia del webdriver, que nos servirá para navegar de manera automática. Además, establezclo la carpeta de las descargas y lo configuro para que cuando descargue un archivo, no pida confirmación.
```python
profile = webdriver.FirefoxProfile()
profile.set_preference('permissions.default.image', 2)
profile.set_preference("browser.download.folderList",2)
profile.set_preference("browser.download.manager.showWhenStarting",False)
profile.set_preference("browser.download.dir","C:\\Users\\PC\\repos\\TennisMatchPredictor\\WebScrapping\\CSV")
profile.set_preference("browser.helperApps.neverAsk.saveToDisk","text/plain, application/octet-stream, application/binary, text/csv, application/csv, application/excel, text/comma-separated-values, text/xml, application/xml")
driver = webdriver.Firefox(profile)
```
2. Creo un bucle for para recorrer una variable "id":
```python
for id in range(1,11094):
```
3. Para cada "id" visito la página del jugador correspondiente e interacciono con la página para ir a la pestaña "Matches" y visualizar todos los partidos en una sola página.
```python
    url = "https://www.ultimatetennisstatistics.com/playerProfile?playerId=" + str(id)
    driver.get(url)
    driver.find_element_by_id("matchesPill").click()
    EC.presence_of_element_located((By.CLASS_NAME, "infos"))
    EC.text_to_be_present_in_element((By.CLASS_NAME, "infos"), "Showing")
    playerMatches = driver.find_element_by_class_name("infos").get_attribute("innerText").split()[5]
    if playerMatches == "0":
      continue
    driver.find_elements_by_class_name("dropdown-toggle")[12].click()
    driver.find_elements_by_class_name("dropdown-item-button")[3].click()
```
4. Una vez se muestran todos los resultados de los partidos, lanzo el javascript que descargará el CSV y lo guardará con el nombre del jugador.
```python
    playerName = driver.find_element_by_tag_name("h3").get_attribute("innerText")[:-1]              # added [:-1] to remove the extra space at the end of the player's name
    driver.execute_script("downloadCsv(\"matchesTable\", \"" + playerName + ".csv\", [\"^id$\",\"tournamentEventId\",\"winner_id\",\"loser_id\",\"country_code\",\"hasStats\"])")
```
El javascript anterior es una modificación del que podréis encontrar en el atributo "onclick" del botón de descarga en la página:
```html
<button type="button" class="btn btn-default" onclick="downloadCsv(";matchesTable";, ";PlayerMatches.csv";, ["^id$","tournamentEventId","winner_id","loser_id","country_code","hasStats"])" title="Download CSV"><i class="fa fa-file-excel-o"></i></button>
```


**¿El resultado?** Una adquisición de datos mucho más rápida, a una velocidad media de 1 fichero CSV cada 3 segundos. A esa velocidad, descargar los CSV de 10000 jugadores se podía hacer en tan solo 8.3h. En comparación con los 11 días y medio del primer intento es un buen progreso.

**¿El problema?** Tras 1000 y pico CSVs descargados me banearon la IP. Como es lógico no puedes esperar ir a una página web, hacer muchas peticiones y que todo vaya bien. Lo normal en estos casos es que el servidor detecte que andas haciendo algo que consume mucho y decida cortarte el acceso durante un rato para que no bloquees el servicio. Al rato pude volver a entrar en la página y corroborar que, en efecto no había sido imaginaciones mias y terminé baneado otra vez.

¿Qué se puede hacer al respecto? Se podrían utilizar proxies para ir rotando la IP y que no puedan banearte, pero no me parece lo más ético. Yo no he venido a fastidiar a nadie su página web y si el sistema considera que estoy abusando, será por algo. Podría limitar el número de peticiones al servidor, para evitar que me eche por pesado, algo así como pedirle 300 CSV a la hora en lugar de 1200. Sería más rápido que el intento anterior, pero aumentaría bastante el tiempo de adquisición. 

Así que creo que hay que buscar otro método.


# Tercer intento: Un golpe de suerte

Ha quedado demostrado con Web Scrapping podríamos llegar a obtener los datos, pero requeriría una cantidad de tiempo considerable. Entonces, vamos a ver si damos con otra solución más ágil de conseguir los datos.

Lo primero que se me ocurrió fue buscar bases de datos ya hechas sobre partidos de tenis en [Kaggle](https://www.kaggle.com/). Kaggle es una comunidad centrada en Data Science, que ofrece cursos y recursos sobre programación, machine learning, etc. Además, en esta comunidad los usuarios comparten bases de datos creadas por ellos de manera gratuita, vamos, ¡un lujo!

Encontré algunas bases de datos interesantes, como [esta](https://www.kaggle.com/gmadevs/atp-matches-dataset) o [esta otra](https://www.kaggle.com/akspikey/atp-world-tour-tennis) pero no terminaron de convencerme por no estar muy actualizadas.

Fue entonces, cuando se terminó el último baneo temporal de IP y pude volver a entrar en la web de Ultimate Tennis Statistics, cuando lo ví: el icono de github en el cabecero de la página. Entré y descubrí que la web es la interfaz gráfica de un proyecto llamado [Tennis Crystal Ball](https://github.com/mcekovic/tennis-crystal-ball) creado por [mcekovic](https://github.com/mcekovic). Lo interesante es que en el Readme hace referencia a un repositorio llamado [tennis_atp](https://github.com/JeffSackmann/tennis_atp) del usuario [JeffSackmann](https://github.com/JeffSackmann), el cual contiene bases de datos anuales con todos los resultados de los partidos de ATP desde 1968 hasta 2020.
Así que, sin creerme aún la suerte que he tenido, me he clonado este repositorio en mi ordenador y he programado [este script](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Database/mergeExistingDatabase.py) en pyhton para extraer de todos los CSV del repositorio los siguientes datos:

* Fecha del partido
* Nombre del ganador
* Ranking del ganador
* Puntos del ganador
* Edad del ganador
* Mano del ganador
* Nombre del perdedor
* Ranking del perdedor
* Puntos del perdedor
* Edad del perdedor
* Mano del perdedor
* Superficie de juego

Los otros parámetros que quería incluir (rachas de victorias/derrotas y ratios de victoria en cada superficie) tendrán que ser calculados utilizando esos datos.

El funcionamiento del script es el siguiente:

0. Para ejecutar este script, es necesario pasarle los argumentos:
* **filePath**: Ruta del primer archivo CSV sin el número y sin la extensión del archivo.
* **firstFileNumber**: Primer número de los archivos CSV.
* **lastFileNumber**: Último número de los archivos CSV.

Como ejemplo y para el caso concreto de los CSV clonados en mi PC, el comando para ejecutar el script sería el siguiente:
```bash
python mergeExistingDatabase.py C:\Users\PC\repos\tennis_atp\atp_matches_ 1968 2020
```



1. Se recogen los argumentos que le pasaremos al script por consola y se almacenan en las variables filePath, firstFileNumber y lastFileNumber.
```python
arguments = sys.argv
filePath = arguments[1]
firstFileNumber = int(arguments[2])
lastFileNumber = int(arguments[3])
```
2. Creamos un archivo CSV que será la base de datos que crearemos a partir de los otros CSV. Lo llamaremos output.
```python
with open('output.csv', mode='w') as output_file:
```
3. Configuramos los parámetros de escritura y escribimos las cabeceras.
```python
output_file = csv.writer(output_file, delimiter=',', quotechar='"', quoting=csv.QUOTE_MINIMAL)
    output_file.writerow(['match_date','winner_name', 'winner_rank', 'winner_points', 'winner_age', 'winner_hand', 'loser_name', 'loser_rank', 'loser_points', 'loser_age', 'loser_hand', 'surface'])
```
4. Creamos un bucle que iterará la variable i desde el valor firstFileNumber hasta el lastFileNumber (incluido).
```python
    for i in range(firstFileNumber, lastFileNumber+1):
```
5. Para cada valor de i, construiremos la ruta completa del CSV, lo abriremos y configuraremos los parámetros de lectura. 
```python
filename = filePath + str(i) + ".csv"
        with open(filename) as input_file:
            csv_reader = csv.reader(input_file, delimiter=',')
```
6. Para cada fila del CSV (saltando la primera), escribiremos en nuestro fichero output los valores que nos interesan.
```python
firstRow = True
            for row in csv_reader:
                if firstRow:
                    firstRow=False
                    continue
                output_file.writerow([row[5], row[10], row[45], row[46], row[14], row[11], row[18], row[47], row[48], row[22], row[19], row[2]])
```

Haciéndolo de esta forma, he conseguido obtener los datos que quería en un tiempo muy muy reducido. Soy consciente de que no siempre se tiene la suerte de contar con una base de datos tan completa, pero por eso he querido dejar documentado cómo se haría en ese caso.

Ahora que ya hemos recopilado los datos, toca analizarlos y adecuarlos al sistema de aprendizaje que después implementaremos.