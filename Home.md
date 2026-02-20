from flask import Flask, render_template, request, redirect, url_for

app = Flask(__name__)

# Temporary user storage (for learning purpose only)
users = {}

@app.route("/")
def home():
    return render_template("index.html")

@app.route("/register", methods=["POST"])
def register():
    email = request.form["email"]
    password = request.form["password"]

    if email in users:
        return "User already exists!"
    
    users[email] = password
    return redirect(url_for("home"))

@app.route("/login", methods=["POST"])
def login():
    email = request.form["email"]
    password = request.form["password"]

    if email in users and users[email] == password:
        return redirect(url_for("dashboard"))
    
    return "Invalid Credentials!"

@app.route("/dashboard")
def dashboard():
    return render_template("dashboard.html")

if __name__ == "__main__":
    app.run(host='0.0.0.0', debug=True)

