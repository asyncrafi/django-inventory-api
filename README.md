# Django Inventory API

Lightweight REST API for managing suppliers and products built with Django and Django REST Framework.

## Project Structure

```text
Inventory-Api/
├── api/               # REST API views & serializers
├── inventory/         # Supplier & Product models
├── product/           # Product module
├── kiratech/          # Django project config
├── static/
├── templates/
├── manage.py
└── requirements.txt
```

## Database Design

```mermaid
erDiagram
    Supplier ||--o{ Product : "supplies"

    Supplier {
        int id PK
    }
    Product {
        int id PK
        int supplier_id FK
    }
```

## Running Locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

Built by **Md Shamsuzzaman (Rafi)** | [asyncrafi.github.io](https://asyncrafi.github.io/) | [LinkedIn](https://www.linkedin.com/in/asyncrafi)
