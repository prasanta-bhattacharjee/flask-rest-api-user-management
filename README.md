# Flask RESTful API — User Management

A simple RESTful API built with Flask for managing users (CRUD operations only).

## Features

- Add new users
- View all users
- View single user by ID
- Update user details
- Delete user

## Tech Stack

- Python 3.x
- Flask
- SQLAlchemy (SQLite)
- dotenv for environment variables

## Setup

```bash
git clone https://github.com/YOUR_USERNAME/flask-rest-api-user-management.git
cd flask-rest-api
python -m venv venv
source venv/bin/activate     # or venv\Scripts\activate (Windows)
pip install -r requirements.txt
flask run


#Test API Endpoints

#Create a new user (POST)
curl -X POST http://127.0.0.1:5000/users \
-H "Content-Type: application/json" \
-d '{"name":"John Doe","email":"john@example.com"}'

#Get all users (GET)
curl -X GET http://127.0.0.1:5000/users

#Get a specific user by ID (GET)
curl -X GET http://127.0.0.1:5000/users/1

#Update a user (PUT)
curl -X PUT http://127.0.0.1:5000/users/1 \
-H "Content-Type: application/json" \
-d '{"name":"John Updated","email":"john.updated@example.com"}'

#Delete a user (DELETE)
curl -X DELETE http://127.0.0.1:5000/users/1
```
