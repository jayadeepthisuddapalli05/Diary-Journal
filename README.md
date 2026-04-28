# 📝 Diary Journal Application

A full-stack web application that allows users to register, log in, and record their daily experiences as personal journal entries.

---

## 🚀 Features

* 🔐 User Registration & Login (secure password hashing using bcrypt)
* 📝 Create daily journal entries
* 📖 View all your posts in a personalized feed
* 🔍 View full post details on a dedicated page
* 🗑️ Delete posts from your feed
* 💾 Local storage support for quick UI updates
* 🎨 Clean UI using Bootstrap and custom CSS

---

## 🛠️ Tech Stack

### Frontend

* HTML, CSS, JavaScript
* Bootstrap 5
* Google Fonts (Comfortaa)

### Backend

* Node.js
* Express.js
* MySQL
* bcrypt (for password hashing)
* CORS

---

## 📂 Project Structure

```
📁 project-root
│
├── 📁 frontend
│   ├── Login.html / Login.css
│   ├── Registration.html / Registration.css
│   ├── FeedPage.html / FeedPage.css
│   ├── Post.html / Post.css
│   ├── DedicatedPage.html / DedicatedPage.css
│
├── 📁 backend
│   ├── index.js
│   ├── package.json
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone https://github.com/your-username/diary-journal-app.git
cd diary-journal-app
```

---

### 2️⃣ Backend Setup

Install dependencies:

```bash
npm install
```

Start server:

```bash
node index.js
```

The backend runs on:

```
http://localhost:3000
```

---

### 3️⃣ Database Setup (MySQL)

Create a database:

```sql
CREATE DATABASE daycontent;
```

Create tables:

```sql
CREATE TABLE Users (
    ID INT AUTO_INCREMENT PRIMARY KEY,
    EmailID VARCHAR(255),
    HashedPassword VARCHAR(255)
);

CREATE TABLE Posts (
    ID INT AUTO_INCREMENT PRIMARY KEY,
    UserID INT,
    postTitle TEXT,
    postDescrition TEXT
);
```

⚠️ Update your DB credentials inside `index.js` if needed 

---

### 4️⃣ Frontend Setup

* Open `Login.html` in browser
  OR
* Use VS Code Live Server (recommended)

---

## 🔄 How It Works

* Users register → credentials stored securely in database
* Login validates password using bcrypt
* User ID stored in localStorage
* Posts are:

  * Stored in MySQL (backend)
  * Also cached in localStorage for fast UI rendering
* Feed page filters posts by logged-in user 
* Dedicated page displays full post details using query parameters 

---

## 📸 Screens / Pages

* Login Page
* Registration Page
* Feed Page (All posts)
* Create Post Page
* Dedicated Post View Page

---

## ⚠️ Notes / Improvements

* ❌ No authentication tokens (JWT) yet
* ❌ SQL queries are not parameterized (risk of SQL injection)
* ❌ No backend validation for inputs
* ❌ No deployment setup yet

---

## 💡 Future Enhancements

* Add JWT authentication
* Add edit post feature
* Add cloud database (AWS / MongoDB Atlas)
* Deploy using Vercel / Render
* Add profile page

---

## 👨‍💻 Author

Deepthi Suddapalli

---

## 📜 License

This project is licensed under the MIT License.
