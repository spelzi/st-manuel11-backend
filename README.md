# 📩 Portfolio Backend – Contact Form API

This is the **backend server** for my portfolio website.  
It handles sending contact form messages securely using **Node.js, Express, and Nodemailer**.

---

## 🚀 Features

- REST API built with **Express.js**
- Handles **contact form submissions** from the frontend
- Uses **Nodemailer** to send emails
- Secrets stored in `.env` file (**not committed to GitHub**)
- CORS enabled to allow frontend requests

---

## 🛠️ Tech Stack

- Node.js
- Express.js
- Nodemailer
- dotenv
- CORS

---

## ⚙️ Setup Instructions

### 1. Clone the repository

````bash
git clone https://github.com/your-username/st-manuel11-backend.git
`cd st-manuel11-backend`

## 2. Install dependencies

`npm install``

## 3. Create a .env file in the project root
```env
EMAIL_USER=youremail@gmail.com
EMAIL_PASS=your16charapppassword
PORT=5000

⚠️ Important: Use a Gmail App Password, not your normal Gmail password.
👉  [How to generate a Gmail App Password](https://support.google.com/mail/answer/185833?hl=en)


## 4. Run the server

For development (with auto-reload using nodemon):
`npm run dev`

For production:
`npm start`



#📡 API Endpoints

##POST /send-email

Send a contact form submission.

##Request body (JSON):
```{
  "from_name": "John Doe",
  "from_email": "johndoe@example.com",
  "message": "Hello, I am interested in your services!"
}
````

##Response (success):

````{
  "success": true,
  "message": "Email sent successfully!"
}

##Response (error):
```{
  "error": "Failed to send email"
}


#🔒 Security Notes
	•	.env file is listed in .gitignore → secrets are not exposed.
	•	On deployment (e.g. Render, Railway, Vercel), set environment variables in the dashboard.

⸻

#📜 License

MIT License © 2025 [Emmanuel Chidiebube Uzor]

---

````
