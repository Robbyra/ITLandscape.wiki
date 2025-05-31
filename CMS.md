# Welk CMS heb ik gekozen en waarom?

Voor deze opdracht heb ik gekozen voor **WordPress**.  
WordPress is een van de populairste CMS'en ter wereld en wordt vaak gebruikt voor blogs, nieuwswebsites, enz.  
Ik koos dit CMS omdat het gebruiksvriendelijk is, veel community support heeft, en makkelijk op te zetten is met Docker.

---

## Belangrijkste concepten van WordPress

- **Editor:** WordPress gebruikt een blok-gebaseerde editor genaamd **Gutenberg**.
- **Programmeertaal:** WordPress is gebouwd in **PHP**, en gebruikt **MySQL** als database.

---

## Benodigdheden

- **Docker Desktop** moet geïnstalleerd zijn.
- Een teksteditor zoals **Visual Studio Code** is handig om je bestanden te bewerken.
- Basiskennis van de terminal is handig, maar niet verplicht.

---

# Opstart instructies

### 1. Docker Compose-bestand aanmaken

Maak een bestand aan met de naam `docker-compose.yml` en voeg de volgende code toe:
![image](https://github.com/user-attachments/assets/60c2230e-9e05-457c-a2f7-af7dd7b3e7f3)  
*De code hiervoor vind je op:* https://hub.docker.com/_/wordpress


### 2. Start de containers

Open de terminal in dezelfde map waar je `docker-compose.yml` staat, en voer je `docker-compose up -d` uit:
![image](https://github.com/user-attachments/assets/d6306c3e-bcf4-4f0b-95f8-01265e8346f6)

Dit start WordPress en de database in de achtergrond.

---

### 3. Installeer WordPress via je browser

Ga naar je browser en open http://localhost:8080.  
Je komt dan op de installatiepagina van WordPress uit. Hier vul je de gevraagde info in zoals website-naam, gebruikersnaam, wachtwoord,... .

![image](https://github.com/user-attachments/assets/9dc7dfd4-0bad-4743-bbec-75460ff34336)
---

### 4. Inloggen en aan de slag

Log in met de gegevens die je net hebt gekozen, en nu kan je je eigen WordPress site aanpassen!!

![image](https://github.com/user-attachments/assets/540b1586-a552-4f03-a876-5f31a6bb2ad4)
---

