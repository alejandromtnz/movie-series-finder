# Movie and series finder

A Django web app to search movies and TV series, see their details and keep a personal list of what you want to watch. Data comes from [The Movie Database (TMDB)](https://www.themoviedb.org/) API.

Class project, Universidad Alfonso X el Sabio, 2024.

Live: https://movie-series-finder-five.vercel.app

## What it does

- Browse popular movies and series.
- Search movies and series by title.
- Open a detail page for each movie or series.
- Sign up, log in and save titles to your own list.

## Stack

Python · Django 5.1 · Django REST framework · SQLite · TMDB API · python-decouple

## Run it locally

You need Python 3.11, 3.12 or 3.13 (some pinned packages have no build for 3.14 yet) and a free TMDB API key.

```bash
git clone https://github.com/alejandromtnz/movie-series-finder.git
cd movie-series-finder/netflix
python3.12 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env              # then fill in .env
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000.

To generate a value for `DJANGO_SECRET_KEY`:

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

## Configuration

All secrets are read from `netflix/.env`, which is not in the repository. See `netflix/.env.example`.

| variable | what it is |
| --- | --- |
| `TMDB_API_KEY` | your TMDB API key |
| `DJANGO_SECRET_KEY` | Django secret key |
| `DEBUG` | `True` only on your machine |
| `ALLOWED_HOSTS` | comma-separated hosts the app answers on |

## Credits

This product uses the TMDB API but is not endorsed or certified by TMDB.

Author: Alejandro Martínez Ronda

## Deploy on Vercel

Vercel's file system is read-only, so the app uses a Postgres database there (users, lists and the saved movies need to persist). Locally it keeps using SQLite.

1. In Vercel, import the repository and set **Root Directory** to `netflix`. Framework preset: Other.
2. Add a free Postgres database (Storage → Neon) and connect it to the project. It creates `DATABASE_URL`.
3. In Settings → Environment Variables add `TMDB_API_KEY`, `DJANGO_SECRET_KEY` (a new one, not your local one) and `DEBUG=False`.
4. Create the tables once, from your machine, against that database:

   ```bash
   cd netflix
   DATABASE_URL="postgres://…" python manage.py migrate
   ```

5. Deploy. The first visit fills the database with popular movies and series from TMDB, so it is slower than the rest.

`vercel.json` points every request to `netflix/wsgi.py`. Static files are served by WhiteNoise.
