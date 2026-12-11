# Basic FastAPI App

A first, small web API built with **FastAPI** and run with **Uvicorn**.

## Endpoints

| Method | URL | What it does |
|---|---|---|
| GET | `/` | Welcome message: `{"message": "Hello, FastAPI", "docs": "/docs"}` |
| GET | `/greet/{name}` | **Path parameter**: `/greet/vignesh` returns `"Hello, Vignesh."` (add `?excited=true` for `!`) |
| GET | `/grade?mark=85` | **Query parameter**: returns the grade (`B`). Missing or out-of-range mark returns **422** |
| GET | `/docs` | Interactive API docs, generated automatically by FastAPI |

## Run it

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload
```

Open http://127.0.0.1:8000 and http://127.0.0.1:8000/docs
