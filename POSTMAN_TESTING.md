# Postman Testing Guide for Email OTP Authentication

## Prerequisites

1. **Start the server**: Make sure your Node.js server is running on `http://localhost:3000`
2. **MongoDB**: Ensure MongoDB is running locally
3. **SMTP Configuration**: Configure your `.env` file with valid SMTP credentials

## Postman Collection Setup

### Base URL
Set up an environment variable in Postman:
- Variable: `base_url`
- Value: `http://localhost:3000`

## Test Scenarios

### 1. Request OTP - Success Case

**Method**: `POST`
**URL**: `{{base_url}}/auth/request-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{
  "email": "test@example.com"
}
```

**Expected Response** (200 OK):
```json
{
  "message": "OTP sent successfully",
  "email": "test@example.com",
  "expiresIn": 300
}
```

### 2. Request OTP - Invalid Email

**Method**: `POST`
**URL**: `{{base_url}}/auth/request-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{
  "email": "invalid-email"
}
```

**Expected Response** (400 Bad Request):
```json
{
  "error": "Valid email is required"
}
```

### 3. Request OTP - Missing Email

**Method**: `POST`
**URL**: `{{base_url}}/auth/request-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{}
```

**Expected Response** (400 Bad Request):
```json
{
  "error": "Valid email is required"
}
```

### 4. Verify OTP - Success Case

**Method**: `POST`
**URL**: `{{base_url}}/auth/verify-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{
  "email": "test@example.com",
  "otp": "123456"
}
```
*Note: Replace "123456" with the actual OTP received in your email*

**Expected Response** (200 OK):
```json
{
  "message": "OTP verified successfully",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "email": "test@example.com",
    "verified": true
  }
}
```

### 5. Verify OTP - Invalid OTP

**Method**: `POST`
**URL**: `{{base_url}}/auth/verify-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{
  "email": "test@example.com",
  "otp": "000000"
}
```

**Expected Response** (400 Bad Request):
```json
{
  "error": "Invalid OTP",
  "remainingAttempts": 4
}
```

### 6. Verify OTP - Expired OTP

Wait for 5+ minutes after requesting OTP, then:

**Method**: `POST`
**URL**: `{{base_url}}/auth/verify-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{
  "email": "test@example.com",
  "otp": "123456"
}
```

**Expected Response** (400 Bad Request):
```json
{
  "error": "OTP has expired"
}
```

### 7. Verify OTP - No OTP Found

**Method**: `POST`
**URL**: `{{base_url}}/auth/verify-otp`
**Headers**:
```
Content-Type: application/json
```
**Body** (raw JSON):
```json
{
  "email": "nonexistent@example.com",
  "otp": "123456"
}
```

**Expected Response** (404 Not Found):
```json
{
  "error": "OTP not found or expired"
}
```

### 8. Test Protected Route (Optional)

First, get a valid JWT token from step 4, then:

**Method**: `GET`
**URL**: `{{base_url}}/protected-endpoint`
**Headers**:
```
Authorization: Bearer YOUR_JWT_TOKEN_HERE
Content-Type: application/json
```

### 9. Health Check

**Method**: `GET`
**URL**: `{{base_url}}/health`

**Expected Response** (200 OK):
```json
{
  "status": "OK",
  "timestamp": "2024-01-01T12:00:00.000Z"
}
```

## Rate Limiting Tests

### 10. Test OTP Request Rate Limiting

Make 6 consecutive requests to `/auth/request-otp` with the same email within 15 minutes.

**Expected**: The 6th request should return:
```json
{
  "error": "Too many OTP requests, please try again later."
}
```

### 11. Test OTP Verification Rate Limiting

Make 11 consecutive requests to `/auth/verify-otp` within 15 minutes.

**Expected**: The 11th request should return:
```json
{
  "error": "Too many verification attempts, please try again later."
}
```

### 12. Test Attempt Limiting

1. Request an OTP
2. Make 5 verification attempts with wrong OTP
3. On the 5th attempt, you should get:
```json
{
  "error": "Maximum verification attempts exceeded"
}
```

## Postman Environment Variables

Create these environment variables in Postman for easier testing:

| Variable | Value | Description |
|----------|-------|-------------|
| `base_url` | `http://localhost:3000` | Server base URL |
| `test_email` | `your-test@email.com` | Test email address |
| `jwt_token` | `{{token}}` | Store JWT token from verification |

## Postman Collection JSON

You can import this collection into Postman:

```json
{
  "info": {
    "name": "Email OTP Authentication",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Request OTP",
      "request": {
        "method": "POST",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          }
        ],
        "body": {
          "mode": "raw",
          "raw": "{\n  \"email\": \"{{test_email}}\"\n}"
        },
        "url": {
          "raw": "{{base_url}}/auth/request-otp",
          "host": ["{{base_url}}"],
          "path": ["auth", "request-otp"]
        }
      }
    },
    {
      "name": "Verify OTP",
      "request": {
        "method": "POST",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          }
        ],
        "body": {
          "mode": "raw",
          "raw": "{\n  \"email\": \"{{test_email}}\",\n  \"otp\": \"123456\"\n}"
        },
        "url": {
          "raw": "{{base_url}}/auth/verify-otp",
          "host": ["{{base_url}}"],
          "path": ["auth", "verify-otp"]
        }
      }
    },
    {
      "name": "Health Check",
      "request": {
        "method": "GET",
        "url": {
          "raw": "{{base_url}}/health",
          "host": ["{{base_url}}"],
          "path": ["health"]
        }
      }
    }
  ]
}
```

## Testing Workflow

1. **Start Server**: `npm start`
2. **Test Health**: Verify server is running
3. **Request OTP**: Use your real email address
4. **Check Email**: Get the 6-digit OTP from your inbox
5. **Verify OTP**: Use the received OTP within 5 minutes
6. **Save JWT**: Copy the token for authenticated requests
7. **Test Edge Cases**: Try invalid inputs, expired OTPs, etc.

## Common Issues & Solutions

### SMTP Errors
- **Error**: "Failed to send OTP email"
- **Solution**: Check your SMTP credentials in `.env` file

### MongoDB Connection
- **Error**: "MongoDB connection error"
- **Solution**: Ensure MongoDB is running on `mongodb://localhost:27017`

### Rate Limiting
- **Error**: "Too many requests"
- **Solution**: Wait 15 minutes or restart server to reset limits

### JWT Errors
- **Error**: "Invalid or expired token"
- **Solution**: Request new OTP and verify to get fresh token