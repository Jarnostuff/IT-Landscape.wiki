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

# Hulpbronnen bij Problemen

Als je problemen ondervindt bij het opstarten van je MongoDB-database met Docker, zijn hier enkele nuttige bronnen:

* [MongoDB Documentation](https://www.mongodb.com/docs/)
* [Docker Documentation](https://docs.docker.com)
* [Stack Overflow - MongoDB](https://stackoverflow.com/questions/tagged/mongodb)
* [Stack Overflow - Docker](https://stackoverflow.com/questions/tagged/docker)