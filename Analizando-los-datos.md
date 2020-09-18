# Analizando los datos

1. [Formateando y calculando nuevos parámetros](#formateando-y-calculando-nuevos-par%C3%A1metros)

## Formateando y calculando nuevos parámetros
En el paso de [Recopilación de datos](https://github.com/AngelLM/TennisMatchPredictor/wiki/Recopilando-los-datos) conseguimos obtener una base de datos de más de 175000 partidos con las siguientes cabeceras:
`match_date,winner_name,winner_rank,winner_points,winner_age,winner_hand,loser_name,loser_rank,loser_points,loser_age,loser_hand,surface`

Como dijimos anteriormente en ["¿Qué datos me gustaría obtener?"](https://github.com/AngelLM/TennisMatchPredictor/wiki/Recopilando-los-datos#qu%C3%A9-datos-me-gustar%C3%ADa-obtener) nos faltarían algunos parámetros que tendremos que deducir a partir de los datos disponibles. Estos datos que nos faltan son:
* Racha de victorias de cada jugador
* Racha de derrotas de cada jugador
* Ratio de victorias según las superficie de cada jugador

Así que, para formatear y calcular estos nuevos parámetros he programado [este script](https://github.com/AngelLM/TennisMatchPredictor/blob/master/Database/getNewDatabase.py) en Python. Seguramente haya maneras más óptimas de hacer lo mismo, pero esta es la forma que se me ha ocurrido a mi. A grandes rasgos, este sería el funcionamiento:

1. Abrimos el fichero CSV obtenido en el paso anterior (Recopilando datos) y ordenamos sus filas utilizando el valor de la fecha del partido de forma ascendente.
```python
with open("output.csv",'rt') as input_file:
    reader = csv.reader(input_file)
    headers = next(reader, None)
    rows = sorted((r for r in reader if len(r) > 1), key=lambda r: int(r[0]))
```

2. Creamos unas listas vacías llamadas _**Players**_ (donde almacenaremos los nombres de los distintos jugadores) y _**newrows**_ (que contendrá las nuevas filas de nuestra base de datos).
```python
Players=[]
newrows=[]
```
3. Recorremos todas las lineas del fichero CSV (ordenadas por fecha) utilizando un bucle for. Para cada una de esas líneas añadimos a la lista _**Players**_ el nombre de los jugadores (siempre que no exista ya) y creamos una nueva fila (que almacenaremos en _**newrows**_). En esta nueva fila ordenaremos, formatearemos y añadiremos algunos elementos.
```python
for row in rows:
    if row[1] not in Players:
        Players.append(row[1])
    if row[6] not in Players:
        Players.append(row[6])

    newrows.append([row[0],                         # Match Date                0
                    row[1],                         # Player A Name             1
                    row[6],                         # Player B Name             2
                    1 if row[11]=="Grass" else 0,   # Match Surface: Grass      3
                    1 if row[11]=="Clay" else 0,    # Match Surface: Clay       4
                    1 if row[11]=="Carpet" else 0,  # Match Surface: Carpet     5
                    1 if row[11]=="Hard" else 0,    # Match Surface: Hard       6
                    row[2],                         # Player A Rank             7
                    row[3],                         # Player A Points           8
                    round(float(row[4]),4) if row[4]!="" else "",         # Player A Age              9
                    1 if row[5]=="R" else 0,        # Player A Right-Handed     10
                    1 if row[5]=="L" else 0,        # Player A Left-Handed      11
                    0,                              # Player A Win Streak       12
                    0,                              # Player A Lose Streak      13
                    0,                              # Player A Grass Win Ratio  14
                    0,                              # Player A Clay Win Ratio   15
                    0,                              # Player A Carpet Win Ratio 16
                    0,                              # Player A Hard Win Ratio   17
                    row[7],                         # Player B Rank             18
                    row[8],                         # Player B Points           19
                    round(float(row[9]),4) if row[9]!="" else "",         # Player B Age              20
                    1 if row[10]=="R" else 0,       # Player B Right-Handed     21
                    1 if row[10]=="L" else 0,       # Player B Left-Handed      22
                    0,                              # Player B Win Streak       23
                    0,                              # Player B Lose Streak      24
                    0,                              # Player B Grass Win Ratio  25
                    0,                              # Player B Clay Win Ratio   26
                    0,                              # Player B Carpet Win Ratio 27
                    0,                              # Player B Hard Win Ratio   28
                    1                               # Player A Wins             29
                    ])
```
4. Recorreremos la lista de los jugadores usando un bucle for. Para cada jugador crearemos las variables necesarias para calcular las rachas de victorias y derrotas así como los ratios de victoria según la superficie de juego. Para cada jugador recorremos las filas de _**newrows**_, haciéndo los cálculos y modificaciones pertinentes según si el jugador ha perdido o ganado el partido.
```python
for player in Players:
    winStreak = 0
    loseStreak = 0
    grassMatchesW = 0
    grassMatchesTotal = 0
    clayMatchesW = 0
    clayMatchesTotal = 0
    carpetMatchesW = 0
    carpetMatchesTotal = 0
    hardMatchesW = 0
    hardMatchesTotal = 0

    for row in newrows:
        if row[1] == player or row[2] == player:
            if row[1] == player:                    # Player Won
                row[12] = winStreak
                row[13] = loseStreak
                row[14] = round((grassMatchesW/grassMatchesTotal),4) if grassMatchesTotal>0 else 0
                row[15] = round((clayMatchesW/clayMatchesTotal),4) if clayMatchesTotal>0 else 0
                row[16] = round((carpetMatchesW/carpetMatchesTotal),4) if carpetMatchesTotal>0 else 0
                row[17] = round((hardMatchesW/hardMatchesTotal),4) if hardMatchesTotal>0 else 0

                winStreak += 1
                loseStreak = 0
                if row[3] == 1:
                    grassMatchesW+=1
                    grassMatchesTotal+=1
                if row[4] == 1:
                    clayMatchesW+=1
                    clayMatchesTotal+=1
                if row[5] == 1:
                    carpetMatchesW+=1
                    carpetMatchesTotal+=1
                if row[6] == 1:
                    hardMatchesW+=1
                    hardMatchesTotal+=1

            if row[2] == player:                    # Player Lost
                row[23] = winStreak
                row[24] = loseStreak
                row[25] = round((grassMatchesW/grassMatchesTotal),4) if grassMatchesTotal>0 else 0
                row[26] = round((clayMatchesW/clayMatchesTotal),4) if clayMatchesTotal>0 else 0
                row[27] = round((carpetMatchesW/carpetMatchesTotal),4) if carpetMatchesTotal>0 else 0
                row[28] = round((hardMatchesW/hardMatchesTotal),4) if hardMatchesTotal>0 else 0

                winStreak = 0
                loseStreak += 1
                if row[3] == 1:
                    grassMatchesTotal+=1
                if row[4] == 1:
                    clayMatchesTotal+=1
                if row[5] == 1:
                    carpetMatchesTotal+=1
                if row[6] == 1:
                    hardMatchesTotal+=1
```
5. Por último, creamos un nuevo archivo CSV donde primero escribiremos las nuevas cabeceras y después guardaremos el contenido de la lista _**newrows**_.
```python
with open("mydatabase.csv",'wt') as output_file:
    output_file = csv.writer(output_file, lineterminator='\n')
    output_file.writerow(['Match_Date','Player_A_Name','Player_B_Name','Match_Surface_Grass','Match_Surface_Clay','Match_Surface_Carpet','Match_Surface_Hard','Player_A_Rank','Player_A_Points','Player_A_Age','Player_A_RightHanded','Player_A_LeftHanded','Player_A_Win_Streak','Player_A_Lose_Streak','Player_A_Grass_Win_Ratio','Player_A_Clay_Win_Ratio','Player_A_Carpet_Win_Ratio','Player_A_Hard_Win_Ratio','Player_B_Rank','Player_B_Points','Player_B_Age','Player_B_RightHanded','Player_B_LeftHanded','Player_B_Win_Streak','Player_B_Lose_Streak','Player_B_Grass_Win_Ratio','Player_B_Clay_Win_Ratio','Player_B_Carpet_Win_Ratio','Player_B_Hard_Win_Ratio','Player_A_Wins'])
    output_file.writerows(newrows)
```

De esta forma, he conseguido obtener una base de datos con el formato y los parámetros que necesito para entrenar un sistema de aprendizaje.

**Ejemplo de las últimas 10 filas del archivo mydatabase.csv con las cabeceras**

|Match_Date|Player_A_Name|Player_B_Name|Match_Surface_Grass|Match_Surface_Clay|Match_Surface_Carpet|Match_Surface_Hard|Player_A_Rank|Player_A_Points|Player_A_Age|Player_A_RightHanded|Player_A_LeftHanded|Player_A_Win_Streak|Player_A_Lose_Streak|Player_A_Grass_Win_Ratio|Player_A_Clay_Win_Ratio|Player_A_Carpet_Win_Ratio|Player_A_Hard_Win_Ratio|Player_B_Rank|Player_B_Points|Player_B_Age|Player_B_RightHanded|Player_B_LeftHanded|Player_B_Win_Streak|Player_B_Lose_Streak|Player_B_Grass_Win_Ratio|Player_B_Clay_Win_Ratio|Player_B_Carpet_Win_Ratio|Player_B_Hard_Win_Ratio|Player_A_Wins|
|--------|------------------|------------------|---|---|---|---|---------|--------|----|----|----|--------|--------|--------|--------|--------|--------|---------|--------|----|----|----|--------|--------|--------|--------|--------|--------|----|
|20200306|Stefanos Tsitsipas|Alberto Lim|0|1|0|0|6|4745|21.5551|1|0|4|0|0.5333|0.675|0|0.6328|||20.7912|1|0|0|1|0|0|0|0.4|1|
|20200306|Petros Tsitsipas|Jeson Patrombon|0|1|0|0|1169|6|19.5975|0|0|0|0|0|0|0|0|1421|2|26.9322|1|0|0|2|0|0.6667|0|0.25|1|
|20200306|Stefanos Tsitsipas|Jeson Patrombon|0|1|0|0|6|4745|21.5551|1|0|5|0|0.5333|0.6829|0|0.6328|1421|2|26.9322|1|0|0|3|0|0.5714|0|0.25|1|
|20200306|Petros Tsitsipas|Eric Jr. Olivarez|0|1|0|0|1169|6|19.5975|0|0|1|0|0|1.0|0|0|||21.8727|0|0|0|0|0|0|0|0|1|
|20200306|Kacper Zuk|Ching Lam|0|0|0|1|302|136|21.1116|1|0|0|1|0|0|0|0.5|||20.4956|1|0|0|0|0|0|0|0|1|
|20200306|Jerzy Janowicz|Pak Long Yeung|0|0|0|1|461|68|29.3005|1|0|0|1|0.6154|0.359|0.8333|0.5161|960|11|25.0459|0|0|0|1|0|0|0|0.0|1|
|20200306|Maks Kasnikowski|Wai Yu Kai|0|0|0|1|||16.6571|0|0|0|0|0|0|0|0|||18.9514|0|0|0|1|0|0|0|0.0|1|
|20200306|Hazem Naw|Mehluli Don Ayanda Sibanda|0|0|0|1|||20.167|1|0|0|0|0|0|0|0|813|18|20.3203|1|0|0|2|0|0|0|0.0|1|
|20200306|Benjamin Lock|Amer Naow|0|0|0|1|430|79|26.9952|1|0|1|0|0|0|0|0.75|||25.1663|1|0|0|0|0|0|0|0|1|
|20200306|Benjamin Lock|Hazem Naw|0|0|0|1|430|79|26.9952|1|0|2|0|0|0|0|0.7778|||20.167|1|0|1|0|0|0|0|1.0|1|


