# py-app

A simple Flask web application built with Python.

## Features

- Flask web framework with Blueprint structure
- Dynamic routing and template rendering
- JSON API endpoints
- Query parameter handling
- Redirect functionality

## 📋 Routes

| Route              | Method | Description                          |
|--------------------|--------|--------------------------------------|
| `/`                | GET    | Home page with greeting              |
| `/profile`         | GET    | Profile page (accepts `?name=` param)|
| `/json`            | GET    | Returns sample JSON data             |
| `/data`            | POST   | Echoes back JSON data                |
| `/go-to-home`      | GET    | Redirects to home page               |

## 🛠️ Setup & Installation

### 1. Clone the repository
```bash
git clone https://github.com/BrodieFriday/py-app.git
cd py-app
