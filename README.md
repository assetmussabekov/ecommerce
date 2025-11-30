ecommerce — simple Django bookstore

This repository contains a small Django-based e-commerce example app (a bookstore) with a shopping basket and product listing. It is intended as an instructional/demo project and includes models, views, templates and tests for the main functionality.

Key features
- Product listing (categories & single product pages)
- Add-to-cart / basket flow
- Basic test coverage for models & views

Quick start (Windows PowerShell)

1. Clone the repository

	git clone https://github.com/assetmussabekov/ecommerce.git
	cd ecommerce

2. Create a Python virtual environment and activate it

	python -m venv venv
# PowerShell
    .\venv\Scripts\Activate.ps1
# Command Prompt
	.\venv\Scripts\activate.bat
# macOS / Linux
	source venv/bin/activate

3. Install dependencies

    pip install -r requirements.txt

4. Run database migrations and start the development server

    python manage.py makemigrations
    python manage.py migrate
    python manage.py runserver

5. Open http://127.0.0.1:8000/ in your browser

Running tests

You can run the Django test suite with:

    python manage.py test

Project layout

- basket/       — shopping basket app (views, context processors)
- core/         — project settings and project-level configuration
- store/        — product models, views, templates and tests
- templates/    — project templates
- static/       — CSS and static assets
