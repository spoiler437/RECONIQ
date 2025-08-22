# RECONIQ - Facial Recognition System

A Django-based facial recognition system for organizations.

## Features

- Person registration with photos
- Face recognition from uploaded images  
- Multi-organization support
- Role-based access control
- Search and database management

## Setup

1. Install Python 3.8+
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Setup database:
   ```bash
   python manage.py migrate
   ```
4. Run server:
   ```bash
   python manage.py runserver
   ```

Visit http://127.0.0.1:8000/ to access the system.

## Requirements

- Python 3.8+
- Django 4.2+
- OpenCV
- face_recognition library
- Pillow

## Usage

1. Create organization account
2. Register people with photos
3. Upload images to identify people
4. Manage database and users
