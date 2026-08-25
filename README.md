# Emergency Response System (ERS)

A Django-based emergency response management system for coordinating emergency reports, response teams and SOS workflows.

## Overview

ERS is designed to provide a central platform where emergency incidents can be recorded and managed, response teams can be organised, and SOS-related workflows can be handled through a web application.

## Core Features

- User account management
- Emergency incident management
- SOS request workflows
- Response-team management
- Role-oriented application structure
- Django-based server-side rendering
- Relational database persistence

## Technology Stack

- Python
- Django
- SQLite for local development
- HTML/CSS/JavaScript

## Application Structure

```text
ERS/
├── ERS/            # Django project configuration
├── accounts/       # User and account functionality
├── responseTeam/   # Emergency response team functionality
├── sos/            # SOS and emergency workflows
├── manage.py
└── requirements.txt
```

## Getting Started

### Clone

```bash
git clone https://github.com/Eunice-ctrlz/ERS.git
cd ERS
```

### Create a virtual environment

```bash
python -m venv .venv
```

Activate it using the command appropriate for your operating system, then install dependencies:

```bash
pip install -r requirements.txt
```

### Run migrations

```bash
python manage.py migrate
```

### Start the development server

```bash
python manage.py runserver
```

Open the local development address shown by Django in your browser.

## Development Notes

The committed SQLite database is suitable for development/demo use only. Production deployments should use a managed relational database and environment-based configuration.

## Security

Do not commit production credentials, secret keys or personal data. Use environment variables for sensitive configuration before deploying the application.

## Future Improvements

- REST API for emergency integrations
- Real-time incident updates
- Location-based responder assignment
- SMS/email notifications
- Audit logging and incident history
- Automated tests and CI checks
- Production PostgreSQL deployment

## Author

**Eunice Muturi**

GitHub: https://github.com/Eunice-ctrlz
