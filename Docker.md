# Docker Wiki

Welkom bij de Docker Wiki! Hier vind je een beknopte uitleg over Docker, een krachtig containerplatform voor het ontwikkelen, implementeren en uitvoeren van applicaties.

## Wat is docker?

Docker is een platform voor het ontwikkelen, implementeren en uitvoeren van applicaties in containers. Containers zijn lichtgewicht, draagbare en zelfstandige uitvoerbare omgevingen die alle benodigde software en bibliotheken bevatten om een applicatie te laten werken, inclusief code, runtime, systeemgereedschappen en systeembibliotheken.

## Waarom Docker gebruiken?

* **Eenvoudige implementatie**: Docker maakt het gemakkelijk om applicaties te implementeren op verschillende omgevingen zonder dat je je zorgen hoeft te maken over compatibiliteitsproblemen.
* **Snelle ontwikkeling**: Docker vereenvoudigt de ontwikkelingsworkflow door ontwikkelaars in staat te stellen omgevingen snel op te zetten en te delen.
* **Schaalbaarheid**: Met Docker kunnen applicaties snel worden geschaald door eenvoudigweg meer containers toe te voegen.
* **Consistentie**: Docker zorgt voor consistentie tussen ontwikkel-, test- en productieomgevingen, waardoor het risico op fouten wordt verminderd.

## Installatie

Je kunt Docker eenvoudig installeren op verschillende platforms, waaronder Linux, macOS en Windows. Raadpleeg de officiële [Docker-documentatie](https://docs.docker.com) voor gedetailleerde installatie-instructies.

## Basisconcepten

* **Images**: Docker-images zijn sjablonen voor containers. Ze bevatten alle benodigde bestanden en configuraties om een applicatie uit te voeren.
* **Containers**: Docker-containers zijn instanties van Docker-images. Ze zijn uitvoerbaar en bevatten de runtime, het bestandssysteem en alle benodigde bibliotheken om een applicatie te laten werken.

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