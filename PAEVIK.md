# Päevik

Eesmärk: seadistada LabBooki projekti põhi Django ja MySQL-iga.

A: Marek Tallinn
B: Robin Pajula

| kuupäev    | tegevus                                | driver | navigator | kes kontrollis | tulemus                           |
| ---------- | -------------------------------------- | ------ | --------- | -------------- | --------------------------------- |
| 10.12.2026 | projekti, MySQL-i ja GitHubi seadistus | A      | puudus    | B              | õnnestus                          |
| 15.12.2026 | avalehe vaade ja URL-id                | B      | A         | A              | avaleht töötab, /puuduv annab 404 |

## A selgitus: MySQL ja Django ühendamine

### 1. Millises failis on andmebaasi seaded?

- Andmebaasi seaded on failis `config/settings.py`.

### 2. Kust tuleb parool?

- Parool tuleb `.env` failist.

### 3. Millise kasutajaga Django MySQL-i ühendub?

- Django ühendub MySQL-iga kasutajaga `labbook_user`.

## B selgitus: MySQL ja Django ühendamine

### 1. Millises failis on andmebaasi seaded?

### 2. Kust tuleb parool?

### 3. Millise kasutajaga Django MySQL-i ühendub?

## Miks monoliit, mitte mikroteenused? (3 kuni 5 lauset)

Valisime monoliidi, sest LabBook on väike õppeprojekt ja üks Django projekt on lihtsam käivitada, testida ja hallata kui mitu eraldi teenust. Veebivaated, hilisem API, äriloogika ja ORM on ühes koodibaasis, seega pole vaja teenuste omavahelist suhtlust ega eraldi juurutamist. Kahe liikmega meeskonnale sobib ka üks repositoorium. MySQL töötab küll eraldi teenusena, kuid see ei tee rakendusest mikroteenust. Vajadusel saab osi hiljem eraldada.

## Päringu teekond praegu

```mermaid
flowchart LR
    B[Brauser] -->|GET| C["config/urls.py<br/>URL-i suunamine"]
    C --> D["core/urls.py<br/>URL-i suunamine"]
    D --> E["core/views.py, home<br/>HTTP-vastuse koostamine"]
    E -->|HTTP 200| B
```

- `config/urls.py` ja `core/urls.py` vastutavad URL-i suunamise eest.
- `home` vaade koostab HTTP-vastuse (tekst "LabBook töötab!").
- Andmebaasi päringut ei tehta.

## Päringu teekond pärast ORM-i kasutuselevõttu

```mermaid
flowchart LR
    B[Brauser] -->|GET| C["config/urls.py<br/>URL-i suunamine"]
    C --> D["rakenduse urls.py<br/>URL-i suunamine"]
    D --> E["views.py<br/>HTTP-vastuse koostamine"]
    E -->|päring| F["Django ORM"]
    F -->|SQL| G["MySQL"]
    G -->|andmed| F
    F -->|andmed| E
    E -->|HTTP-vastus| B
```

- URL-ide failid suunavad päringu õigele vaatele.
- View küsib andmed ORM-i kaudu ja koostab HTTP-vastuse.
- ORM tõlgib päringu SQL-iks ja suhtleb MySQL-iga.

## Katsed (ennustus, muudatus, tulemus, selgitus, taastamine)

### 1. INSTALLED_APPS

- Ennustus: Kui `core` eemaldada loendist `INSTALLED_APPS`, siis avaleht annab vea 404 (Page not found), sest Django ei leia rakendust ega selle lehte.
- Muudatus: `core` kommenteeriti failis `config/settings.py` loendist `INSTALLED_APPS` välja.
- Tulemus: Ennustus oli vale. Avaleht `/` töötas edasi, andis HTTP 200 ja kuvas teksti "LabBook töötab!". Viga 404 ei tekkinud.
- Selgitus: `INSTALLED_APPS` ei mõjuta URL-ide suunamist. `config/urls.py` impordib `core.urls` Pythoni moodulina ja see töötab ka siis, kui rakendus pole registreeritud. Avalehe vaade tagastab ainult teksti, seega ei vaja ta mudeleid, malle ega staatilisi faile. Registreerimine on vajalik mudelite, migratsioonide, rakenduse mallide ja staatiliste failide leidmiseks.
- Taastamine: `core` lisati loendisse tagasi.

![Katse 1: avaleht töötab ilma core registreerimiseta](docs/pildid/katse1-installed-apps.png)

### 2. URL-i eemaldamine

- Ennustus: Kui avalehe `path` kirje eemaldada, siis tulemus on sama: aadress `/` annab vea 404, sest ühtegi mustrit, mis sellele sobiks, ei ole.
- Muudatus: failis `core/urls.py` kommenteeriti avalehe `path` kirje välja, `urlpatterns` loend jäi alles.
- Tulemus: Ennustus oli vale. Aadress `/` ei andnud viga 404, vaid kuvas Django tervituslehe ("The install worked successfully!") staatuskoodiga HTTP 200.
- Selgitus: Kui `DEBUG=True` ja URL-ide hulgas on alles ainult `admin/`, eeldab Django, et projekt on äsja loodud, ja näitab aadressil `/` tervituslehte. Seda erandit tehakse ainult juurkausta jaoks. Aadressil `/puuduv` tuleb ikka 404.
- Taastamine: `path` kirje taastati (`git checkout core/urls.py`), avaleht kuvab taas teksti "LabBook töötab!".

![Katse 2: tervituslehe asemel ei ole 404](docs/pildid/katse2-url.png)

### 3. Olematu URL

- Ennustus: Kui aadressit URL-ides ei ole, siis leht annab vea 404 (Page not found), sest Django ei leia sellele aadressile vastavat vaadet ega saa seega vastust koostada. Märkus: see ennustus kirjutati alles pärast tulemuse nägemist, mitte enne katset.
- Tulemus: aadress `/puuduv` annab vea 404 (Page not found). Lehel on loetletud proovitud mustrid: `admin/` ja avalehe muster. Aadress `/` annab uuesti HTTP 200 ja teksti "LabBook töötab!".
- Selgitus: Django käis URL-mustrid järjekorras läbi ja ükski ei sobinud teega `puuduv`. Avalehe muster on tühi, seega sobib ainult aadressiga `/`. Üksikasjalik vealeht tuleb sellepärast, et `DEBUG=True`.
- Taastamine: muudatusi ei tehtud.

![Avaleht töötab](docs/pildid/avaleht.png)
![Olematu URL annab 404](docs/pildid/puuduv-404.png)

## Olulised kontrollid

- `python -m django --version` näitas versiooni 5.2.20.
- `systemctl is-active mysql` näitas `active`.
- Django ühenduse päring `SELECT DATABASE(), CURRENT_USER()` andis tulemuse `('labbook', 'labbook_user@localhost')`.
- `python manage.py showmigrations` näitas Django sisseehitatud rakenduste migratsioone märgiga `[X]` ja rakenduse `core` kohta `(no migrations)`.
- `python manage.py check` ei näidanud probleeme.
- `git ls-files .env .env.example` näitas ainult `.env.example`, seega `.env` ei ole Gitis.

## Ilmnenud probleemid ja lahendused

- Probleem: `python3 -m venv .venv` ebaõnnestus, sest `ensurepip` puudus. Lahendus: paigaldasime paketi `python3.12-venv` ja lõime keskkonna uuesti.
- Probleem: `.env` failis oli kirjaviga `DJANGGO_SECRET_KEY` ja salajane võti oli liiga lühike. Lahendus: parandasime nime ja genereerisime võtme käsuga `get_random_secret_key`.
- Probleem: B arvutis oli Ubuntu 22.04 ja Python 3.10, kuid `requirements.txt` sisaldab paketti `asgiref==3.13.0`, mis nõuab Python 3.11 või uuemat. Lahendus: B paigaldas Python 3.12 ja lõi uue `.venv` keskkonna.
- Probleem: B terminalis ilmus prompti ette kaks korda `(.venv)`. Lahendus: see on ainult välimus, töö ei mõjutanud, seega jätsime nii.

## Vasta oma sõnadega

### 1. Miks ei tähenda eraldi MySQL-server mikroteenust?

MySQL on andmebaasiserver, mis töötab eraldi protsessina, kuid kogu rakenduse loogika on ühes Django projektis. Mikroteenus oleks eraldi juurutatav rakendus oma loogika ja andmetega, näiteks eraldi kasutajate, vahendite ja broneeringute teenused. Meil on üks rakendus, mis kasutab eraldi andmebaasi.

### 2. Mille poolest erinevad config ja core?

`config` on projekti seadistuste pakett (`settings.py`, `urls.py`, `wsgi.py`, `asgi.py`). `core` on rakendus, kuhu tuleb meie enda kood, näiteks vaated ja hiljem mudelid. Projekt on tervik, rakendus on selle osa.

### 3. Miks ei lisata .venv ega .env Giti?

`.venv` on iga arvuti oma paigaldatud pakettide kaust. See on suur ja arvutispetsiifiline ning taastub käsuga `pip install -r requirements.txt`. `.env` sisaldab saladusi (andmebaasi parool, `SECRET_KEY`), mida ei tohi avalikustada. GitHubi läheb ainult `.env.example` kohatäidetega.

### 4. Miks ei saa avalehe HTTP 200 põhjal järeldada, et andmebaasiühendus töötab?

Avaleht tagastab ainult teksti ega tee andmebaasipäringut. Django ühendub andmebaasiga alles siis, kui kood seda vajab. Seega töötaks leht ka vale parooli korral. Ühendust tõendab päring Django shellis (`SELECT DATABASE(), CURRENT_USER()`) või käsk `migrate`.

### 5. Mis vahe on rakenduse registreerimisel INSTALLED_APPS loendis ja URL-i lisamisel?

`INSTALLED_APPS` ütleb Djangole, et rakendus kuulub projekti: sellest leitakse mudelid, migratsioonid, mallid ja staatilised failid. URL-i lisamine ütleb, millise aadressi jaoks millist vaadet kasutada. Need on eraldi asjad, rakendus võib olla registreeritud ilma aadressita ja vastupidi.

### 6. Miks ilmus eemaldatud avalehe URL-i korral tervitusleht, kuid /puuduv aadressil 404?

Kui `DEBUG=True` ja URL-ides on ainult `admin/`, eeldab Django, et projekt on äsja loodud, ning näitab aadressil `/` tervituslehte. Aadressil `/puuduv` seda erandit ei ole, seega tuleb tavaline 404, kus on loetletud proovitud mustrid.

### 7. Miks kasutab rakendus eraldi MySQL-i kasutajat?

Vähimate õiguste põhimõtte pärast. `root` pääseb kõigi andmebaaside juurde. Kui rakenduse parool lekiks või kood oleks vigane, oleks kahju suur. `labbook_user` on õigused ainult `labbook` andmebaasile.
