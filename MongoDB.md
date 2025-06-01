## Navigatie
[Home](https://github.com/Robbyra/ITLandscape/wiki) • 
[Docker](https://github.com/Robbyra/ITLandscape/wiki/Docker) • 
[CMS](https://github.com/Robbyra/ITLandscape/wiki/CMS) • 
[MongoDB](https://github.com/Robbyra/ITLandscape/wiki/MongoDB) • 
[CI/CD](https://github.com/Robbyra/ITLandscape/wiki/CI-CD)

---

# MongoDB en Mongo Express opzetten met Docker

## Inleiding

**MongoDB** is een populaire **NoSQL** database die gegevens opslaat in een flexibel formaat( dit is vergelijkbaar met JSON). Het verschil met relationele databases zoals MySQL of PostgreSQL, is dat MongoDB geen tabellen met rijen en kolommen gerbuikt, maar het maakt gebruik van dynamische, gestructureerde documenten. Dit is ideaal voor snel veranderende data.

### Voordelen van een NoSQL database zoals MongoDB:
- **Flexibele datastructuur**: je hoeft het schema niet vooraf te definiëren.
- **Horizontale schaalbaarheid**: eenvoudig uit te breiden over meerdere servers.
- **Snelle ontwikkeling**: ideaal voor prototyping en agile workflows.
- **Goede ondersteuning voor grote hoeveelheden ongestructureerde data**.

In deze wiki toon ik hoe je MongoDB samen met Mongo Express eenvoudig lokaal kunt opzetten via Docker.

Hiervoor moet je een `docker-compose.yml` bestand gebruiken, waarin twee containers worden gedefinieerd:
- MongoDB (de database zelf)
- Mongo Express (een visuele webinterface om MongoDB te beheren)

---

## Stap 1 – Nieuwe folder en `docker-compose.yml` aanmaken

*  Maak een nieuwe folder aan voor je project en voeg hier een `docker-compose.yml` file toe:  
<img src="https://github.com/user-attachments/assets/8f46c2ce-95de-4142-9c58-03b2170df16a" width="400"/>

---

## Stap 2 – Inhoud van `docker-compose.yml`

* Dit is de code die je nodig voor je MongoDB en Mongo Express:

```yaml
version: "3.8"
services:
  mongo:
    image: mongo
    container_name: mongodb
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    volumes:
      - mongodb_data:/data/db
  mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: always
    ports:
      - 8081:8081
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: password
      ME_CONFIG_MONGODB_SERVER: mongodb
      ME_CONFIG_BASICAUTH_USERNAME: admin
      ME_CONFIG_BASICAUTH_PASSWORD: password



volumes:
  mongodb_data:
```

## Stap 3 – MongoDB container starten
Voer in je terminal `docker compose up -d` uit om de containers te starten:

- `docker exec -t mongodb sh -c 'mongodump --archive' > backup.archive`: dit maakt een backup van de MongoDB-database in een Docker-container en slaat die lokaal op.  
<img src="https://github.com/user-attachments/assets/19056510-7933-48cd-b774-6fe781b85c33" width="600"/>

Voorbeelden van docker commando's voor het beheren van een MongoDB container:

- `docker ps`: toont een lijst van actieve containers  

<img src="https://github.com/user-attachments/assets/98da1c46-737d-4e16-aa13-05cccabaf02e" width="600"/>  

- `docker exec -it mongodb bash`: start een interactieve bash-shell  

<img src="https://github.com/user-attachments/assets/314ee916-c116-4ccd-ae4f-e98d8839b45b" width="600"/>  

---

## Stap 4 – Mongo Express inloggen
Ga nu naar `http://localhost:8081/` en log in met de gebruikersnaam en wachtwoord die je in het* `docker-compose.yml` *bestand hebt gezet.

<img src="https://github.com/user-attachments/assets/fe1288b0-8afc-4669-a2f2-4eb3dd1476fa" width="900"/>  

---

### Stap 5 – Mongo Express dashboard
Als alles goed is zie je nu de dashboard van Mongo Express!!

<img src="https://github.com/user-attachments/assets/5bbcc74c-d23b-4b19-8a79-61e4aaa163e3" width="600"/>  

---

## Beheercommando's voor MongoDB container

Hier zijn enkele handige Docker-commando's om je MongoDB container te beheren:  

- `docker exec -t mongodb sh -c 'mongodump --archive' > backup.archive`:  
<img src="https://github.com/user-attachments/assets/32a0ddb7-ce85-4a40-b540-b8d160a8daa6" width="600"/>  

- `docker stop mongodb`:  
<img src="https://github.com/user-attachments/assets/005db85c-b2f5-4316-8a80-d41a4a068f34" width="600"/>  

- `docker start mongodb`:  
<img src="https://github.com/user-attachments/assets/2206637a-c2b8-4b8d-92a7-decace9e77ef" width="600"/>  

## Besluit

Ik heb geleerd dat je met het opzetten van MongoDB en Mongo Express via Docker, sneller een lokale ontwikkelomgeving kan creëren. Dankzij Mongo Express kun je bovendien je databanken visueel beheren via de browser, wat echt handig is bij het testen en ontwikkelen.

---

## Bronnen

https://hub.docker.com/_/mongo  
https://hub.docker.com/_/mongo-express  
https://collabnix.com/how-to-run-mongodb-with-docker-and-docker-compose-a-step-by-step-guide/  
https://www.youtube.com/watch?v=-tSTC_mOyVM  
https://en.wikipedia.org/wiki/MongoDB  