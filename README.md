# app.py
# High-quality Expense Tracker Web App (single-file Flask app)
# - English only
# - Features: user auth, SQLite persistence, add/edit/delete expenses, CSV export, monthly summary chart (Chart.js), input validation, responsive UI (Bootstrap CDN)
# - Run: pip install flask werkzeug python-dotenv
# - Then: python app.py
#
# Note: For production, set a secure SECRET_KEY and disable debug.

import os
import sqlite3
import csv
from datetime import datetime
from io import StringIO
from functools import wraps
from flask import (
    Flask, g, render_template_string, request, redirect, url_for,
    session, flash, send_file, abort
)
from werkzeug.security import generate_password_hash, check_password_hash

APP_DIR = os.path.abspath(os.path.dirname(__file__))
DB_PATH = os.path.join(APP_DIR, "expenses.db")

app = Flask(__name__)
app.config["SECRET_KEY"] = os.environ.get("SECRET_KEY", "dev-secret-key")
app.config["DATABASE"] = DB_PATH

# ------------------------------
# Database helpers
# ------------------------------
def get_db():
    if "db" not in g:
        g.db = sqlite3.connect(app.config["DATABASE"])
        g.db.row_factory = sqlite3.Row
    return g.db

@app.teardown_appcontext
def close_db(exc):
    db = g.pop("db", None)
    if db is not None:
        db.close()

def init_db():
    db = get_db()
    db.executescript("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT NOT NULL UNIQUE,
        password_hash TEXT NOT NULL,
        created_at TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS expenses (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER NOT NULL,
        title TEXT NOT NULL,
        amount REAL NOT NULL,
        category TEXT,
        date TEXT NOT NULL,
        notes TEXT,
        created_at TEXT NOT NULL,
        FOREIGN KEY(user_id) REFERENCES users(id)
    );
    """)
    db.commit()

with app.app_context():
    init_db()

# ------------------------------
# Auth utilities
# ------------------------------
def login_required(view):
    @wraps(view)
    def wrapped(*args, **kwargs):
        if "user_id" not in session:
            return redirect(url_for("login", next=request.path))
        return view(*args, **kwargs)
    return wrapped

def current_user():
    uid = session.get("user_id")
    if not uid:
        return None
    db = get_db()
    return db.execute("SELECT id, username FROM users WHERE id = ?", (uid,)).fetchone()

# ------------------------------
# Routes: Auth
# ------------------------------
@app.route("/register", methods=["GET", "POST"])
def register():
    if request.method == "POST":
        username = request.form.get("username", "").strip()
        password = request.form.get("password", "")
        if not username or not password:
            flash("Username and password are required.", "danger")
        else:
            db = get_db()
            exists = db.execute("SELECT id FROM users WHERE username = ?", (username,)).fetchone()
            if exists:
                flash("Username already taken.", "warning")
            else:
                pw_hash = generate_password_hash(password)
                db.execute(
                    "INSERT INTO users (username, password_hash, created_at) VALUES (?, ?, ?)",
                    (username, pw_hash, datetime.utcnow().isoformat())
                )
                db.commit()
                flash("Registration successful. Please log in.", "success")
                return redirect(url_for("login"))
    return render_template_string(BASE_HTML, content=render_template_string(REGISTER_HTML))

@app.route("/login", methods=["GET", "POST"])
def login():
    if request.method == "POST":
        username = request.form.get("username", "").strip()
        password = request.form.get("password", "")
        db = get_db()
        user = db.execute("SELECT * FROM users WHERE username = ?", (username,)).fetchone()
        if user and check_password_hash(user["password_hash"], password):
            session.clear()
            session["user_id"] = user["id"]
            flash("Logged in successfully.", "success")
            next_url = request.args.get("next") or url_for("dashboard")
            return redirect(next_url)
        else:
            flash("Invalid credentials.", "danger")
    return render_template_string(BASE_HTML, content=render_template_string(LOGIN_HTML))

@app.route("/logout")
def logout():
    session.clear()
    flash("You have been logged out.", "info")
    return redirect(url_for("login"))

# ------------------------------
# Routes: Expenses
# ------------------------------
@app.route("/")
@login_required
def dashboard():
    user = current_user()
    db = get_db()
    # list expenses for current user, most recent first
    expenses = db.execute(
        "SELECT * FROM expenses WHERE user_id = ? ORDER BY date DESC, created_at DESC",
        (user["id"],)
    ).fetchall()
    # prepare monthly summary for last 6 months
    summary_rows = db.execute("""
        SELECT substr(date,1,7) as month, SUM(amount) as total
        FROM expenses
        WHERE user_id = ?
        GROUP BY month
        ORDER BY month DESC
        LIMIT 6
    """, (user["id"],)).fetchall()
    # reverse for chronological order
    summary = list(reversed([(r["month"], round(r["total"], 2)) for r in summary_rows]))
    return render_template_string(BASE_HTML, content=render_template_string(DASHBOARD_HTML, user=user, expenses=expenses, summary=summary))

@app.route("/expense/add", methods=["POST"])
@login_required
def add_expense():
    user = current_user()
    title = request.form.get("title", "").strip()
    amount = request.form.get("amount", "").strip()
    category = request.form.get("category", "").strip() or "General"
    date_str = request.form.get("date", "")
    notes = request.form.get("notes", "").strip()

    # validation
    if not title or not amount:
        flash("Title and amount are required.", "danger")
        return redirect(url_for("dashboard"))
    try:
        amount_val = float(amount)
    except ValueError:
        flash("Amount must be a number.", "danger")
        return redirect(url_for("dashboard"))
    if not date_str:
        date_str = datetime.utcnow().strftime("%Y-%m-%d")
    # insert
    db = get_db()
    db.execute("""
        INSERT INTO expenses (user_id, title, amount, category, date, notes, created_at)
        VALUES (?, ?, ?, ?, ?, ?, ?)
    """, (user["id"], title, amount_val, category, date_str, notes, datetime.utcnow().isoformat()))
    db.commit()
    flash("Expense added.", "success")
    return redirect(url_for("dashboard"))

@app.route("/expense/<int:eid>/edit", methods=["GET", "POST"])
@login_required
def edit_expense(eid):
    user = current_user()
    db = get_db()
    expense = db.execute("SELECT * FROM expenses WHERE id = ? AND user_id = ?", (eid, user["id"])).fetchone()
    if not expense:
        flash("Expense not found.", "warning")
        return redirect(url_for("dashboard"))
    if request.method == "POST":
        title = request.form.get("title", "").strip()
        amount = request.form.get("amount", "").strip()
        category = request.form.get("category", "").strip() or "General"
        date_str = request.form.get("date", "")
        notes = request.form.get("notes", "").strip()
        if not title or not amount:
            flash("Title and amount are required.", "danger")
            return redirect(url_for("edit_expense", eid=eid))
        try:
            amount_val = float(amount)
        except ValueError:
            flash("Amount must be a number.", "danger")
            return redirect(url_for("edit_expense", eid=eid))
        db.execute("""
            UPDATE expenses SET title=?, amount=?, category=?, date=?, notes=? WHERE id=? AND user_id=?
        """, (title, amount_val, category, date_str or expense["date"], notes, eid, user["id"]))
        db.commit()
        flash("Expense updated.", "success")
        return redirect(url_for("dashboard"))
    return render_template_string(BASE_HTML, content=render_template_string(EDIT_HTML, expense=expense))

@app.route("/expense/<int:eid>/delete", methods=["POST"])
@login_required
def delete_expense(eid):
    user = current_user()
    db = get_db()
    db.execute("DELETE FROM expenses WHERE id = ? AND user_id = ?", (eid, user["id"]))
    db.commit()
    flash("Expense deleted.", "info")
    return redirect(url_for("dashboard"))

@app.route("/export/csv")
@login_required
def export_csv():
    user = current_user()
    db = get_db()
    rows = db.execute("SELECT title, amount, category, date, notes, created_at FROM expenses WHERE user_id = ? ORDER BY date DESC", (user["id"],)).fetchall()
    # create CSV in memory
    si = StringIO()
    writer = csv.writer(si)
    writer.writerow(["Title", "Amount", "Category", "Date", "Notes", "Created At"])
    for r in rows:
        writer.writerow([r["title"], r["amount"], r["category"], r["date"], r["notes"], r["created_at"]])
    si.seek(0)
    return send_file(
        StringIO(si.getvalue()),
        mimetype="text/csv",
        as_attachment=True,
        download_name=f"expenses_{user['username']}_{datetime.utcnow().date()}.csv"
    )

# ------------------------------
# Templates (single-file)
# ------------------------------
BASE_HTML = """
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Expense Tracker Pro</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
  <style>
    body { background: #f8fafc; }
    .card-compact { border-radius: 12px; }
    .small-muted { font-size: .88rem; color: #6c757d; }
    .table-fixed { table-layout: fixed; word-wrap: break-word; }
  </style>
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-dark bg-primary">
  <div class="container-fluid">
    <a class="navbar-brand" href="{{ url_for('dashboard') }}">ExpenseTracker</a>
    <div class="d-flex">
      {% if session.user_id %}
        <span class="navbar-text me-3 text-light">Hello, {{ current_user().username }}</span>
        <a class="btn btn-outline-light btn-sm me-2" href="{{ url_for('export_csv') }}">Export CSV</a>
        <a class="btn btn-light btn-sm" href="{{ url_for('logout') }}">Logout</a>
      {% else %}
        <a class="btn btn-light btn-sm me-2" href="{{ url_for('login') }}">Login</a>
        <a class="btn btn-outline-light btn-sm" href="{{ url_for('register') }}">Register</a>
      {% endif %}
    </div>
  </div>
</nav>

<div class="container py-4">
  {% with messages = get_flashed_messages(with_categories=true) %}
    {% if messages %}
      {% for category, message in messages %}
        <div class="alert alert-{{ category }} alert-dismissible fade show" role="alert">
          {{ message }}
          <button type="button" class="btn-close" data-bs-dismiss="alert" aria-label="Close"></button>
        </div>
      {% endfor %}
    {% endif %}
  {% endwith %}

  {{ content|safe }}
</div>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
"""

REGISTER_HTML = """
<div class="row justify-content-center">
  <div class="col-md-6">
    <div class="card card-compact shadow-sm">
      <div class="card-body">
        <h4 class="card-title">Create Account</h4>
        <form method="POST">
          <div class="mb-3">
            <label class="form-label">Username</label>
            <input class="form-control" name="username" required>
          </div>
          <div class="mb-3">
            <label class="form-label">Password</label>
            <input class="form-control" name="password" type="password" required>
          </div>
          <button class="btn btn-primary w-100">Register</button>
        </form>
        <div class="small-muted mt-3">Already have an account? <a href="{{ url_for('login') }}">Login</a></div>
      </div>
    </div>
  </div>
</div>
"""

LOGIN_HTML = """
<div class="row justify-content-center">
  <div class="col-md-6">
    <div class="card card-compact shadow-sm">
      <div class="card-body">
        <h4 class="card-title">Sign In</h4>
        <form method="POST">
          <div class="mb-3">
            <label class="form-label">Username</label>
            <input class="form-control" name="username" required>
          </div>
          <div class="mb-3">
            <label class="form-label">Password</label>
            <input class="form-control" name="password" type="password" required>
          </div>
          <button class="btn btn-primary w-100">Login</button>
        </form>
        <div class="small-muted mt-3">New? <a href="{{ url_for('register') }}">Create an account</a></div>
      </div>
    </div>
  </div>
</div>
"""

DASHBOARD_HTML = """
<div class="row g-3">
  <div class="col-lg-8">
    <div class="card shadow-sm">
      <div class="card-body">
        <h5 class="card-title">Add Expense</h5>
        <form method="POST" action="{{ url_for('add_expense') }}" class="row g-2">
          <div class="col-md-6">
            <input name="title" class="form-control" placeholder="Title" required>
          </div>
          <div class="col-md-3">
            <input name="amount" class="form-control" placeholder="Amount (e.g. 12.50)" required>
          </div>
          <div class="col-md-3">
            <input name="date" type="date" class="form-control" value="{{ (datetime.utcnow().date()).isoformat() }}">
          </div>
          <div class="col-md-4">
            <input name="category" class="form-control" placeholder="Category (e.g. Food)">
          </div>
          <div class="col-md-8">
            <input name="notes" class="form-control" placeholder="Notes (optional)">
          </div>
          <div class="col-12 text-end">
            <button class="btn btn-success">Add Expense</button>
          </div>
        </form>
      </div>
    </div>

    <div class="card mt-3 shadow-sm">
      <div class="card-body">
        <h5 class="card-title">Recent Expenses</h5>
        <div class="table-responsive">
          <table class="table table-striped table-fixed">
            <thead>
              <tr>
                <th style="width:25%">Title</th>
                <th style="width:12%">Amount</th>
                <th style="width:15%">Category</th>
                <th style="width:13%">Date</th>
                <th style="width:20%">Notes</th>
                <th style="width:15%">Actions</th>
              </tr>
            </thead>
            <tbody>
              {% for e in expenses %}
              <tr>
                <td>{{ e.title }}</td>
                <td>${{ "%.2f"|format(e.amount) }}</td>
                <td>{{ e.category }}</td>
                <td>{{ e.date }}</td>
                <td>{{ e.notes }}</td>
                <td>
                  <a class="btn btn-sm btn-outline-secondary" href="{{ url_for('edit_expense', eid=e.id) }}">Edit</a>
                  <form method="POST" action="{{ url_for('delete_expense', eid=e.id) }}" style="display:inline">
                    <button class="btn btn-sm btn-outline-danger" type="submit">Delete</button>
                  </form>
                </td>
              </tr>
              {% else %}
              <tr><td colspan="6" class="text-center small-muted">No expenses yet</td></tr>
              {% endfor %}
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </div>

  <div class="col-lg-4">
    <div class="card shadow-sm">
      <div class="card-body">
        <h5 class="card-title">Monthly Summary</h5>
        <canvas id="summaryChart" width="400" height="300"></canvas>
        <div class="small-muted mt-2">Last 6 months</div>
      </div>
    </div>

    <div class="card mt-3 shadow-sm">
      <div class="card-body">
        <h5 class="card-title">Quick Tips</h5>
        <ul class="small-muted">
          <li>Use categories to analyze spending.</li>
          <li>Export CSV for external reports.</li>
          <li>Keep notes for receipts and references.</li>
        </ul>
      </div>
    </div>
  </div>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<script>
const summaryData = {
  labels: {{ [m for m,_ in summary] | tojson }},
  datasets: [{
    label: 'Total ($)',
    data: {{ [t for _,t in summary] | tojson }},
    backgroundColor: 'rgba(54,162,235,0.2)',
    borderColor: 'rgba(54,162,235,1)',
    borderWidth: 2,
    fill: true,
    tension: 0.3
  }]
};

const ctx = document.getElementById('summaryChart');
new Chart(ctx, {
  type: 'line',
  data: summaryData,
  options: {
    responsive: true,
    scales: {
      y: { beginAtZero: true }
    }
  }
});
</script>
"""

EDIT_HTML = """
<div class="row justify-content-center">
  <div class="col-md-8">
    <div class="card shadow-sm">
      <div class="card-body">
        <h4 class="card-title">Edit Expense</h4>
        <form method="POST">
          <div class="mb-3">
            <label class="form-label">Title</label>
            <input name="title" class="form-control" value="{{ expense.title }}" required>
          </div>
          <div class="mb-3">
            <label class="form-label">Amount</label>
            <input name="amount" class="form-control" value="{{ expense.amount }}" required>
          </div>
          <div class="mb-3">
            <label class="form-label">Category</label>
            <input name="category" class="form-control" value="{{ expense.category }}">
          </div>
          <div class="mb-3">
            <label class="form-label">Date</label>
            <input name="date" type="date" class="form-control" value="{{ expense.date }}">
          </div>
          <div class="mb-3">
            <label class="form-label">Notes</label>
            <textarea name="notes" class="form-control">{{ expense.notes }}</textarea>
          </div>
          <button class="btn btn-primary">Save</button>
          <a class="btn btn-link" href="{{ url_for('dashboard') }}">Cancel</a>
        </form>
      </div>
    </div>
  </div>
</div>
"""

# ------------------------------
# Jinja globals
# ------------------------------
app.jinja_env.globals.update(current_user=current_user, datetime=datetime)

# ------------------------------
# Run
# ------------------------------
if __name__ == "__main__":
    app.run(debug=True)
