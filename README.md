# LifeLedger – Personal Document Expiry Management System

LifeLedger is a Django-based web application that helps users manage important personal documents and track their expiry dates. It provides a centralised dashboard to monitor document status and identify upcoming renewals.

## Features

- User registration and login
- Add, view, edit and delete documents
- Dashboard with document summary
- Track active, expiring soon and expired documents
- Urgent expiry alerts for documents nearing their expiry date
- Search and filter documents
- Password reset functionality


## Screenshots

### Dashboard
![Dashboard](<screenshots/Dasboard.png>)

### Login Page
![Login Page](<screenshots/Login Page.png>)

### All Documents
![All Documents](<screenshots/All Documents.png>)

### Add Document
![Add Document](<screenshots/Add Document.png>)

### Upcoming Expiries
![Upcoming Expiries](<screenshots/Upcoming expiries.png>)


## Technology Stack

- Python
- Django
- HTML
- CSS
- JavaScript
- SQLite
- PostgreSQL
- Git and GitHub

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/ramya-raykar/LifeLedger.git
   ```

2. Navigate to the project folder:

   ```bash
   cd LifeLedger
   ```

3. Create a virtual environment:

   ```bash
   python -m venv venv
   ```

4. Activate it on Windows:

   ```powershell
   venv\Scripts\activate
   ```

5. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Apply database migrations:

   ```bash
   python manage.py migrate
   ```

7. Start the development server:

   ```bash
   python manage.py runserver
   ```

8. Open http://127.0.0.1:8000/ in your browser.

## Author

**Ramya Prakash Raykar**

GitHub: https://github.com/ramya-raykar