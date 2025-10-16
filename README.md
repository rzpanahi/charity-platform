
# Charity Application

A platform where charities can post projects and benefactors can apply to support them.  
Built with **Django REST Framework** for the backend and **ReactJS** for the frontend, with full API documentation and authentication.

---

## ✨ Features
- 🔑 User authentication (charities & benefactors)
- 🏢 Charities can:
  - Post and manage projects
  - Accept or reject applications from benefactors
- 🙌 Benefactors can:
  - Browse all available projects
  - Apply to support projects
- 🛠️ Token-based authentication (DRF authtoken)
- 📄 Interactive API documentation with **Swagger** & **ReDoc**
- ✅ Automated tests for backend
- 🌐 Frontend built with ReactJS
- 📦 Ready for production with PostgreSQL (SQLite used for development)

---

## 🛠️ Tech Stack
- **Backend:** Django, Django Rest Framework
- **Frontend:** ReactJS
- **Database:** SQLite (development), PostgreSQL (production planned)
- **Authentication:** DRF authtoken
- **Documentation:** Swagger, ReDoc
- **Testing:** Django TestCase

---

## ⚙️ Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/rzpanahi/charity.git
cd charity
```
### 2. Create virtual environment
```bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```
### 3. Install dependencies
```bash
pip install -r requirements.txt
```
### 4. Environment variables
Create a `.env` file in the root directory with:
```bash
SECRET_KEY=your_secret_key
DEBUG=False
```
### 5. Apply migrations
```bash
python manage.py migrate
```
### 6. Run the development server
```bash
python manage.py runserver
```
### 7. Running tests
```bash
python manage.py test
```
Server runs at: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
	
---

## 📖 API Reference

### Authentication

-   `POST /accounts/register/` – Register new user
    
-   `POST /accounts/login/` – Login and receive token
    
-   `POST /accounts/logout/` – Logout (invalidate token)

### Charity

-   `/benefactors/` — Benefactor registration
    
-   `/charities/` — Charity registration
    
-   `/tasks/` — Tasks collection (list/create)
    
-   `/tasks/<int:task_id>/request/` — Apply/request to participate in a task (benefactor)
    
-   `/tasks/<int:task_id>/response/` — Respond to a task request (accept/decline) (charity)
    
-   `/tasks/<int:task_id>/done/` — Mark a task as completed


### Documentation

-   `GET api/schema/swagger-ui/` API Schema
-   `GET api/schema/swagger-ui/` Swagger documentation
-   `GET api/schema/redoc/` Redoc documentation

