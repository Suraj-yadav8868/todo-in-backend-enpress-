# 📝 Todo Management REST API

A simple **Todo Management REST API** built using **Node.js** and **Express.js**. This project performs **CRUD operations** using a **JSON file** as file-based storage (no database).

---

## 🚀 Features

* Create a new Todo
* Get all Todos
* Get a Todo by ID
* Update an existing Todo
* Delete a Todo
* File-based storage using `todo.json`
* Clean and modular code structure

---

## 🛠️ Tech Stack

* **Node.js**
* **Express.js**
* **File System (fs)** for data storage
* **JSON** as database

---

## 📂 Project Structure

```
todo/
│
├── server.js        # Main server file
├── todo.js          # Todo routes (router)
├── todo.json        # JSON file (acts as database)
├── package.json     # Project metadata & dependencies
├── package-lock.json
└── README.md        # Project documentation
```

---

## 📦 Installation & Setup

1. **Clone / Download the project**
2. Open terminal in project folder
3. Install dependencies:

```bash
npm install
```

4. Start the server:

```bash
npm start
```

5. Server will run at:

```
http://localhost:1011
```

---

## 🔗 API Endpoints

### ➤ Get all todos

```
GET /todo
```

### ➤ Get todo by ID

```
GET /todo/:id
```

### ➤ Create new todo

```
POST /todo
```

**Request Body (JSON):**

```json
{
  "title": "Learn Node",
  "description": "Practice Express",
  "status": "pending",
  "dueDate": "2025-01-25"
}
```

### ➤ Update todo

```
PUT /todo/:id
```

### ➤ Delete todo

```
DELETE /todo/:id
```

---

## 🧠 How It Works

* All Todo data is stored in **todo.json** file
* Server reads data from file using `fs` module
* On every create/update/delete, file is updated
* Express handles routing and request/response

---

## ❌ Database Used

* ❌ MongoDB – Not used
* ❌ MySQL – Not used
* ✅ JSON File – Used as file-based storage

---

## 🗣️ Viva / Exam Explanation (Short)

> "This is a Todo Management REST API built using Node.js and Express. CRUD operations are implemented and data is stored in a JSON file instead of a database."

---

## 🔮 Future Improvements

* Add MongoDB / MySQL database
* Add authentication (login/signup)
* Add pagination & sorting
* Add frontend UI

---

## 👨‍💻 Author

* **Suraj Yadav**

---

## ✅ Conclusion

This project is ideal for learning **REST APIs**, **Express routing**, and **file-based data handling** in Node.js. Perfect for exams, practicals, and beginners 🚀
