# Feature Specification: Internal Kudos System

## 1. Overview & Objective
An internal employee portal feature that fosters workplace appreciation by allowing colleagues to publicly recognize and praise one another, complete with administrative content moderation capabilities.

---

## 2. Requirements & User Stories

### User Story 1: Sending Kudos
* **As a** regular employee,
* **I want to** select a colleague from a list, write a short message of appreciation, and submit it,
* **So that** I can recognize their hard work and contributions.

### User Story 2: Public Dashboard Feed
* **As an** employee,
* **I want to** view a public feed on the main dashboard showing all recently submitted kudos,
* **So that** I can see what positive recognition is happening across the company.

### User Story 3: Content Moderation (Added Requirement)
* **As an** administrator,
* **I want to** be able to hide or delete inappropriate kudos messages,
* **So that** a professional, safe, and respectful environment is maintained on the platform.

---

## 3. Technical Design & Architecture

### Database Schema

#### `users` Table
* `id` (Integer, Primary Key)
* `name` (String)
* `email` (String)

#### `kudos` Table (Updated with Moderation Field)
* `id` (Integer, Primary Key)
* `sender_id` (Integer, Foreign Key to users.id)
* `recipient_id` (Integer, Foreign Key to users.id)
* `message` (Text)
* `timestamp` (DateTime)
* `is_visible` (Boolean, default: `true`) — *Added to support content moderation.*

---

## 4. Implementation Code

### Backend Application (`app.py`)
```python
from flask import Flask, render_template, request, redirect, url_for, flash
from datetime import datetime

app = Flask(__name__)
app.secret_key = "supersecretkey"

# Mock Database for Demonstration
users = [
    {"id": 1, "name": "Alice Smith"},
    {"id": 2, "name": "Bob Jones"},
    {"id": 3, "name": "Charlie Brown"}
]

kudos_list = [
    {
        "id": 1,
        "sender_id": 1,
        "recipient_id": 2,
        "message": "Thanks for helping me fix that bug yesterday!",
        "timestamp": "2026-06-06 10:00:00",
        "is_visible": True
    }
]

@app.route("/")
def dashboard():
    # Only show visible kudos on the public feed
    visible_kudos = [k for k in kudos_list if k["is_visible"]]
    # Enrich with user names
    enriched_kudos = []
    for k in visible_kudos:
        sender = next((u["name"] for u in users if u["id"] == k["sender_id"]), "Unknown")
        recipient = next((u["name"] for u in users if u["id"] == k["recipient_id"]), "Unknown")
        enriched_kudos.append({
            **k,
            "sender_name": sender,
            "recipient_name": recipient
        })
    return render_template("dashboard.html", kudos=enriched_kudos, users=users)

@app.route("/send", methods=["POST"])
def send_kudos():
    sender_id = int(request.form.get("sender_id"))
    recipient_id = int(request.form.get("recipient_id"))
    message = request.form.get("message")
    
    if sender_id == recipient_id:
        flash("You cannot send kudos to yourself!")
        return redirect(url_for("dashboard"))
        
    new_kudo = {
        "id": len(kudos_list) + 1,
        "sender_id": sender_id,
        "recipient_id": recipient_id,
        "message": message,
        "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "is_visible": True
    }
    kudos_list.append(new_kudo)
    flash("Kudos sent successfully!")
    return redirect(url_for("dashboard"))

@app.route("/admin/moderate/<int:kudo_id>", methods=["POST"])
def moderate_kudo(kudo_id):
    action = request.form.get("action") # 'hide' or 'delete'
    for k in kudos_list:
        if k["id"] == kudo_id:
            if action == "hide":
                k["is_visible"] = False
            elif action == "delete":
                kudos_list.remove(k)
    return redirect(url_for("dashboard"))

if __name__ == "__main__":
    app.run(debug=True)