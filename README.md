# fastApi-master-guide
FastAPI is a modern, high-performance Python framework for building REST APIs, backend applications, microservices, and AI-powered applications.

## Setup FastAPI

```py
mkdir fastapi
cd fastapi

python -m venv venv
venv\Scripts\activate

python -m pip install --upgrade pip
pip install "fastapi[standard]"
```
## Connect with fast api 

```py
from fastapi import FastAPI

app = FastAPI(
    title="My First FastAPI",
    description="FastAPI Learning Project",
    version="1.0.0"
)

@app.get("/")
async def home():
    return {
        "message": "Welcome to FastAPI!",
        "status": "success"
    }

@app.get("/about")
async def about():
    return {
        "framework": "FastAPI",
        "language": "Python"
    }
```

# Run the application

> fastapi dev main.py

