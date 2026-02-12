# The Silent Server – Backend Debugging Assignment

This project fixes and completes a broken authentication API.  
The full authentication flow is now working successfully.

---

## Setup Instructions

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```

Server runs at:

```
http://localhost:3000
```

---

## Objective

The goal was to debug and complete the authentication flow so a user can:

1. Login and receive a `loginSessionId` and OTP  
2. Verify the OTP and receive a session cookie  
3. Exchange the session for a JWT access token  
4. Access a protected route using the JWT  

---

## Authentication Flow

### 1️. Login

**POST** `/auth/login`

```bash
curl -X POST http://localhost:3000/auth/login \
-H "Content-Type: application/json" \
-d '{"email":"your_email@example.com","password":"password123"}'
```

- Returns `loginSessionId`
- OTP is logged in the server console

---

### 2️. Verify OTP

```bash
curl -c cookies.txt -X POST http://localhost:3000/auth/verify-otp \
-H "Content-Type: application/json" \
-d '{"loginSessionId":"<loginSessionId>","otp":"<otp_from_logs>"}'
```

- Creates `cookies.txt`
- Sets `session_token`
- Returns `"OTP verified"`

---

### 3️. Generate Access Token

```bash
curl -b cookies.txt -X POST http://localhost:3000/auth/token
```

- Returns JWT `access_token`

---

### 4️. Access Protected Route

```bash
curl -H "Authorization: Bearer <access_token>" \
http://localhost:3000/protected
```

- Returns:
  - `"Access granted"`
  - User details
  - `success_flag`

---

## Tech Used

- Node.js
- Express.js
- JWT (jsonwebtoken)
- Cookie-based sessions
- Custom authentication middleware

---

## Notes

- Session expires in 2 minutes  
- JWT expires in 15 minutes  
- In-memory session storage is used  
- Success flag is generated based on the login email  

---

## Submission

This repository includes:

- Fixed backend code  
- `output.txt` containing terminal outputs of all 4 steps  
- Working authentication flow  

---

