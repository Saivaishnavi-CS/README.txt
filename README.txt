EXPENSE ANALYTICS ENGINE - READY TO USE
=======================================

1. Install Python 3.10+ if it is not already installed.
2. Open this project folder.
3. Run run.bat on Windows, or run:

   python -m pip install -r requirements.txt
   python app.py

4. Open this address in Chrome:

   http://127.0.0.1:5000

IMPORTANT
---------
- Do NOT run `node script.js`.
- The JavaScript is browser-side code and is loaded by Flask through index.html.
- The SQLite database is expenses.db.
- The application uses SQLite persistence when the Flask API is available.
- A browser-local fallback is retained if the API becomes unavailable.
- Chart.js is loaded from the jsDelivr CDN, so an internet connection is required for charts.

DEFAULT LOGIN
-------------
The login screen is a local application gate. The sample fields are prefilled and the current UI accepts any non-empty email/password.

FEATURES
--------
- Login/session gate
- Monthly income persistence
- Expense entry
- SQLite database persistence
- Expense deletion
- Transaction ledger
- Monthly expense calculation
- Net retained capital
- Category doughnut chart
- Income vs expense bar chart
- Responsive layout
- Local fallback persistence
