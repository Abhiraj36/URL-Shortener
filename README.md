<h1 align="center">URL Shortener ✂️🔗</h1>

<p align="center">
  A simple and powerful URL shortening service built with Node.js
</p>

<p align="center">
  Turn long links into short, shareable URLs 🚀
</p>

---

## 🧠 What this Project Does

A URL Shortener converts long, complex URLs into short and shareable links.

When a user submits a long URL, the system generates a small unique code.  
Visiting the short link redirects to the original URL.

This demonstrates how real-world services like Bitly or TinyURL work using Node.js and Express.

---

## 📌 Features

- ✂️ Convert long URLs into short links  
- 🔗 Redirect users using short URLs  
- ⚡ Fast backend routing using Express  
- 🗄️ Database-backed URL storage  
- 🧩 Clean and scalable Node.js architecture  

---

## 🛠 Tech Stack

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" width="45" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" width="45" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/express/express-original.svg" width="45" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original.svg" width="45" />
</p>

---

## 📂 Project Structure

```text
URL-Shortener/
│
├── controllers/
│   └── urlController.js        # Logic for creating & redirecting short URLs
├── routes/
│   └── urlRoutes.js            # API & redirect routes
├── models/
│   └── urlModel.js             # Database schema for URLs
├── config/
│   └── connect.js              # Database connection
├── index.js                    # Main server entry point
├── package.json                # Project metadata & dependencies
├── package-lock.json           # Dependency lock file
├── .gitignore                  # Files ignored by Git
└── README.md                   # Project documentation


