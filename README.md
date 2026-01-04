# Apex-Task-1
Great 👍
Based on **Task-1: Basics of Web Development** from your ApexPlanet internship, below is a **complete, ready-to-run project** that fulfills **all objectives**:

✔ Simple webpage using **HTML**
✔ Styled using **CSS**
✔ Basic **JavaScript interactivity** (button → alert)

You can submit this confidently.

---

## 📁 Project Structure

Create a folder (for example: `Task1_WebBasics`) and inside it create these files:

```
Task1_WebBasics/
│
├── index.html
├── style.css
└── script.js
```

---

## 1️⃣ `index.html` (HTML – Structure)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Basics of Web Development - Task 1</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Basics of Web Development</h1>
        <p>Task 1 - ApexPlanet Internship</p>
    </header>

    <main>
        <section>
            <h2>About This Page</h2>
            <p>
                This webpage is created as part of Task 1 of the ApexPlanet Internship.
                It demonstrates basic usage of HTML, CSS, and JavaScript.
            </p>
        </section>

        <section>
            <h2>Technologies Used</h2>
            <ul>
                <li>HTML – Structure of the webpage</li>
                <li>CSS – Styling and layout</li>
                <li>JavaScript – Interactivity</li>
            </ul>
        </section>

        <section>
            <h2>Useful Link</h2>
            <p>
                Learn more about web development at
                <a href="https://developer.mozilla.org/" target="_blank">
                    MDN Web Docs
                </a>
            </p>
        </section>

        <section>
            <h2>JavaScript Interaction</h2>
            <button onclick="showMessage()">Click Me</button>
        </section>
    </main>

    <footer>
        <p>© 2026 ApexPlanet Software Pvt Ltd</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
```

---

## 2️⃣ `style.css` (CSS – Styling)

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f2f7f6;
    color: #333;
}

header {
    background-color: #1e7f74;
    color: white;
    padding: 20px;
    text-align: center;
}

main {
    padding: 20px;
}

section {
    background-color: white;
    margin-bottom: 20px;
    padding: 15px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

h2 {
    color: #1e7f74;
}

button {
    padding: 10px 20px;
    background-color: #1e7f74;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background-color: #155f57;
}

footer {
    text-align: center;
    padding: 10px;
    background-color: #1e7f74;
    color: white;
}
```

---

## 3️⃣ `script.js` (JavaScript – Interactivity)

```javascript
function showMessage() {
    alert("Hello! You clicked the button. JavaScript is working!");
}
```

---

## ✅ How This Meets Task-1 Requirements

### ✔ Objective

* Learned and applied **HTML, CSS, and JavaScript**

### ✔ Step 1: HTML

* Headings ✔
* Paragraphs ✔
* Links ✔
* Button ✔

### ✔ Step 2: CSS

* Colors ✔
* Fonts ✔
* Spacing ✔
* Layout ✔

### ✔ Step 3: JavaScript

* Button click interaction ✔
* Alert message ✔

---

## 📌 How to Run

1. Open the folder
2. Double-click `index.html`
3. Click the **“Click Me”** button to test JavaScript
