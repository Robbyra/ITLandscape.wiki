# Inleiding tot Docker
Docker is een platform waarmee je applicaties kunt gebruiken in containers. Het bevat alles wat nodig is om een applicatie correct te laten werken: de code, libraries, instellingen,... . Dit zorgt ervoor dat een applicatie altijd op dezelfde manier draait, ongeacht het systeem.

# Historische context en huidige toepassingen
Vroeger draaide software meestal op fysieke servers of in virtuele machines (VM’s). Dat werkte, maar het was zeer traag. Bovendien was het vaak moeilijk om een applicatie op verschillende systemen precies hetzelfde te laten werken. Docker werd in 2013 geïntroduceerd om dit probleem op te lossen door gebruik te maken van lichtere, snellere containers die minder geheugen gebruiken en sneller opstarten dan VM’s.

In het hede is Docker een standaard geworden in softwareontwikkeling. Het wordt wereldwijd gebruikt door ontwikkelaars en bedrijven om applicaties snel en efficiënt te bouwen en testen.

# Installatie instructies van Docker Desktop

Ga naar https://www.docker.com/products/docker-desktop

Download hier de juiste versie van docker desktop voor jouw besturingssysteem (Windows of macOS):
<img src="https://github.com/user-attachments/assets/ca8b50c3-aa73-46be-90a2-c8bc917ce392" width="600">  

Open het bestand en volg de installatie-instructies:  
<img src="https://github.com/user-attachments/assets/6c2fdb58-b794-42a2-8300-e2c5dc25884b" width="600">
<img src="https://github.com/user-attachments/assets/5596620e-85f5-4377-b929-e3340835e88f" width="600">  

Tot slot open je Docker Desktop en meld je je aan of registreer je een account.  
<img src="https://github.com/user-attachments/assets/4f767567-0359-41dc-a721-f58530293c36" width="600">  
<img src="https://github.com/user-attachments/assets/75380ae7-971d-4062-827c-89b9a0c3d5e9" width="600">  


# Docker 101 Tutorial
Ik heb de [Docker 101 tutorial](https://www.docker.com/101-tutorial) gevolgd. In deze tutorial leer je onder andere:

Hoe je een container start

Hoe Docker-images werken

Hoe je zelf een eenvoudige applicatie in een container zet

Het is een goede eerste stap om de basisprincipes van Docker te begrijpen.

# Basiscommando’s
Hieronder staan enkele belangrijke commando’s die ik zelf getest heb in de terminal:

1. docker --version: toont welke versie van Docker is geïnstalleerd  
<img src="https://github.com/user-attachments/assets/16ede960-6b44-4808-8c69-66408115d447" width="600">  


2. docker pull [name img]: downloadt een image van Docker Hub
<img src="https://github.com/user-attachments/assets/0092909e-c6de-42e2-bae1-50f871c2105e" width="600">  


3. docker run [name container]: start een container op basis van een image
<img src="https://github.com/user-attachments/assets/199cef51-83a1-4d8c-838b-78b7243d9918" width="600">  

4. docker ps: toont de actieve containers
<img src="https://github.com/user-attachments/assets/8bb24244-f14c-4387-a3ad-f8c5bfd54bef" width="600">  


5. docker images: toont welke images lokaal zijn opgeslagen
<img src="https://github.com/user-attachments/assets/eb43d821-d41a-4b92-a50a-6492f0f3a07f" width="600">  


6. docker stop: stopt een draaiende container
<img src="https://github.com/user-attachments/assets/e453178f-cd16-480b-87dc-9b8b39d572d4" width="600">  


7. docker rm [name container]: verwijdert een container
<img src="https://github.com/user-attachments/assets/539404b0-5cef-495c-96cc-ff12b2b61702" width="600">  

# Dockerfile
Een Dockerfile is een bestand waarin je stap voor stap beschrijft hoe een Docker image moet worden opgebouwd. Dit bestand gebruikt Docker om automatisch een aangepaste image te bouwen die de basis is voor een container.

Voorbeeld van een Dockerfile:

<img src="https://github.com/user-attachments/assets/c368edcf-cd04-46ac-b7ac-2fbb5f4f2b90" width="600">  

## Wat betekent dit?

| Commando | Uitleg |
| --- | --- |
|FROM node:22 | Elke dockerfile start met FROM en dit geeft aan welke basisimage we gebruiken. In ons voorbeeld gebruiken we Node.js versie 22.|
|WORKDIR /app | Zorgt ervoor dat je in de app directory zit (zelfde werking zoals cd terminal command).|
|COPY package*.json ./ | kopieert de package-bestanden naar de container|
|RUN npm install | installeert de npm dependencies|
|COPY . . | kopieert de rest van de bestanden naar de container|
|EXPOSE 3000 | maakt poort 3000 beschikbaar|
|CMD ["npm", "start"] | voert het commando uit om de app te starten|

# Docker Compose

Docker Compose is een handige tool waarmee je meerdere containers tegelijkertijd kunt gebruiken. In plaats van handmatig elke container apart op te starten met docker run, gebruik je met Docker Compose een YAML-configuratiebestand waarin je beschrijft hoe je wilt dat je volledige applicatieomgeving eruit moet zien. Denk bijvoorbeeld aan een website die een backend, een frontend en een database nodig heeft. Deze drie containers kun je dan samen opstarten met één enkel commando:  

docker-compose up  

## Waarvoor wordt Docker Compose gebruikt?
* Om complexere toepassingen met meerdere containers eenvoudiger te beheren.

* Om een overzichtelijker en herhaalbaar proces te hebben voor het opzetten van ontwikkel- en testomgevingen.

* Je hoeft minder losse docker-commando’s te onthouden en uit te voeren.

* Handig voor lokale ontwikkeling en CI/CD (automatisch bouwen en testen van applicaties).

## Voorbeeld: Docker Compose bestand
Hieronder zie je een voorbeeld van een docker-compose.yml bestand dat twee containers opstart:

1. Een Node.js-applicatie

2. Een MongoDB-database

<img src="https://github.com/user-attachments/assets/aba5183b-b390-4c97-832f-d0de25d11e09" width="600">  

| Commando | Uitleg |
| --- | --- |
|version: '3' | geeft de versie aan van het Compose-formaat.|
|services | hier beschrijf je alle containers (services) die je nodig hebt.|
|build: .| Docker gaat een image bouwen op basis van de Dockerfile in deze map.|
|ports | poort 3000 op je computer wordt gekoppeld aan poort 3000 in de container.|
|volumes | koppelt je projectmap op je computer aan de map in de container zodat wijzigingen meteen zichtbaar zijn.|
|depends_on | geeft aan dat de backend pas wordt opgestart nadat de database gestart is.|
|image | mongo: gebruikt de officiële MongoDB Docker image van Docker Hub.|
|ports| koppelt poort 27017 op je pc aan poort 27017 in de container.|

# Besluit
Docker is een krachtig hulpmiddel om applicaties in een gecontroleerde omgeving te draaien. Door deze oefening heb ik geleerd hoe je Docker installeert, hoe je ermee werkt via de terminal, en hoe je met Dockerfiles en Docker Compose een project opzet. Met al deze informatie kan ik verder werken aan de volgende opdrachten.

# Bronnen
* https://www.youtube.com/watch?v=DQdB7wFEygo
* https://docs.docker.com/reference/cli/docker/image/pull/
* https://docs.docker.com/compose/
* https://www.youtube.com/watch?v=SXwC9fSwct8
* https://en.wikipedia.org/wiki/Docker_(software)
* https://en.wikiversity.org/wiki/Docker/Compose
* https://www.youtube.com/watch?v=pg19Z8LL06w