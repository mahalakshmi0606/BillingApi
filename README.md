# Billing Api

Billing Api is a RESTful backend service built using **Flask (Python)** that provides APIs for managing billing, customers, products, and invoices.  
It is designed to work with frontend applications (like React or Flutter) and provides secure, well-structured endpoints for handling billing operations.

---

## 🚀 Features

- Customer Management (CRUD)
- Product Management (CRUD)
- Billing and Invoice Creation
- Search and Filter Operations
- Data Validation
- RESTful Architecture
- Modular Project Structure

---

## 🛠️ Tech Stack

- Python 3.x  
- Flask  
- Flask SQLAlchemy  
- Flask Migrate  
- MySQL / SQLite  
- REST API Design

---

## 📁 Project Structure

```
BillingApi/
│
├── app/
│   ├── models/
│   ├── routes/
│   ├── __init__.py
│
├── migrations/
├── config.py
├── run.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation Guide

### 1. Clone the Repository

```
git clone https://github.com/mahalakshmi0606/BillingApi.git
cd BillingApi
```

### 2. Create Virtual Environment

```
python -m venv venv
```

Activate virtual environment:

Windows:
```
venv\Scripts\activate
```

Mac/Linux:
```
source venv/bin/activate
```

### 3. Install Dependencies

```
pip install -r requirements.txt
```

---

## 🗄️ Database Setup

Create a database (MySQL or SQLite) and update `config.py`:

Example for MySQL:

```
SQLALCHEMY_DATABASE_URI = "mysql+pymysql://username:password@localhost/billing_db"
```

Or for SQLite:

```
SQLALCHEMY_DATABASE_URI = "sqlite:///billing.db"
```

---

## 🔄 Database Migrations

```
flask db init
flask db migrate -m "Initial migration"
flask db upgrade
```

---

## ▶️ Run the Application

```
python run.py
```

By default, the server runs at:

```
http://127.0.0.1:5000
```

---

## 📡 Example API Endpoints

### Customers
- `GET /api/customers` – List all customers  
- `POST /api/customers` – Create new customer  
- `GET /api/customers/<id>` – Get a single customer  
- `PUT /api/customers/<id>` – Update customer  
- `DELETE /api/customers/<id>` – Delete customer  

### Products
- `GET /api/products`  
- `POST /api/products`  
- `GET /api/products/<id>`  
- `PUT /api/products/<id>`  
- `DELETE /api/products/<id>`  

### Billing & Invoices
- `POST /api/invoices` – Create invoice  
- `GET /api/invoices` – List all invoices  
- `GET /api/invoices/<id>` – Get invoice by id  

---

## 🔐 Environment Variables (Optional)

```
FLASK_ENV=development
SECRET_KEY=your_secret_key
```

---

## 🛠️ Notes

- Ensure dependencies are installed before running the app.
- Update configuration before starting the server.
- Use tools like Postman to test API endpoints easily.

---

## 🤝 Contributing

1. Fork the repository  
2. Create a new branch  
3. Make changes & commit  
4. Push your branch  
5. Open a Pull Request

---

## 👩‍💻 Author

**Mahalakshmi M**  
Full Stack Developer
