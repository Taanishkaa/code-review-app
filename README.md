# 🛠 Code Review MERN Application

A MERN stack application that allows users to submit code and receive AI-generated code reviews powered by Google Gemini API.  
This project is designed to help developers improve code quality, detect issues, and follow best practices.

---

## 📌 Features
- Submit code snippets and get AI-powered reviews.
- Detect potential bugs, security risks, and performance bottlenecks.
- Suggestions for improving maintainability and scalability.
- Uses **Google Generative AI (Gemini)** for natural language analysis.
- Separate **Frontend** and **Backend** for clean architecture.

---

## 🏗 Tech Stack
**Frontend:**
- React (Vite)
- JavaScript
- CSS

**Backend:**
- Node.js
- Express.js
- Google Generative AI API
- dotenv for environment variables

---

## 📂 Folder Structure

Code_Review/
│── BackEnd/
│ ├── src/
│ │ ├── controllers/
│ │ ├── routes/
│ │ ├── services/
│ │ └── app.js
│ ├── .env
│ ├── package.json
│ └── server.js
│
│── FrontEnd/
│ ├── public/
│ ├── src/
│ ├── package.json
│ └── vite.config.js
│
└── README.md


---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/code-review-app.git
cd code-review-app

2️⃣ Backend Setup
cd BackEnd
npm install

Create a .env file in the BackEnd folder:
GOOGLE_GEMINI_KEY=your_api_key_here

Start the backend:
node server.js

3️⃣ Frontend Setup
cd ../FrontEnd
npm install
npm run dev

🚀 Usage

->Open the frontend in your browser.
->Paste your code into the input area.
->Click Get Review.
->Receive an AI-generated review with suggestions and improvements.

🛡 Security

->API keys and secrets are stored in .env (ignored by .gitignore).
->No sensitive data is pushed to GitHub.
