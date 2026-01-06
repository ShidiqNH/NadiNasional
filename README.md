# NadiNasional Flask Application

A Flask-based web application with modular structure.

## Project Structure

```
NadiNasional/
├── app/
│   ├── __init__.py          # Flask app factory
│   ├── models.py            # Database models
│   ├── auth/                # Authentication blueprint
│   │   ├── __init__.py
│   │   └── routes.py
│   ├── main/                # Main blueprint
│   │   ├── __init__.py
│   │   └── routes.py
│   ├── static/              # Static files
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   └── templates/           # Jinja2 templates
│       ├── base.html
│       ├── main/
│       └── auth/
├── config.py                # Application configuration
├── run.py                   # Application entry point
├── requirements.txt         # Python dependencies
└── README.md
```

## Setup

1. Create a virtual environment:
```bash
python -m venv venv
```

2. Activate the virtual environment:
```bash
# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Set environment variables (optional):
```bash
# Windows
set FLASK_ENV=development
set SECRET_KEY=your-secret-key-here

# Linux/Mac
export FLASK_ENV=development
export SECRET_KEY=your-secret-key-here
```

5. Run the application:
```bash
python run.py
```

## Configuration

The application uses environment-based configuration. Set `FLASK_ENV` to:
- `development` - Development mode (default)
- `production` - Production mode
- `testing` - Testing mode

## Blueprints

- **main**: Main application routes (home, about, etc.)
- **auth**: Authentication routes (login, register, logout)
