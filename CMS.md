# Wat is CMS?

CMS staat voor **__Content Management System__**.

CMS is een softwaretoepassing die je helpt om eenvoudig digitale content, zoals tekst, afbeeldingen en video's, te maken, te beheren en te publiceren op een website. Het belangrijkste voordeel van een CMS is dat je geen technische kennis of programmeervaardigheden nodig hebt om een website te bouwen en te onderhouden.

# Hoe werkt een CMS?

1. **Interface**: Een CMS biedt een gebruiksvriendelijke interface, vaak vergelijkbaar met tekstverwerkingsprogramma's zoals Microsoft Word, waarin je content kunt schrijven en opmaken.
2. **Templates**: Het maakt gebruik van sjablonen (templates) om de lay-out en het ontwerp van je website te bepalen, zodat je niet zelf hoeft te coderen.
3. **Beheer**: Het biedt tools om je content te organiseren en te beheren, zoals het toevoegen van nieuwe pagina's, het bijwerken van bestaande content, en het verwijderen van oude informatie.
4. **Publicatie**: Je kunt je content met één klik publiceren, en het CMS zorgt ervoor dat alles op de juiste manier op je website wordt weergegeven.

# Voorbeelden van populaire CMS'en:
* **WordPress**: Het meest gebruikte CMS ter wereld, vooral voor blogs en kleine tot middelgrote websites.
* **Joomla**: Bekend om zijn flexibiliteit en geschiktheid voor complexe websites.
* **Drupal**: Populair bij ontwikkelaars voor het bouwen van op maat gemaakte websites met geavanceerde functionaliteiten.

# Waarom een CMS gebruiken?
* **Gebruiksvriendelijk**: Geen technische kennis vereist.
* **Efficiënt**: Snel en gemakkelijk content toevoegen en beheren.
* **Flexibel**: Veel sjablonen en uitbreidingen beschikbaar om je website aan te passen.
* **Schaalbaar**: Geschikt voor kleine blogs tot grote bedrijfswebsites.

# Stappen om Wordpress server te starten

## Stap 1: Voorbereidingen

### Commando's in PowerShell

```powershell
# Maak een nieuwe map aan genaamd "wordpress-site".
mkdir wordpress-site

# Ga naar de "wordpress-site" map.
cd wordpress-site

# Maak een nieuw bestand aan met de naam "docker-compose.yml".
new-Item -Path . -Name "docker-compose.yml" -ItemType "File"
```
## Stap 2: Het docker-compose.yml bestand bewerken

Open het docker-compose.yml bestand met een teksteditor naar keuze (bijv. Notepad, VSCode) en voeg de volgende inhoud toe:

```yml
version: '3.1'

services:

  wordpress:
    image: wordpress:latest
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress-data:/var/www/html

  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_ROOT_PASSWORD: rootpassword
    volumes:
      - db-data:/var/lib/mysql

volumes:
  wordpress-data:
  db-data:
```
## Stap 3: Docker Compose uitvoeren

Ga terug naar PowerShell en voer de volgende commando's uit om Docker Compose te starten en de containers te draaien:

```Powershell
# Start de Docker containers in de achtergrond.
docker-compose up -d

# Controleer of de containers correct draaien.
docker ps
```

## Stap 4: Toegang tot je WordPress site

Open je webbrowser en ga naar http://localhost:8080. Je zou de WordPress installatieschermen moeten zien.

## Stap 5: Een CV-pagina maken in WordPress

1. **Inloggen op het WordPress Admin Dashboard**: Ga naar http://localhost:8080/wp-admin en log in met je gebruikersnaam en wachtwoord.

2. **Nieuwe pagina aanmaken**: Ga naar Pagina's > Nieuwe pagina.

3. **Titel toevoegen**: Geef je pagina een titel, bijvoorbeeld "Mijn CV".

4. **Inhoud toevoegen**: Voeg de informatie van je cv toe aan de nieuwe pagina.

5. **Pagina publiceren**: Klik op de knop Publiceren aan de rechterkant en bevestig.

## Wordpress