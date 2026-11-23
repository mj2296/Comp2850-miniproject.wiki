# Tech Stack

This project runs locally in a web browser using a Python-first architecture. Even though the app is only accessed on your local machine (`localhost`), a lightweight local runtime (`uvicorn`) is used to connect the browser UI to Python and the database.

## Architecture Overview

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Backend & Routing** | [Python 3.11+](https://python.org) & [FastAPI](https://tiangolo.com) | Processes browser requests, handles logic, and connects to Supabase. |
| **Local Runtime** | [Uvicorn](https://uvicorn.org) | Lightweight local process that runs the Python app and serves pages to `127.0.0.1:8000`. |
| **Templating** | [Jinja2](https://palletsprojects.com) | Renders dynamic Python data into HTML pages. |
| **Frontend & Styling** | HTML5 & [Tailwind CSS](https://tailwindcss.com) | Styles the browser interface via CDN without requiring Node.js or a build step. |
| **Database** | [Supabase](https://supabase.com) (PostgreSQL) | Cloud-hosted database accessed via the `supabase-py` client (no local DB setup needed). |
| **Configuration** | `python-dotenv` | Loads local API credentials securely from a `.env` file. |

---
