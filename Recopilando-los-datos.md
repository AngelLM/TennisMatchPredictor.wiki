# Recopilando los datos
1. [Introducción](#introduccion)
2. [¿Qué datos me gustaría obtener?](#qué-datos-me-gustaría-obtener)
3. [Primer intento: Web-Scrapping a lo bestia](#primer-intento-web-scrapping-a-lo-bestia)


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
