# ReWear

A Django website where people swap clothes they no longer wear, or redeem them with points. Built by a team of four for a hackathon in July 2025.

![ReWear](https://github.com/user-attachments/assets/80de164e-aa6f-49c4-bb09-934aa47d68a4)

## What it does

- **Accounts:** sign up, log in and start with 100 points.
- **List an item:** add a photo, description, category, size, condition and tags. An admin approves it before it appears.
- **Browse:** search approved items by title or tag.
- **Swap:** offer one of your items for someone else's. They accept or reject it.
- **Redeem:** spend points on an item, and its owner receives them.
- **Dashboard:** see your items, swap requests and points.
- **Admin:** approve or reject listings.

## Built with

Python, Django, SQLite, Bootstrap, Pillow

## Run it locally

```bash
git clone https://github.com/roshanraundal15/rewear-community-clothing-exchange.git
cd rewear-community-clothing-exchange/rewear
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django pillow
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open `http://127.0.0.1:8000`. Log in with the superuser account and go to `/admin/approve/` to approve items.

## Project structure

```text
rewear/core/      Models, views, forms and templates
rewear/rewear/    Django settings and URLs
rewear/media/     Uploaded item photos
```

## Team

Roshan Raundal (lead), Mayur Sapkal, Karan Panchal and Lucky Sharma
