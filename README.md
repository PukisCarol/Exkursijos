# Ekskursijos

Django žiniatinklio programa mokyklinių ekskursijų planavimui. Mokytojai gali
tvarkyti ekskursijas, lankytinas vietas, maršrutus, mokinių paėmimo adresus ir
reikalingų daiktų sąrašus. Mokiniai gali prisijungti prie ekskursijų, balsuoti
už muzikos žanrus ir tvarkyti bendrą grojaraštį.

## Funkcionalumas

- Ekskursijų kūrimas ir valdymas pagal naudotojo rolę.
- Mokinių registracija į ekskursijas ir dalyvių sąrašo peržiūra.
- Lankytinų vietų sąrašai, maršrutų sudarymas ir laiko vienoje vietoje
  nustatymas.
- Mokinių paėmimo maršrutų ir adresų administravimas.
- Asmeninių ir bendrų kuprinės daiktų sąrašų tvarkymas.
- Balsavimas už muzikos žanrus ir grojaraščio sudarymas.
- Administravimo sąsaja adresu `/admin/`.

Google Maps API naudojamas adresų geokodavimui, vietų paieškai ir maršrutams.
Muzikos paieška vykdoma per iTunes Search API.

## Technologijos

- Python 3.13
- Django 6
- PostgreSQL
- Docker Compose ir Nginx
- `uv` Python priklausomybėms valdyti

## Paleidimas su Docker

Reikalinga įdiegta Docker ir Docker Compose aplinka.

1. Sukurkite projekto šakniniame aplanke `.env` failą. Pavyzdys:

   ```dotenv
   SECRET_KEY=pakeiskite-ilga-atsitiktine-reiksme
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1

   # Šias DB reikšmes naudokite abiem pavadinimų grupėms.
   DB_USER=user
   DB_PASSWORD=ekskursijos
   DB_NAME=ekskursijos_db
   POSTGRES_USER=user
   POSTGRES_PASSWORD=ekskursijos
   POSTGRES_DB=ekskursijos_db
   DB_HOST=db
   DB_PORT=5432

   # Neprivaloma: Google Maps Platform API raktas.
   GOOGLE_MAPS_API_KEY=
   ```

   Google Maps API raktui turi būti įjungtos programoje naudojamos Google Maps
   Platform paslaugos. Be rakto išorinės vietų paieškos ir geokodavimo
   funkcijos neveiks pilnai.

2. Paleiskite aplikaciją:

   ```sh
   docker compose up --build
   ```

3. Atidarykite [https://localhost](https://localhost). Nginx HTTP užklausas
   nukreipia į HTTPS; vietiniam paleidimui naudojami `ssl/` aplanke esantys
   sertifikatai.

Sustabdyti konteinerius galite paspaudę `Ctrl+C`, o atskirai paleistą aplinką:

```sh
docker compose down
```

Duomenų bazės tūris išsaugomas tarp paleidimų. `docker compose down -v`
pašalina ir šį tūrį, todėl negrįžtamai ištrina duomenų bazės duomenis.

## Demonstraciniai naudotojai

Pirmą kartą paleidžiant aplikaciją užpildoma demonstraciniais duomenimis:

| Rolė | Prisijungimo vardas | Slaptažodis |
|---|---|---|
| Administratorius | `admin` | `admin123` |
| Mokytojas | `teacher1` | `pass123` |
| Mokinys | `pupil1`–`pupil10` | `pass123` |

Šie prisijungimai skirti tik vietinei demonstracijai. Nenaudokite jų
viešai pasiekiamoje ar produkcinėje aplinkoje.

> **Svarbu:** konteinerio paleidimo scenarijus kiekvieno `web` konteinerio
> starto metu vykdo `populate_db` komandą. Ji ištrina ir iš naujo sukuria
> ekskursijų demonstracinius duomenis, todėl paleidžiant konteinerį iš naujo
> gali būti prarasti duomenų bazėje buvę ekskursijų duomenys. Ši konfigūracija
> skirta demonstravimui ir kūrimui, o ne produkciniam naudojimui.

## Naudingos komandos

Vykdyti Django testus veikiančiame konteineryje:

```sh
docker compose exec web /app/.venv/bin/python manage.py test
```

Atidaryti Django administravimo sąsają: [https://localhost/admin/](https://localhost/admin/).

## Projekto struktūra

- `Exkursijos/` – Django projekto nustatymai ir pagrindiniai URL.
- `ekskursijos/` – aplikacijos modeliai, vaizdai, paslaugos ir migracijos.
- `templates/` – HTML šablonai.
- `static/` – statiniai failai.
- `Dockerfile`, `docker-compose.yml`, `nginx.conf` – konteinerių ir Nginx
  konfigūracija.
