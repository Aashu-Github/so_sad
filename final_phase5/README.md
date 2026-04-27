# \# CS-3354.002-Team-6

# \# Garnet Tran

# \# Keerthan Sanjay

# \# Roshini Lidwin

# \# Sai Vadapalli

# \# John Veslin

# 

# \# FitAI — Setup, Run \& GitHub Guide

# 

# \## Architecture: Routes → Services → Repository → Database (SQLite)

# 

# ```

# fitai/

# ├── app.py                                    ← Run this to start the server

# ├── recipe\_search.html                        ← Open this in your browser

# ├── requirements.txt

# ├── fitai.db                                  ← Auto-created on first run (never commit)

# │

# ├── routes/                                   ← Layer 1: HTTP only (Flask)

# │   ├── recipe\_routes.py          (Garnet)    UC-01 filter · UC-02 reorder

# │   ├── user\_routes.py            (Keerthan)  UC-03 profile · UC-04 dashboard

# │   ├── favorites\_routes.py       (Roshini)   UC-09 favourites · UC-10 nutrition

# │   ├── meal\_plan\_routes.py       (John)      UC-05 generate · UC-06 modify

# │   └── recommendation\_routes.py  (Sai)       UC-07 recs · UC-08 details

# │

# ├── services/                                 ← Layer 2: Business logic (no Flask, no DB)

# │   ├── recipe\_service.py         (Garnet)

# │   ├── user\_service.py           (Keerthan)

# │   ├── favorites\_service.py      (Roshini)

# │   ├── meal\_plan\_service.py      (John)

# │   └── recommendation\_service.py (Sai)

# │

# └── repository/                               ← Layer 3: Database access only

# &#x20;   ├── database.py               (shared)    Creates all tables + seeds data

# &#x20;   ├── recipe\_repository.py      (Garnet)

# &#x20;   ├── user\_repository.py        (Keerthan)

# &#x20;   ├── favorites\_repository.py   (Roshini)

# &#x20;   ├── meal\_plan\_repository.py   (John)

# &#x20;   └── recipe\_details\_repository.py (Sai)

# ```

# 

# \---

# 

# \## Running the project

# 

# \### 1 — Install dependencies

# ```bash

# pip install -r requirements.txt

# ```

# 

# \### 2 — Start the backend

# ```bash

# python app.py

# ```

# The first run auto-creates fitai.db and seeds all 12 recipes. You will see:

# &#x20; FitAI Backend — http://localhost:5000

# 

# \### 3 — Open the frontend

# Open http://localhost:5000/login.html. This will take you to the homepage where you can log in/create an account.

# 

# \---

# 

# \## GitHub Setup (one-time)

# 

# \### A — Create the repo (one person)

# 1\. Go to https://github.com/new

# 2\. Name it: fitai

# 3\. Set Private, click Create repository (no README)

# 

# \### B — Push initial code (one person)

# ```bash

# cd fitai

# git init

# git add .

# git commit -m "Initial project: 4-layer architecture"

# git branch -M main

# git remote add origin https://github.com/YOUR\_USERNAME/fitai.git

# git push -u origin main

# ```

# 

# \### C — Add .gitignore (commit this immediately)

# Create .gitignore with:

# &#x20; fitai.db

# &#x20; \_\_pycache\_\_/

# &#x20; \*.pyc

# &#x20; .DS\_Store

# 

# ```bash

# git add .gitignore

# git commit -m "Add gitignore"

# git push

# ```

# 

# \### D — Everyone else clones

# ```bash

# git clone https://github.com/YOUR\_USERNAME/fitai.git

# cd fitai

# pip install -r requirements.txt

# python app.py

# ```

# 

# \---

# 

# \## Daily Workflow (each person)

# 

# ```bash

# \# 1. Pull latest main before starting

# git checkout main

# git pull origin main

# 

# \# 2. Switch to your branch (create it once with -b)

# git checkout -b garnet/recipe-layer   # first time only

# git checkout garnet/recipe-layer      # after that

# 

# \# 3. Merge in any updates from teammates

# git merge main

# 

# \# 4. Edit ONLY your files (see table below), then commit

# git add routes/recipe\_routes.py services/recipe\_service.py repository/recipe\_repository.py

# git commit -m "UC-01: tag filtering with pagination"

# git push origin garnet/recipe-layer

# 

# \# 5. Open a Pull Request on GitHub → get a teammate to review → Merge

# 

# \# 6. After merge, update local main

# git checkout main

# git pull origin main

# ```

# 

# \## Branch + File Ownership

# 

# | Person   | Branch                    | Files                                                                                     |

# |----------|---------------------------|-------------------------------------------------------------------------------------------|

# | Garnet   | garnet/recipe-layer       | routes/recipe\_routes.py, services/recipe\_service.py, repository/recipe\_repository.py     |

# | Keerthan | keerthan/user-layer       | routes/user\_routes.py, services/user\_service.py, repository/user\_repository.py           |

# | Roshini  | roshini/favorites-layer   | routes/favorites\_routes.py, services/favorites\_service.py, repository/favorites\_repository.py |

# | John     | john/meal-plan-layer      | routes/meal\_plan\_routes.py, services/meal\_plan\_service.py, repository/meal\_plan\_repository.py |

# | Sai      | sai/recommendation-layer  | routes/recommendation\_routes.py, services/recommendation\_service.py, repository/recipe\_details\_repository.py |

# 

# \---

# 

# \## Troubleshooting

# 

# ModuleNotFoundError: No module named flask

# &#x20; pip install -r requirements.txt

# 

# Address already in use (port 5000)

# &#x20; Mac:     lsof -ti:5000 | xargs kill -9

# &#x20; Windows: netstat -ano | findstr :5000  →  taskkill /PID <number> /F

# 

# Database looks wrong or missing data

# &#x20; rm fitai.db   (or delete fitai.db on Windows)

# &#x20; python app.py

# 

# Frontend says backend offline

# &#x20; Make sure python app.py is running in a separate terminal.

# &#x20; The UI still works offline using local fallback data.

