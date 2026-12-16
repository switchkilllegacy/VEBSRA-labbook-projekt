# LabBook

Kooli ruumide ja IT vahendite broneerimise rakendus. Praegu on valmis tehniline põhi: Django 5.2 ja MySQL.

## Käivitamine

Vajalik on Python 3.11 või uuem (testitud versiooniga 3.12).

Loo MySQL-is andmebaas `labbook` ja kasutaja `labbook_user`, seejärel:

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Täida `.env` oma parooli ja salajase võtmega ning käivita:

```
python manage.py migrate
python manage.py runserver
```
