## Navigatie
[Home](https://github.com/Robbyra/ITLandscape/wiki) • 
[Docker](https://github.com/Robbyra/ITLandscape/wiki/Docker) • 
[CMS](https://github.com/Robbyra/ITLandscape/wiki/CMS) • 
[MongoDB](https://github.com/Robbyra/ITLandscape/wiki/MongoDB) • 
[CI/CD](https://github.com/Robbyra/ITLandscape/wiki/CI-CD)

---

# Welk CMS heb ik gekozen en waarom?

Voor deze opdracht moesten we een CMS (Content Management System) naar keuze opzetten met behulp van Docker.  
Het doel was om te leren hoe je een CMS installeert en gebruikt via containers, en om er vervolgens een persoonlijke cv-pagina mee te bouwen.

Ik heb gekozen voor **WordPress**, omdat het een van de meest gebruikte CMS’en ter wereld is.  
Het is gebruiksvriendelijk, heeft veel community support en er is veel documentatie beschikbaar.  
Bovendien was ik benieuwd hoe het opzetten via Docker in zijn werk zou gaan.

In deze wiki leg ik stap voor stap uit hoe ik WordPress heb opgezet, hoe ik mijn cv-pagina heb aangemaakt en toon ik screenshots van het resultaat.

---

## Benodigdheden

- **Docker Desktop** moet geïnstalleerd zijn.
- Een teksteditor zoals **Visual Studio Code** is handig om je bestanden te bewerken.
- Basiskennis van de terminal is handig, maar niet verplicht.

---

# Opstart instructies

### 1. Docker Compose-bestand aanmaken

Maak een bestand aan met de naam `docker-compose.yml` en voeg de volgende code toe:  
<img src="https://github.com/user-attachments/assets/60c2230e-9e05-457c-a2f7-af7dd7b3e7f3" width="400">  
*De code hiervoor vind je op:* https://hub.docker.com/_/wordpress


### 2. Start de containers

Open de terminal in dezelfde map waar je `docker-compose.yml` staat, en voer je `docker-compose up -d` uit:
<img src="https://github.com/user-attachments/assets/d6306c3e-bcf4-4f0b-95f8-01265e8346f6" width="900"> 

Dit start WordPress en de database in de achtergrond.

---

### 3. Installeer WordPress via je browser

Ga naar je browser en open http://localhost:8080.  
Je komt dan op de installatiepagina van WordPress uit. Hier vul je de gevraagde info in zoals website-naam, gebruikersnaam, wachtwoord,... .

<img src="https://github.com/user-attachments/assets/68a24fd3-cc22-4cc0-91e6-f7b9f3ac95ae" width="800">  

---

### 4. Inloggen en aan de slag

Log in met de gegevens die je net hebt gekozen, en nu kan je je eigen WordPress site aanpassen!!

<img src="https://github.com/user-attachments/assets/540b1586-a552-4f03-a876-5f31a6bb2ad4" width="800"> 

---

# Mijn CV pagina

### Stap 1: Nieuwe pagina aanmaken

Om een CV pagina aan te maken moet je eerst naar de navigatiebalk in WordPress en klik op **"Pagina toevoegen"**.  
<img src="https://github.com/user-attachments/assets/d514f54b-8d87-47b0-8b46-b971937d4d6e" width="800"> 

---

### Stap 2: Een CV-patroon kiezen

Na het aanmaken van de pagina, kan je naar beneden scrollen en een al gemaakte **"CV"** patroon kiezen als je wilt. Dit is een handige basisindeling die je kan gebruiken om je gegevens in te vullen.

<img src="https://github.com/user-attachments/assets/1d2f5e73-a7ae-4d60-bc43-b3643711418c" width="900">  

---

### Stap 3: De inhoud aanpassen

Voor het opbouwen van mijn cv heb ik gebruik gemaakt van de WordPress-blokken.  
Met die blokken kon ik eenvoudig:

- Tekst toevoegen
- Lijsten maken
- Titels gebruiken
- Foto's invoegen

Ik heb hiermee mijn CV kunnen invullen met al mijn informatie. Wanneer je klaar bent, klik je rechtsboven op **"Publiceren"** om je pagina online te zetten.

<img src="https://github.com/user-attachments/assets/5d04e46f-b98e-42af-9fc4-9a8427f70bac" width="900">    

---
### Besluit

Ik heb ervoor gekozen om het simpel te houden en gebruik te maken van een bestaand cv-patroon.  
Dit maakte het makkelijk om snel een nette pagina te maken zonder extra plugins of thema’s te moeten installeren. 

eindresultaat:  
<img src="https://github.com/user-attachments/assets/5c3f97d2-03dc-41f8-8f37-b129781d0a7f" width="900">  

# Bronnen
https://www.youtube.com/watch?v=pYhLEV-sRpY  
https://hub.docker.com/_/wordpress  
https://wordpress.org/documentation/article/wordpress-block-editor/  
