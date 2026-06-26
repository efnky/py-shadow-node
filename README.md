# py-shadow-node 🔴

A **Python/Flask** project with a **frontend `package.json` at the repo root**
(plus `requirements.txt`).

## Expected on deploy
**ROOT-ONLY detection + language order (package.json → Python → Go) → the repo
is misdetected as Node, even though it is a Python/Flask app. GAP.** The
detector sees `package.json` first and short-circuits to Node, ignoring
`requirements.txt`/`app.py`. Expected: the Node frontend stub is built/served and
the Flask app is never run. Do not "fix" it — the misdetection is the test.

## Run (real runtime)
```bash
pip install -r requirements.txt
gunicorn app:app --bind 0.0.0.0:5000
```
