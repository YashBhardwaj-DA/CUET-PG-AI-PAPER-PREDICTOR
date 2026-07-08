# CUET-PG AI Paper Predictor

AI-powered predicted question papers for 10 CUET-PG papers, built on Claude claude-sonnet-4-6. Generates 75-MCQ papers weighted by PYQ frequency patterns, with a scoring strategy calculator.

**Papers covered:** SCQP09 (CS/IT), SCQP19 (Maths), SCQP17 (Life Sciences), SCQP27 (Statistics), HUQP18 (Political Science), HUQP09 (History), COQP10 (Economics), COQP11 (General), COQP12 (General MBA), LAQP01 (English)

**Marking scheme:** +4 correct · −1 wrong · 0 unattempted · 75 Questions · 300 Marks · 105 Minutes

---

## Deploying on PythonAnywhere

### Step 1 — Upload the files
Upload `app.py` and `requirements.txt` to a folder in your PythonAnywhere home directory, e.g. `/home/yourusername/cuet-pg/`.

### Step 2 — Install dependencies
Open a PythonAnywhere **Bash console** and run:
```bash
cd ~/cuet-pg
pip3 install --user -r requirements.txt
```

### Step 3 — Set the API key as an environment variable
In PythonAnywhere, go to **Web** tab → your web app → **WSGI configuration file**.

At the very top of the WSGI file, before any imports, add:
```python
import os
os.environ['ANTHROPIC_API_KEY'] = 'your-actual-api-key-here'
```

Alternatively, if you use a `.env` approach, add it to your bash console:
```bash
echo "export ANTHROPIC_API_KEY='your-key'" >> ~/.bashrc
source ~/.bashrc
```

### Step 4 — Configure the WSGI file
In PythonAnywhere's WSGI configuration file (auto-generated when you create a web app), replace the content with:
```python
import sys
import os

os.environ['ANTHROPIC_API_KEY'] = 'your-actual-api-key-here'

path = '/home/yourusername/cuet-pg'
if path not in sys.path:
    sys.path.insert(0, path)

from app import app as application
```

### Step 5 — Set Python version
In the Web tab, set Python version to **3.10** or higher.

### Step 6 — Reload
Click **Reload** in the Web tab. Your app will be live at `yourusername.pythonanywhere.com`.

---

## Adding to an existing PythonAnywhere app (like clarkmaths)

If you want to add a `/cuet` route to your existing app instead of a new domain:

1. Copy the `PAPERS`, `build_prompt()`, `generate()`, `score()` functions and `TEMPLATE` into your existing `app.py`.
2. Change the routes from `/` to `/cuet` and `/api/generate` to `/cuet/api/generate`, etc.
3. Reload.

---

## Updating paper data

All paper data lives in the `PAPERS` dictionary at the top of `app.py`. To update:

- **Syllabus change:** edit the `"syllabus"` key for that paper code.
- **Add a new high-frequency topic:** add it to the `"pyq_topics"` key for that paper.
- **Add a new paper:** add a new entry to `PAPERS` following the exact same structure.

No code changes needed in the routes or templates — the data drives everything.

---

## Architecture

- **Flask** serves the single-page app with all HTML/CSS/JS inline in `TEMPLATE`.
- **`/api/generate`** receives paper code + optional topic filter → builds a prompt → calls Claude claude-sonnet-4-6 → parses JSON response → returns to frontend.
- **`/api/score`** is a pure calculation endpoint for the score calculator widget (no AI involved).
- The frontend renders the paper as a printable white card with per-question difficulty tags, correct answer highlighting, and explanations.
- No database, no user accounts, no session storage. Stateless.

---

## Privacy
No student data is stored. Each generation request sends only the syllabus text and prompt to Anthropic's API — no personal information. Responses are not logged by this app.

---

Developed with 💛 by **Yash Bhardwaj**  
[LinkedIn](https://www.linkedin.com/in/yash-bhardwaj-887532311)
