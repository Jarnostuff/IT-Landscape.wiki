# Wat is CMS?

CMS staat voor **__Content Management System__**.

Content Management System is een softwaretoepassing die je helpt om eenvoudig digitale content, zoals tekst, afbeeldingen en video's, te maken, te beheren en te publiceren op een website. Het belangrijkste voordeel van een CMS is dat je geen technische kennis of programmeervaardigheden nodig hebt om een website te bouwen en te onderhouden.

## Hoe werkt een CMS?

1. **Interface**: Een CMS biedt een gebruiksvriendelijke interface, vaak vergelijkbaar met tekstverwerkingsprogramma's zoals Microsoft Word, waarin je content kunt schrijven en opmaken.
2. **Templates**: Het maakt gebruik van sjablonen (templates) om de lay-out en het ontwerp van je website te bepalen, zodat je niet zelf hoeft te coderen.
3. **Beheer**: Het biedt tools om je content te organiseren en te beheren, zoals het toevoegen van nieuwe pagina's, het bijwerken van bestaande content, en het verwijderen van oude informatie.
4. **Publicatie**: Je kunt je content met één klik publiceren, en het CMS zorgt ervoor dat alles op de juiste manier op je website wordt weergegeven.

## Voorbeelden van populaire CMS'en:

* **WordPress**: Het meest gebruikte CMS ter wereld, vooral voor blogs en kleine tot middelgrote websites.
* **Joomla**: Bekend om zijn flexibiliteit en geschiktheid voor complexe websites.
* **Drupal**: Populair bij ontwikkelaars voor het bouwen van op maat gemaakte websites met geavanceerde functionaliteiten.

## Waarom een CMS gebruiken?

* **Gebruiksvriendelijk**: Geen technische kennis vereist.
* **Efficiënt**: Snel en gemakkelijk content toevoegen en beheren.
* **Flexibel**: Veel sjablonen en uitbreidingen beschikbaar om je website aan te passen.
* **Schaalbaar**: Geschikt voor kleine blogs tot grote bedrijfswebsites.

## Waarom ik WordPress koos?

Ik heb Wordpress gekozen als voorbeeld omdat WordPress een van de meest populaire en veelzijdige Content Management Systemen (CMS) ter wereld is.

## Belangrijke Concepten van WordPress

WordPress is een veelzijdig Content Management System (CMS) dat bekend staat om zijn gebruiksvriendelijkheid, flexibiliteit en krachtige functionaliteiten. Hier zijn enkele van de belangrijkste concepten van WordPress:

### Editors

1. **Gutenberg Editor**

* **Blokken**: Gutenberg, de standaard editor in WordPress, maakt gebruik van een blok-gebaseerde aanpak. Elk onderdeel van de content, zoals een paragraaf, afbeelding, video of knop, wordt als een afzonderlijk blok behandeld. Dit maakt het gemakkelijk om content visueel op te bouwen en aan te passen.
* **Aanpasbaarheid**: Blokken kunnen eenvoudig worden herordend, gestyled en aangepast zonder enige kennis van codering. Er zijn ook veel blok-plugins beschikbaar die extra functionaliteiten toevoegen.

2. **Classic Editor**

* **WYSIWYG Interface**: De Classic Editor biedt een "What You See Is What You Get" interface, vergelijkbaar met tekstverwerkingsprogramma's zoals Microsoft Word. Het is eenvoudig te gebruiken voor het schrijven en opmaken van tekst zonder technische kennis.
* **HTML Weergave**: Voor meer geavanceerde gebruikers biedt de Classic Editor de mogelijkheid om direct in HTML te werken.

### Achterliggende Programmeertaal

1. PHP

* **Server-side Scripting**: WordPress is gebouwd op PHP, een populaire server-side scripting taal die bekend staat om zijn eenvoud en kracht. PHP wordt gebruikt om dynamische webpagina's te genereren en te communiceren met de database.

2. MySQL

* **Databasebeheer**: WordPress maakt gebruik van MySQL, een relationele databasebeheersysteem, om alle gegevens op te slaan, inclusief content, gebruikersinformatie, en instellingen. MySQL is betrouwbaar, snel en efficiënt.

3. HTML, CSS en JavaScript

* **Front-end Technologieën**: De front-end van WordPress-websites wordt opgebouwd met HTML, CSS en JavaScript. HTML structureert de inhoud, CSS zorgt voor de visuele opmaak, en JavaScript voegt interactieve elementen toe.

### Populaire Websites die WordPress Gebruiken
1. The New Yorker

* Een toonaangevend tijdschrift dat zijn website op WordPress draait, waarbij het platform wordt gebruikt om uitgebreide artikelen, multimedia-inhoud en blogs te publiceren.

2. TechCrunch

* Een bekende technologieblog die WordPress gebruikt om dagelijks nieuws en artikelen te publiceren over startups, gadgets, en technologie.

3. BBC America

* De website van BBC America, een populaire televisiezender, draait op WordPress en biedt een breed scala aan content, waaronder tv-gidsen, blogposts, en exclusieve video’s.

4. Sony Music

* Sony Music gebruikt WordPress om de websites van hun artiesten te beheren en te onderhouden, waarbij het platform wordt gebruikt voor nieuws, tourdata, en multimedia-content.

5. Microsoft News

* Microsoft News maakt gebruik van WordPress om hun nieuwsportaal te beheren, waarbij WordPress wordt gebruikt voor het publiceren van nieuwsartikelen, blogs, en updates.

### Samenvatting

WordPress is een krachtig CMS dat gebruik maakt van moderne webtechnologieën zoals PHP, MySQL, HTML, CSS en JavaScript. Het biedt gebruiksvriendelijke editors zoals Gutenberg en de Classic Editor om content eenvoudig te beheren en publiceren. Dankzij zijn flexibiliteit en schaalbaarheid wordt WordPress gebruikt door enkele van de meest populaire websites ter wereld, variërend van nieuwsportalen tot technologieblogs en entertainmentwebsites.

# Stappen om WordPress server te starten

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
# Dit specificeert de versie van het Docker Compose-bestand. Versie 3.1 wordt hier gebruikt, wat enkele features en mogelijkheden van Docker Compose 3.x bevat.
version: '3.1'

# De services sectie definieert de verschillende containers die door Docker Compose zullen worden opgestart. In dit geval zijn er twee services: wordpress en db.
services:

  wordpress:
    # Dit geeft aan welke Docker image gebruikt moet worden voor deze service. Hier wordt de laatste versie van de officiële WordPress image gebruikt.
    image: wordpress:latest
    # Dit zorgt ervoor dat de container automatisch opnieuw wordt opgestart als deze crasht of als Docker opnieuw wordt gestart.
    restart: always
    # Dit map de poort 80 van de container (standaard HTTP-poort) naar poort 8080 van de hostmachine. Je kunt dus de WordPress website bereiken via http://localhost:8080.
    ports:
      - 8080:80
    environment:
      # Geeft aan dat de database host de service db is, die hieronder wordt gedefinieerd.
      WORDPRESS_DB_HOST: db

      # De database gebruikersnaam.
      WORDPRESS_DB_USER: exampleuser

      # Het wachtwoord voor de database gebruiker.
      WORDPRESS_DB_PASSWORD: examplepass

      # De naam van de database die WordPress zal gebruiken.
      WORDPRESS_DB_NAME: exampledb

    # Hiermee wordt een volume gekoppeld aan de container. De map /var/www/html in de container wordt gekoppeld aan een Docker volume genaamd wordpress-data op de hostmachine. Dit zorgt ervoor dat de data persistent is en niet verloren gaat als de container opnieuw wordt gestart.
    volumes:
      - wordpress-data:/var/www/html

  db:
    # Dit geeft aan welke Docker image gebruikt moet worden voor deze service. Hier wordt versie 5.7 van de officiële MySQL image gebruikt.
    image: mysql:5.7

    # Dit zorgt ervoor dat de container automatisch opnieuw wordt opgestart als deze crasht of als Docker opnieuw wordt gestart.
    restart: always

    environment:

      # De naam van de database die wordt aangemaakt bij het opstarten van de MySQL container.
      MYSQL_DATABASE: exampledb

      # De database gebruikersnaam die wordt aangemaakt.
      MYSQL_USER: exampleuser

      # Het wachtwoord voor de database gebruiker.
      MYSQL_PASSWORD: examplepass

      # Het wachtwoord voor de root gebruiker van de MySQL database.
      MYSQL_ROOT_PASSWORD: rootpassword

    # Hiermee wordt een volume gekoppeld aan de container. De map /var/lib/mysql in de container wordt gekoppeld aan een Docker volume genaamd db-data op de hostmachine. Dit zorgt ervoor dat de database gegevens persistent zijn en niet verloren gaan als de container opnieuw wordt gestart.
    volumes:
      - db-data:/var/lib/mysql

# Deze sectie definieert de named volumes wordpress-data en db-data. Deze volumes worden gebruikt om persistente opslag te bieden voor de wordpress en db services.
volumes:
  wordpress-data:
  db-data:
```
### Samenvatting van wat er gebeurt

1. WordPress container:

* Een WordPress container wordt opgestart en geconfigureerd om verbinding te maken met een MySQL database.
* De container luistert op poort 80 intern, maar is toegankelijk op poort 8080 van de host.
* De WordPress bestanden worden opgeslagen in het wordpress-data volume.

2. MySQL container:

* Een MySQL container wordt opgestart en geconfigureerd met een database (exampledb), een gebruiker (exampleuser) en de bijbehorende wachtwoorden.
* De MySQL data wordt opgeslagen in het db-data volume.

3. Persistentie:

* Beide containers gebruiken volumes om gegevens persistent op te slaan, zodat data niet verloren gaat bij het herstarten van containers.

## Stap 3: Docker Compose uitvoeren

Ga terug naar PowerShell en voer de volgende commando's uit om Docker Compose te starten en de containers te draaien:

```powershell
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

1. **Naar pagina's gaan**: In het WordPress dashboard, ga naar Pagina's.
    ![Naar pagina's gaan](https://github.com/Jarnostuff/IT-Landscape/blob/main/image1.png)

2.  **Nieuwe pagina aanmaken**: Klik daarna op "Nieuwe pagina toevoegen".
    ![Nieuwe pagina aanmaken](https://github.com/Jarnostuff/IT-Landscape/blob/main/image2.png)

3. **Informatie toevoegen**: Je kan deze pagina nu aanpassen zoals jij wilt zonder 1 lijntje code te moeten schrijven. Als je klaar bent klik dan op "Opslaan" of "Publiceren". In dit voorbeeld staat er "Opslaan".
    ![Informatie toevoegen](https://github.com/Jarnostuff/IT-Landscape/blob/main/image3.png)

4. **Pagina bekijken**: Ga naar `http://localhost:8080/[naam van je website]` om het eindresultaat te bekijken.
    ![Eindresultaat](https://github.com/Jarnostuff/IT-Landscape/blob/main/image4.png)

# Hulpbronnen bij Problemen

Als je problemen ondervindt bij het opstarten van je WordPress-site met Docker, zijn er tal van bronnen beschikbaar om je te helpen. Hier zijn enkele nuttige links en gemeenschappen:

## Officiële Documentatie
- **[WordPress Codex](https://codex.wordpress.org/)**: De officiële WordPress-documentatie biedt uitgebreide informatie over het gebruik van WordPress.
- **[Docker WordPress Documentation](https://hub.docker.com/_/wordpress)**: De officiële documentatie voor het gebruik van WordPress met Docker.
- **[Docker Documentation](https://docs.docker.com/)**: De officiële Docker-documentatie biedt gedetailleerde instructies en handleidingen.

## Gemeenschappen en Forums
- **[WordPress Support Forums](https://wordpress.org/support/forums/)**: Een geweldige plek om hulp te vragen en te zoeken naar oplossingen voor problemen.
- **[Stack Overflow - WordPress](https://stackoverflow.com/questions/tagged/wordpress)**: Voor WordPress-specifieke vragen.
- **[Stack Overflow - Docker](https://stackoverflow.com/questions/tagged/docker)**: Voor Docker-specifieke vragen.
- **[Docker Community Forums](https://forums.docker.com/)**: Voor specifieke vragen over Docker.

## Tutorials en Artikelen
- **[DigitalOcean WordPress Docker Tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-wordpress-with-docker-compose)**: Biedt tutorials en artikelen over het installeren en configureren van WordPress met Docker.
- **[How-To Geek - WordPress](https://www.howtogeek.com/topics/wordpress/)**: Heeft nuttige gidsen en tutorials voor WordPress.
- **[How-To Geek - Docker](https://www.howtogeek.com/topics/docker/)**: Heeft nuttige gidsen en tutorials voor Docker.

## YouTube Tutorials
- Zoek naar videotutorials over het opzetten van WordPress met Docker. Video's kunnen vaak een visuele en stapsgewijze handleiding bieden.
- **[YouTube Search - WordPress Docker Setup](https://www.youtube.com/results?search_query=wordpress+docker+setup)**

## Boeken en Cursussen
- **[Udemy - WordPress](https://www.udemy.com/topic/wordpress/)**: Online cursussen over WordPress.
- **[Udemy - Docker](https://www.udemy.com/topic/docker/)**: Online cursussen over Docker.
- **[LinkedIn Learning - WordPress](https://www.linkedin.com/learning/topics/wordpress)**: Professionele cursussen over WordPress.
- **[LinkedIn Learning - Docker](https://www.linkedin.com/learning/topics/docker)**: Professionele cursussen over Docker.
