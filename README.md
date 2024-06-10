# Agreeculture (agriculture_aman_scraper_update)

A Django backend for an agriculture mobile app, combined with standalone web
scrapers that collect Hindi/English/regional-language farming news from
sites like `abplive.com` and `krishakjagat.org` / `krishijagran.com`.

## What it does

**API backend (`Agreeculture` + `Agreeculture_App`)**
A Django REST-style API (JSON, `@csrf_exempt` function views, no DRF) for a
farmer-facing app:
- OTP-based login/registration for `Farmer` / `FPO` user types, with
  language preference (EN/HI/TE/TA)
- Crop catalog seeded from `static/data.xlsx` (`Add_Crop`), browsable by
  season and crop type
- Profile updates (address, pincode, land boundary lat/lon points)
- Crop disease detection: uploads an image, runs it through fine-tuned
  Hugging Face image-classification models (`Amanaccessassist/finetuned-*`
  for potato/mango), and looks up symptoms/treatment from a
  `DiseaseMaster` table seeded from `static/disease_images.xlsx`
- A basic community feed: posts, comments, nested replies, likes
- A directory of service providers

**Scrapers (`Agreeculture_App/cron.py`)**
`BeautifulSoup`-based scrapers that pull agriculture news/weather articles
in multiple Indian languages from ABP Live and Krishak Jagat / Krishi
Jagran sites, and store them via the `Article` / `Post` / `NewsPost`
models. The intent was to run this as a periodic cron job (`django-cron`
config is present in `settings.py`), but as shipped `cron.py` just runs an
infinite `while True: ... time.sleep(60)` loop at import time.

## Key files

| Path | Purpose |
|---|---|
| `Agreeculture/settings.py` | Django project settings (SQLite db, `django_cron`/`django_crontab` config) |
| `Agreeculture_App/models.py` | All data models: users, crops, diseases, community, scraped articles |
| `Agreeculture_App/views.py` | API endpoints (login, crops, disease detection, community) |
| `Agreeculture_App/urls.py` | URL routing for the API endpoints |
| `Agreeculture_App/cron.py` | News/weather scraper for ABP Live and Krishak Jagat/Krishi Jagran |
| `Agreeculture_App/test.ipynb` | Notebook, presumably used for ad-hoc scraper/API experimentation |
| `static/data.xlsx`, `static/disease_images.xlsx`, `static/treatment.xlsx` | Seed data for crops and disease info, loaded by one-off functions in `views.py` |
| `doccument.yml` | One-page note on the base API URL and the fields required by the disease-detection endpoint |
| `mydatabase.db` | Committed SQLite database file (see Limitations) |

## Setup / usage

```bash
pip install django django-cron django-crontab pandas openpyxl xlrd \
            requests beautifulsoup4 transformers pillow torch

python manage.py migrate
python manage.py runserver
```

The app is registered but the seed/scrape functions are not wired to any
management command or endpoint — they are plain module-level functions
that must currently be called manually, e.g. from the Django shell:

```python
from Agreeculture_App.views import Add_Crop, Add_Disease
Add_Crop()      # reads static/data.xlsx, populates CropMaster
Add_Disease()   # reads static/disease_images.xlsx, populates DiseaseMaster
```

To run the news scraper standalone:

```bash
python Agreeculture_App/cron.py
```

Note this call blocks forever (see below) rather than running once.

## Limitations / things noticed but not fixed

- `Agreeculture_App/cron.py` has an unconditional `while True: ... time.sleep(60)`
  at module scope, which runs on import and will hang anything that imports
  the module (including a normal `django-cron`/`django-crontab` job run).
  The actual `CronJobBase`/`Schedule` class definitions in the file are
  commented out.
- `mydatabase.db` (a ~6 MB populated SQLite file) and Hugging Face model
  names/credentials-adjacent URLs are committed to the repo; the db in
  particular is normally something you'd keep out of version control.
- `SECRET_KEY` is hardcoded in `settings.py` and `DEBUG = True` is left on.
- `views.py` defines `models.py`'s `models` import twice and has some
  duplicate/dead code (e.g. a second `from django.db import models`).
- Several endpoints (`Login` for `FPO`, error branches in `Detect_Disease`)
  don't set `send_data` on all code paths, which will raise an
  `UnboundLocalError` if that branch is hit.
- No `requirements.txt` is included; dependencies were inferred from the
  imports in `views.py`/`cron.py`.
- No automated tests exist beyond an empty Django `tests.py` stub.
