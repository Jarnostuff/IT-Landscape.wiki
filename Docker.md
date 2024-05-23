# Docker Wiki

Welkom bij de Docker Wiki! Deze pagina biedt een beknopte uitleg over Docker, een krachtige containerplatform voor het ontwikkelen, implementeren en uitvoeren van applicaties.

## Wat is docker?

Docker is een platform voor het ontwikkelen, implementeren en uitvoeren van applicaties in containers. Containers zijn lichtgewicht, draagbare en zelfstandige uitvoerbare omgevingen die alle benodigde software en bibliotheken bevatten om een applicatie te laten werken, inclusief code, runtime, systeemgereedschappen en systeembibliotheken.

## Waarom Docker gebruiken?

* **Eenvoudige implementatie**: Docker maakt het gemakkelijk om applicaties te implementeren op verschillende omgevingen zonder dat je je zorgen hoeft te maken over compatibiliteitsproblemen.
* **Snelle ontwikkeling**: Docker vereenvoudigt de ontwikkelingsworkflow door ontwikkelaars in staat te stellen omgevingen snel op te zetten en te delen.
* **Schaalbaarheid**: Met Docker kunnen applicaties snel worden geschaald door eenvoudigweg meer containers toe te voegen.
* **Consistentie**: Docker zorgt voor consistentie tussen ontwikkel-, test- en productieomgevingen, waardoor het risico op fouten wordt verminderd.

## Installatie

Je kunt Docker eenvoudig installeren op verschillende platforms, waaronder Linux, macOS en Windows. Raadpleeg de officiële [Docker-documentatie](https://docs.docker.com) voor gedetailleerde installatie-instructies.

### Windows

Volg deze [stappen](https://docs.docker.com/desktop/install/windows-install/) om Docker op Windows te installeren.

### macOS

Volg deze [stappen](https://docs.docker.com/desktop/install/mac-install/) om Docker op macOS te installeren.

### Linux

Volg deze [stappen](https://docs.docker.com/desktop/install/linux-install/) om Docker op Linux te installeren.

## Basisconcepten

* **Images**: Docker-images zijn sjablonen voor containers. Ze bevatten alle benodigde bestanden en configuraties om een applicatie uit te voeren.
* **Containers**: Docker-containers zijn instanties van Docker-images. Ze zijn uitvoerbaar en bevatten de runtime, het bestandssysteem en alle benodigde bibliotheken om een applicatie te laten werken.

### Voorbeeld Dockerfile

Een Dockerfile is een tekstbestand zonder extensie dat instructies bevat om een Docker-image te bouwen. Hieronder vind je een eenvoudig voorbeeld van een Dockerfile:

```Dockerfile
# Gebruik een officiële Ubuntu-image als basis
FROM ubuntu:20.04

# Voer updates uit en installeer pakketten
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    unzip

# Voeg een werkdirectory toe
WORKDIR /app

# Kopieer een script naar de container
COPY script.sh .

# Voer het script uit bij het starten van de container
CMD ["./script.sh"]
```
Je zou kunnen zeggen dat script.sh een bash-script is dat bepaalde taken uitvoert wanneer de Docker-container wordt gestart. Het kan bijvoorbeeld configuratietaken uitvoeren, afhankelijkheden installeren, de applicatie starten of andere nuttige acties uitvoeren om de container voor te bereiden op zijn specifieke doel.

## Uitleg van de instructies in de Dockerfile

* **FROM**: Bepaalt de basisimage die wordt gebruikt. In dit voorbeeld gebruiken we de Ubuntu 20.04-image als basis voor onze container.

```Dockerfile
FROM ubuntu:20.04
```

* **WORKDIR**: Stelt de werkdirectory in waar de bestanden worden geplaatst en de commando's worden uitgevoerd. Hier stellen we /app in als de werkdirectory.

```Dockerfile
WORKDIR /app
```

* **COPY**: Kopieert bestanden van de host naar de image. Hier kopiëren we het script script.sh van de host naar de werkdirectory /app in de image.

```Dockerfile
COPY script.sh .
```

* **RUN**: Voert een commando uit in de container. Hier gebruiken we apt-get om updates uit te voeren en pakketten zoals curl, wget en unzip te installeren.

```Dockerfile
RUN apt-get update && apt-get install -y \
    curl \
    wget \
    unzip
```

## Docker Compose

Docker Compose is een tool voor het definiëren en uitvoeren van multi-container Docker-applicaties. Hieronder vind je een eenvoudig voorbeeld van een docker-compose.yml-bestand voor het opzetten van een omgeving met meerdere services:

```yaml
version: '3'
services:
  web:
    image: nginx
    ports:
      - "8080:80"
  db:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: password
```
Dit voorbeeld bevat een webserver (nginx) en een database (MySQL).

Raadpleeg de [Docker-documentatie](https://docs.docker.com) voor meer informatie over Docker Compose.

## Enkele basis commando's

`docker version` - Toont de versie van Docker Engine die op je systeem is geïnstalleerd.

`docker info` - Geeft uitgebreide informatie over de Docker-installatie, inclusief het aantal containers en images, de configuratie van het Docker-daemon en meer.

`docker pull <image>` - Haalt een Docker-image op van Docker Hub of een ander Docker Registry naar je lokale systeem.

`docker images` - Toont een lijst met alle Docker-images die lokaal op je systeem zijn opgeslagen.

`docker run <image>` - Maakt een nieuwe container op basis van het opgegeven image en start deze.

`docker ps` - Toont een lijst met actieve containers die momenteel worden uitgevoerd.

`docker ps -a` - Toont een lijst met alle containers, inclusief actieve en gestopte containers.

`docker stop <container_id>` - Stopt een actieve container op basis van de opgegeven container-ID.

`docker rm <container_id>` - Verwijdert een gestopte container op basis van de opgegeven container-ID.

`docker rmi <image_id>` - Verwijdert een Docker-image van je lokale systeem op basis van de opgegeven image-ID.

`docker build -t <image_name> .` - Bouwt een Docker-image op basis van een Dockerfile in de huidige directory en geeft het een tag met de opgegeven naam.

`docker-compose up` - Start services op basis van een Docker-compose YAML-bestand in de huidige directory.

## Bouw en run de container

Om de Docker-image te bouwen en de container te runnen, gebruik je de volgende commando's:

```sh
docker build -t ubuntu-app .
docker run --rm ubuntu-app
```
Dit voorbeeld toont hoe je een Dockerfile kunt maken voor het uitvoeren van taken in een Ubuntu-container met behulp van een shell-script.
