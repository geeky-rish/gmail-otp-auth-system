# Email OTP Authentication System

Production-ready Email OTP authentication system built with Node.js, Express, MongoDB, and Nodemailer.

## Features

- Email-based OTP authentication
- Secure OTP hashing with bcrypt
- 5-minute OTP expiration
- Maximum 5 verification attempts per OTP
- One active OTP per email address
- JWT token generation after successful verification
- Rate limiting for security
- Generic SMTP configuration
- Production-ready error handling

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Copy `.env.example` to `.env` and configure your environment variables:
   ```bash
   cp .env.example .env
   ```

4. Update the `.env` file with your configuration:
   - MongoDB connection string
   - SMTP server details
   - JWT secret key

5. Start MongoDB locally or ensure your MongoDB instance is running

6. Start the server:
   ```bash
   npm start
   ```
   
   For development with auto-reload:
   ```bash
   npm run dev
   ```

## API Endpoints

### POST /auth/request-otp
Request an OTP to be sent to the specified email address.

**Request Body:**
```json
{
  "email": "user@example.com"
}
```

**Response:**
```json
{
  "message": "OTP sent successfully",
  "email": "user@example.com",
  "expiresIn": 300
}
```

### POST /auth/verify-otp
Verify the OTP and receive a JWT token.

**Request Body:**
```json
{
  "email": "user@example.com",
  "otp": "123456"
}
```

**Response:**
```json
{
  "message": "OTP verified successfully",
  "token": "jwt-token-here",
  "user": {
    "email": "user@example.com",
    "verified": true
  }
}
```

## Environment Variables

- `PORT`: Server port (default: 3000)
- `MONGODB_URI`: MongoDB connection string
- `JWT_SECRET`: Secret key for JWT signing
- `SMTP_SERVER`: SMTP server hostname
- `SMTP_PORT`: SMTP server port
- `SMTP_USER`: SMTP username
- `SMTP_PASSWORD`: SMTP password
- `FROM_EMAIL`: Sender email address
- `FROM_NAME`: Sender name

## Security Features

- Rate limiting on OTP requests and verification
- OTP hashing with bcrypt (never stored in plain text)
- JWT tokens with expiration
- Input validation and sanitization
- Helmet.js for security headers
- CORS protection
- Attempt limiting (max 5 per OTP)

## Project Structure

```
├── models/
│   └── Otp.js              # MongoDB OTP schema
├── routes/
│   └── auth.js             # Authentication routes
├── utils/
│   ├── emailTransporter.js # Email sending utility
│   ├── otpGenerator.js     # OTP generation utility
│   └── jwtUtils.js         # JWT utilities
├── middleware/
│   └── auth.js             # Authentication middleware
├── server.js               # Express server setup
├── package.json            # Dependencies and scripts
├── .env.example            # Environment variables template
└── README.md               # This file
```