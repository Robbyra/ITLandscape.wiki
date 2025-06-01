## Navigatie
[Home](https://github.com/Robbyra/ITLandscape/wiki) • 
[Docker](https://github.com/Robbyra/ITLandscape/wiki/Docker) • 
[CMS](https://github.com/Robbyra/ITLandscape/wiki/CMS) • 
[MongoDB](https://github.com/Robbyra/ITLandscape/wiki/MongoDB) • 
[CI/CD](https://github.com/Robbyra/ITLandscape/wiki/CI-CD)

---

# CI/CD Pipeline met GitHub Actions

Voor deze opdracht moet ik een CI/CD pipeline opzetten met behulp van GitHub Actions. CI/CD zorgt ervoor dat je automatisch je code test, bouwt en eventueel deployed zodra je een wijziging maakt.

---

## Wat is CI/CD?

**CI/CD** staat voor:
- **Continuous Integration**: je code wordt automatisch getest als je een wijziging maakt.
- **Continuous Deployment**: na het slagen van tests wordt je project automatisch uitgerold (bv. op een server of testomgeving).

CI/CD zorgt ervoor dat fouten sneller worden opgemerkt en dat updates sneller beschikbaar zijn.

---

## Vereisten

- Een GitHub repository
- Een Docker Hub account
- Je docker gebruikersnaam en wachtwoord als **repository secrets**.
- Een `.yml` workflowbestand

---

## Stap 1 – Repository Secrets instellen

### 1. Open je GitHub repository en ga naar `Settings`  
<img src="https://github.com/user-attachments/assets/5f2b2023-555c-42fa-9ffb-69c62f14f05c" width="600"/>  

### 2. Klik op `Secrets and variables > Actions`
<img src="https://github.com/user-attachments/assets/b8e8161c-a5bb-4a94-bea2-5fd2b8ad4fc4" width="600"/>  

### 3. Voeg een nieuwe secret toe: `DOCKER_USERNAME`
<img src="https://github.com/user-attachments/assets/177a01ed-6c5b-422b-b46e-3977cf94464f" width="600"/>  

### 4. Voeg een tweede secret toe: `DOCKER_PASSWORD`
<img src="https://github.com/user-attachments/assets/a0703132-3445-4fad-90d0-00229c79e237" width="600"/>  

## Stap 2 – Workflowbestand toevoegen

### 1. Clone je git repository van ITlandscape:
<img src="https://github.com/user-attachments/assets/a4d89e32-6811-4571-93ec-64ca3eb4879d" width="600"/> 

### 2. Maak je een workflowbestand met al de code:
```yaml
name: Publish Docker image

on:
  push:
    branches: ['main']

jobs:
  push_to_registry:
    name: Push Docker image to Docker Hub
    runs-on: ubuntu-latest
    steps:
      - name: naar de repo kijken
        uses: actions/checkout@v3
      
      - name: inloggen bij Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: alle metadata extracten
        id: meta
        uses: docker/metadata-action@98669ae865ea3cffbcbaa878cf57c20bbf1c6c38
        with:
          images: orray/testjodejsapp
      
      - name: Build en push Docker image
        uses: docker/build-push-action@ad44023a93711e3deb337508980b4b5e9bcdc5dc
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
``` 
## Stap 3 – Git pushen
### 1. Voer een git add . in de ITLandscape map :
<img src="https://github.com/user-attachments/assets/4f679ec1-a091-47c9-96ed-01b1e99bcd8c" width="600"/>  

### 2. Voer een git commit -m "intitialcommit":
<img src="https://github.com/user-attachments/assets/de887dcf-9da6-4926-bc3c-e6438003d4fa" width="600"/>  

### 3.Doe een git push
<img src="https://github.com/user-attachments/assets/c50a00ad-f459-4778-8898-a05a60f980a5" width="600"/>   

### 4.Als er niets mis is dan krijg je op je github Actions een workflow te zien met een groene vink!!
<img src="https://github.com/user-attachments/assets/9261fb87-37b5-48cc-90d8-c10f90132eed" width="600"/> 




