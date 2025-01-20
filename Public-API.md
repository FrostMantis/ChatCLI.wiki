# API Documentation

## Overview
- **Script Name**: ChatCLI
- **Description**: Briefly describe the purpose of your API.
- **Base URLS**: 
  - `https://fortbow.duckdns.org:5000/`
  - `wss://fortbow.duckdns.org:8765/`

## Authentication
- **Type**: [e.g., None, API Key, Bearer Token]
- **Instructions**: [PLANNED]

## Endpoints

### 1. **Verify Connection**
- **URL**: `/verify-connection`  
- **Method**: `POST`, `GET`  
- **Description**: Verifies server connection and checks client version.

**Request**:  
- **Payload**:  
  ```json
  {
    "version": "post-alpha-dev-build"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Hello World!"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Invalid request!"
  }
  ```

- **Error (405 Method Not Allowed)**  
  ```json
  {
    "error": "Unsupported HTTP method!"
  }
  ```

---

### 2. **Register**
- **URL**: `/register`  
- **Method**: `POST`  
- **Description**: Registers a new user with a username, password, and email.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "password": "Password123!",
    "email": "user@example.com"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Email sent successfully"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Username and password are required"
  }
  ```

---

### 3. **Resend Email**
- **URL**: `/resend-email`  
- **Method**: `POST`  
- **Description**: Resends the email verification token to the user's email address.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "email_token": "123456"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Email token resent successfully"
  }
  ```

- **Error (500 Internal Server Error)**  
  ```json
  {
    "error": "Error sending email: {error message}"
  }
  ```

---

### 4. **Verify Email**
- **URL**: `/verify-email`  
- **Method**: `POST`  
- **Description**: Verifies the email using the token received.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "email_token": "123456"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Email verified!"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Invalid code!"
  }
  ```

---

### 5. **Login**
- **URL**: `/login`  
- **Method**: `POST`  
- **Description**: Logs in a user by validating credentials and generating a session token.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "password": "Password123!"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Login Successful!",
    "session_token": "randomSessionToken"
  }
  ```

- **Error (404 Not Found)**  
  ```json
  {
    "error": "Username not found!"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Invalid password"
  }
  ```

---

### 6. **Reset Password Request**
- **URL**: `/reset-password-request`  
- **Method**: `POST`  
- **Description**: Initiates a password reset by sending a reset token to the user's email.

**Request**:  
- **Payload**:  
  ```json
  {
    "data": "user@example.com"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Password reset request initiated. Please check your email."
  }
  ```

- **Error (404 Not Found)**  
  ```json
  {
    "error": "User not found"
  }
  ```

---

### 7. **Reset Password**
- **URL**: `/reset-password`  
- **Method**: `GET`, `POST`  
- **Description**: Resets the user's password using the token received in the reset email.

**Request**:  
- **GET (Requesting form)**:  
  - **Query Parameters**:  
    `token`: The reset token  
    `username`: The username  
   
- **POST (Submitting form)**:  
  ```json
  {
    "password": "NewPassword123!",
    "confirm_password": "NewPassword123!"
  }
  ```

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Password reset successfully"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Passwords do not match"
  }
  ```

---

### 8. **Fetch Chats**
- **URL**: `/fetch-chats`  
- **Method**: `POST`  
- **Description**: Fetches chat participants for a user.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "session_token": "sessionToken123"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": ["user1", "user2"]
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Unable to verify user!"
  }
  ```

---

### 9. **Create Chat**
- **URL**: `/create-chat`  
- **Method**: `POST`  
- **Description**: Creates a new chat between two users.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "receiver": "anotheruser",
    "session_token": "sessionToken123"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Chat created successfully!"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "Sender or receiver not found!"
  }
  ```

---

### 10. **Receive Message**
- **URL**: `/receive-message`  
- **Method**: `POST`  
- **Description**: Stores a message sent from one user to another.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "receiver": "anotheruser",
    "session_token": "sessionToken123",
    "message": "Hello, how are you?"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Message sent successfully!"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "No chat found between users!"
  }
  ```

---

### 11. **Send Message**
- **URL**: `/send-message`  
- **Method**: `POST`  
- **Description**: Sends a message from one user to another and stores it.

**Request**:  
- **Payload**:  
  ```json
  {
    "username": "exampleuser",
    "receiver": "anotheruser",
    "session_token": "sessionToken123",
    "message": "Hello, how are you?"
  }
  ```

- **Query Parameters**:  
  None

**Response**:  
- **Success (200 OK)**  
  ```json
  {
    "response": "Message sent successfully!"
  }
  ```

- **Error (400 Bad Request)**  
  ```json
  {
    "error": "No chat found between users!"
  }
  ```



## Error Codes
* 400: [Invalid information]
* 401: [Description]
* 404: [Endpoint not found]
* 500: [Server side error]