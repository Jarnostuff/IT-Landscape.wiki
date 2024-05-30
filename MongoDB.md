# Wat is MongoDB?

MongoDB is een open-source NoSQL-database die wordt gebruikt voor het opslaan van grote hoeveelheden gegevens in een flexibele, schaalbare manier. In tegenstelling tot traditionele relationele databases, zoals MySQL of PostgreSQL, slaat MongoDB gegevens op in documenten met een JSON-achtig formaat, genaamd BSON (Binary JSON). Dit maakt het zeer geschikt voor het omgaan met ongestructureerde of semi-gestructureerde gegevens.

## Voordelen van MongoDB

* **Flexibiliteit**: Omdat MongoDB schema-loos is, kan het gemakkelijk omgaan met veranderende gegevensstructuren zonder dat er migraties nodig zijn.
* **Schaalbaarheid**: MongoDB is ontworpen om horizontaal te schalen, wat betekent dat het gemakkelijk kan groeien door meer servers toe te voegen.
* **Hoge prestaties**: Door zijn ontwerp kan MongoDB zeer snelle lees- en schrijfprestaties leveren, zelfs bij grote hoeveelheden gegevens.
* **Geavanceerde functies**: MongoDB biedt veel geavanceerde functies zoals ad-hoc queries, indexing, en aggregatie-frameworks die krachtige data-analyse en manipulatie mogelijk maken.

## Gebruiksscenario's

MongoDB wordt vaak gebruikt in scenario's waar traditionele relationele databases tekortschieten, zoals:

* **Big Data**: Voor het opslaan en verwerken van grote hoeveelheden ongestructureerde of semi-gestructureerde gegevens.
* **Real-Time Analyses**: Voor snelle en flexibele data-analyse toepassingen.
* **Content Management**: Voor systemen die met dynamische en ongestructureerde content omgaan, zoals content management systemen (CMS).
* **Internet of Things (IoT)**: Voor het beheren van de grote hoeveelheden data die worden gegenereerd door IoT-apparaten.

# Stappen om een MongoDB-database op te zetten met Docker Compose

## 1. Maak een nieuwe directory voor je MongoDB project
Open PowerShell en voer de volgende commando's uit:

```powershell
# Maak een nieuwe directory aan voor je MongoDB project
mkdir mongodb-project

# Ga naar de nieuwe directory
cd mongodb-project
```

## 2. Maak een nieuw Docker Compose bestand
Maak een nieuw bestand genaamd docker-compose.yml:

```powershell
# Maak een nieuw bestand aan met de naam "docker-compose.yml"
New-Item -Path . -Name "docker-compose.yml" -ItemType "File"
```

## 3. Voeg de MongoDB configuratie toe aan het Docker Compose bestand
Open het `docker-compose.yml` bestand in een teksteditor (bijvoorbeeld Notepad of VSCode) en voeg de volgende configuratie toe:
```yaml
version: '3.1'

services:
  mongo:
    image: mongo:latest
    container_name: mongodb
    restart: always
    ports:
      - 27017:27017
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

### Deze configuratie doet het volgende:

* Gebruikt de laatste versie van de MongoDB Docker image (`mongo:latest`).
* Start de MongoDB container met de naam `mongodb`.
* Herstart de container automatisch als deze crasht of als Docker opnieuw wordt gestart (`restart: always`).
* Koppelt de interne MongoDB poort 27017 aan de host poort 27017, waardoor MongoDB toegankelijk is op `localhost:27017`.
* Stelt de omgeving variabelen in voor de root gebruiker (`MONGO_INITDB_ROOT_USERNAME` en `MONGO_INITDB_ROOT_PASSWORD`).
* Gebruikt een Docker volume (`mongo-data`) om de databasegegevens persistent op te slaan.

## 4. Start de MongoDB container
Ga terug naar PowerShell en voer de volgende commando's uit om Docker Compose te starten en de MongoDB container te draaien:

```powershell
# Start de Docker containers in de achtergrond
docker-compose up -d

# Controleer of de containers correct draaien
docker ps
```

## 5. Verifieer de MongoDB installatie
Om te verifiëren dat MongoDB correct draait, kun je een MongoDB client gebruiken, zoals `mongo` shell of een GUI-tool zoals MongoDB Compass. Voor de `mongo` shell kun je het volgende commando in PowerShell gebruiken:

```powershell
# Start een interactieve shell sessie binnen de MongoDB container
docker exec -it mongodb mongo -u admin -p password --authenticationDatabase admin
```
Dit opent de Mongo shell, waar je MongoDB commando's kunt uitvoeren om de status van je database te controleren.

# Gebruiken in Visual Code

1. Start Visual Code
2. Open de Extensies tab aan de linker kant van het scherm

De knop ziet er zo uit:
***
![Extenties knop in Visual Studio Code](https://github.com/Jarnostuff/IT-Landscape/blob/main/Extensions.png)
***

3. Zoek daarna MongoDB op tussen de extenties die je kan toevoegen.
***
![MongoDB in VS Code](https://github.com/Jarnostuff/IT-Landscape/blob/main/MongoDBInVSCode.png)
***

4. Na het downloaden veschijnt er als alles goed is gegaan een extra icoontje aan de linker kant van het scherm in je Visual Studio Code
***
![MongoDB](https://github.com/Jarnostuff/IT-Landscape/blob/main/MongoDB.png)
***

# Hulpbronnen bij Problemen

Als je problemen ondervindt bij het opstarten van je MongoDB-database met Docker, zijn hier enkele nuttige bronnen:

* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Docker Documentation](https://docs.docker.com)
* [Stack Overflow - MongoDB](https://stackoverflow.com/questions/tagged/mongodb)
* [Stack Overflow - Docker](https://stackoverflow.com/questions/tagged/docker)
***
