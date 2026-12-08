# TodoList

A full-stack CRUD app with a React front end and a Flask API.

## Overview

TodoList is a small full-stack project for practicing React, a Python REST API and SQLite together. Users create, update, delete and list entries through a responsive interface.

## Features

- Create, read, update and delete entries
- Flask REST API
- SQLite storage
- Responsive React interface

## Tech Stack

- **Language:** JavaScript, Python
- **Framework:** React, Flask
- **Database:** SQLite
- **Tools:** Vite

## Architecture

The Flask API in `backend/` (`main.py`, `models.py`, `config.py`) exposes CRUD routes under `/contacts` and stores records in SQLite through SQLAlchemy. The React app in `src/` (`App.jsx`, `ContactForm.jsx`, `ContactList.jsx`) calls those routes. The routes and model are named after contacts.

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3 and pip

### Installation

```sh
git clone https://github.com/aprameyak/TodoList.git
cd TodoList
npm install
pip install flask flask-cors flask-sqlalchemy
```

### Usage

Start the API and the front end in separate terminals:

```sh
python backend/main.py
npm run dev
```

## License

MIT. See [LICENSE](LICENSE).
