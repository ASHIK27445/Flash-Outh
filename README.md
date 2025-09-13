# Project Overview: Simple Flask User Authentication System with Email Verification

## Project Description
This is a Flask-based web application that provides a complete user authentication system with email verification using OTP (One-Time Password) codes. The system allows users to register, verify their email addresses, log in, and access a protected dashboard.

---

## Key Features

### 1. User Authentication
- **User Registration:** Users can create accounts with username, email, and password  
- **Secure Password Storage:** Passwords are hashed using Werkzeug's security utilities  
- **User Login:** Registered users can authenticate with their credentials  
- **Session Management:** Maintains user sessions after successful login  
- **Logout Functionality:** Users can securely end their sessions  

### 2. Email Verification System
- **OTP Generation:** Creates 6-digit verification codes  
- **Email Delivery:** Sends OTP codes to users via email (with multiple fallback methods)  
- **Time-based Expiration:** OTP codes expire after 5 minutes  
- **OTP Validation:** Verifies submitted codes against the database  
- **Resend Capability:** Users can request new OTP codes if needed  

### 3. Database Structure
- **Users Table:** Stores user credentials and verification status  
- **OTPs Table:** Manages OTP codes with expiration timestamps  
- **Automatic Cleanup:** Regularly removes expired OTP codes  

### 4. Email Integration
- **Dual Email Systems:** Uses Flask-Mail with a fallback to direct SMTP  
- **Multiple Email Templates:**  
  - OTP verification emails  
  - Account verification success notifications  
- **Gmail Integration:** Configured to use Gmail's SMTP server  

### 5. Security Features
- **Password Hashing:** Uses industry-standard bcrypt hashing  
- **Session Management:** Secure session handling with secret key  
- **Input Validation:** Basic validation for user inputs  
- **SQL Injection Protection:** Uses parameterized queries  

---

## Technical Architecture

### Backend Framework
- **Flask:** Lightweight Python web framework  
- **Jinja2 Templating:** For rendering HTML pages  

### Database
- **SQLite:** Lightweight file-based database  
- **Context Managers:** Proper database connection handling  

### Email Services
- **Primary:** Flask-Mail extension  
- **Fallback:** Direct SMTPlib implementation  

### Security
- **Werkzeug Security:** For password hashing and verification  
- **Session Management:** Flask sessions with secret key  

# Flask User Authentication with Email Verification

## File Structure
```
app.py                 # Main application file
templates/             # HTML templates
  ├── index.html       # Home page
  ├── register.html    # Registration form
  ├── login.html       # Login form
  ├── verify.html      # OTP verification form
  ├── resend_otp.html  # OTP resend form
  └── dashboard.html   # Protected user dashboard
users.db               # SQLite database (created automatically)
```

---

## Workflow
1. **Registration:** User fills out form → Account created → OTP sent via email  
2. **Verification:** User enters OTP → Account marked as verified → Success email sent  
3. **Login:** User enters credentials → Redirect to dashboard if verified  
4. **Dashboard Access:** Protected area only accessible to authenticated users  

---

## Configuration
- **Secret Key:** Used for session management  
- **Gmail SMTP Credentials:** For email services  
- **SQLite Database:** Automatically creates required tables  

---

## Testing Routes
- `/test-email` → Tests email delivery functionality  
- `/test-verification-email` → Tests verification success emails  

---

## Error Handling
- Comprehensive error handling for database operations  
- Email delivery fallback mechanisms  
- User-friendly flash messages for various scenarios  


# How Each Part of app.py Works
## 1. Imports & Setup
```py
from flask import Flask, render_template, request, redirect, url_for, flash, session
from flask_mail import Mail, Message
import sqlite3
import os
import random
import string
from datetime import datetime, timedelta
from werkzeug.security import generate_password_hash, check_password_hash
from contextlib import contextmanager
import smtplib
from email.mime.text import MIMEText
```
- Flask: Main web framework
- Flask-Mail: For sending emails
- sqlite3: Database operations
- werkzeug.security: Password hashing/checking
- contextmanager: For clean database connections

## 2. App Configuration
```py
app = Flask(__name__)
app.secret_key = 'your-secret-key-here-change-in-production'

# Email configuration
app.config['MAIL_SERVER'] = 'smtp.gmail.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'your-email@gmail.com'
app.config['MAIL_PASSWORD'] = 'your-app-password'
app.config['MAIL_DEFAULT_SENDER'] = 'example@gmail.com'
```
- secret_key: Encrypts session data
-Email config: Sets up Gmail SMTP details

## 3. Database Connection Manager
```py
@contextmanager
def get_db_connection():
    conn = sqlite3.connect('users.db', timeout=30)
    conn.row_factory = sqlite3.Row  # Results as dictionaries
    try:
        yield conn  # Give connection to code that needs it
    finally:
        conn.close()  # Always close connection
```
- Why: Prevents database leaks, ensures proper cleanup
- row_factory: Makes results easier to work with

- In this code, yield is used to temporarily give the database connection (conn) to the part of the program that needs it, almost like saying, “Here, use this connection for a while.” The finally block ensures that no matter what happens—whether the code using the connection runs successfully or throws an error—the connection is always closed afterward. So, yield hands over the connection, and finally makes sure it’s cleaned up safely.

## 4. Database Initialization
```py
def init_db():
    with get_db_connection() as conn:
        c = conn.cursor()
        c.execute('''CREATE TABLE IF NOT EXISTS users
                     (id INTEGER PRIMARY KEY AUTOINCREMENT,
                     username TEXT UNIQUE NOT NULL,
                     email TEXT UNIQUE NOT NULL,
                     password TEXT NOT NULL,
                     is_verified INTEGER DEFAULT 0)''')
        
        c.execute('''CREATE TABLE IF NOT EXISTS otps
                     (id INTEGER PRIMARY KEY AUTOINCREMENT,
                     email TEXT NOT NULL,
                     otp_code TEXT NOT NULL,
                     created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
                     expires_at TIMESTAMP NOT NULL)''')
        
        conn.commit()  # Save changes
```
- Creates 2 tables: Users and OTPs

- UNIQUE: Prevents duplicate usernames/emails

- is_verified: 0 = not verified, 1 = verified

## 5. OTP Generation & Validation
```py
def generate_otp(length=6):
    return ''.join(random.choices(string.digits, k=length))

def is_otp_valid(email, otp_code):
    # Check if OTP exists and isn't expired
    with get_db_connection() as conn:
        c = conn.cursor()
        c.execute("SELECT expires_at FROM otps WHERE email = ? AND otp_code = ?", 
                  (email, otp_code))
        result = c.fetchone()
        
        if result:
            expires_at = parse_datetime(result['expires_at'])
            return datetime.now() < expires_at  # True if not expired
    return False
```
- generate_otp: Creates random 6-digit code
- is_otp_valid: Checks if code matches and is still valid

## 6. Email Sending Functions
```py
def send_otp_email(to_email, otp_code):
    try:
        # Try Flask-Mail first
        msg = Message('Your Verification Code', recipients=[to_email])
        msg.body = f"Your verification code is: {otp_code}"
        mail.send(msg)
        return True
    except Exception as e:
        # Fallback to direct SMTP
        return send_email_directly(to_email, "Your Verification Code", f"Your code: {otp_code}")
```
- Two methods: Flask-Mail (easier) and direct SMTP (backup)

- Fallback: If one method fails, try the other

## 7. Routes Explained
### Registration Route (/register)
```py 
@app.route('/register', methods=['GET', 'POST'])
def register():
    if request.method == 'POST':
        # 1. Get form data
        username = request.form['username']
        email = request.form['email']
        password = request.form['password']
        hashed_password = generate_password_hash(password)  # Hash password!
        
        # 2. Try to save to database
        try:
            with get_db_connection() as conn:
                c = conn.cursor()
                c.execute("INSERT INTO users (username, email, password) VALUES (?, ?, ?)",
                         (username, email, hashed_password))
                conn.commit()
            
            # 3. Generate and send OTP
            otp_code = generate_otp()
            expires_at = datetime.now() + timedelta(minutes=5)
            
            # Save OTP to database
            with get_db_connection() as conn:
                c = conn.cursor()
                c.execute("INSERT INTO otps (email, otp_code, expires_at) VALUES (?, ?, ?)",
                         (email, otp_code, expires_at))
                conn.commit()
            
            # 4. Send email and redirect
            send_otp_email(email, otp_code)
            session['verify_email'] = email  # Remember which user we're verifying
            flash('Registration successful! Check email for verification code.', 'success')
            return redirect(url_for('verify_otp'))
```
Step-by-step: Get data → Hash password → Save user → Generate OTP → Save OTP → Send email → Redirect

### Verification Route (/verify)
```py
@app.route('/verify', methods=['GET', 'POST'])
def verify_otp():
    if 'verify_email' not in session:
        return redirect(url_for('register'))  # Can't verify without registering first
    
    email = session['verify_email']
    
    if request.method == 'POST':
        otp_code = request.form['otp']
        
        if is_otp_valid(email, otp_code):  # Check if OTP is good
            # Mark user as verified
            with get_db_connection() as conn:
                c = conn.cursor()
                c.execute("UPDATE users SET is_verified = 1 WHERE email = ?", (email,))
                conn.commit()
            
            # Clean up OTP
            with get_db_connection() as conn:
                c = conn.cursor()
                c.execute("DELETE FROM otps WHERE email = ?", (email,))
                conn.commit()
            
            flash('Email verified successfully! You can now login.', 'success')
            return redirect(url_for('login'))
        else:
            flash('Invalid or expired OTP code.', 'danger')
```
Step-by-step: Check session → Get OTP input → Validate OTP → Verify user → Delete OTP → Redirect

### Login Route (/login)
```py
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        username = request.form['username']
        password = request.form['password']
        
        with get_db_connection() as conn:
            c = conn.cursor()
            c.execute("SELECT * FROM users WHERE username = ?", (username,))
            user = c.fetchone()
        
        if user and check_password_hash(user['password'], password):
            if user['is_verified']:  # Check if verified
                session['user_id'] = user['id']  # Create session
                session['username'] = user['username']
                flash('Login successful!', 'success')
                return redirect(url_for('dashboard'))
            else:
                flash('Please verify your email first.', 'warning')
                return redirect(url_for('verify_otp'))
        else:
            flash('Invalid username or password.', 'danger')
```
Step-by-step: Get credentials → Find user → Check password → Check verification → Create session → Redirect

## 8. Automatic Cleanup
```py
@app.before_request
def before_request():
    try:
        cleanup_expired_otps()  # Runs before each request
    except Exception as e:
        print(f"Cleanup error: {e}")  # Don't crash if cleanup fails

def cleanup_expired_otps():
    with get_db_connection() as conn:
        c = conn.cursor()
        c.execute("DELETE FROM otps WHERE expires_at < datetime('now')")
        conn.commit()
```
- before_request: Runs before every page load
- Cleanup: Removes expired OTPs to keep database clean

# Key Learning Points for Functions

## Example Function: `get_db_connection()`

### What it does (Purpose)
- Establishes a connection to the SQLite database (`users.db`).
- Ensures the connection is properly closed after use.
- Returns database rows as dictionaries for easier access.

### How it works (Step-by-Step)
1. `conn = sqlite3.connect('users.db', timeout=30)`  
   - Opens a connection to the `users.db` database.
   - Sets a timeout of 30 seconds to wait if the database is busy.
2. `conn.row_factory = sqlite3.Row`  
   - Ensures query results are returned as dictionaries, not tuples.
3. `yield conn`  
   - Temporarily gives control of the connection to the code block using this function.
   - This is part of a **context manager** that allows safe usage of resources.
4. `finally: conn.close()`  
   - Guarantees that the database connection is closed after use, even if an error occurs.

### Why it's important (Security/Functionality)
- Prevents database connection leaks (which can crash your app).
- Provides a safe, reusable pattern for working with databases.
- Using a context manager ensures predictable cleanup, improving security and stability.

---

## Common Patterns

### Database Operations
- **Always use with `get_db_connection()`**:
  ```python
  with get_db_connection() as conn:
      users = conn.execute('SELECT * FROM users').fetchall()
