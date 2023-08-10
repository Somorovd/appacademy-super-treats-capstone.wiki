# Database Schema
![image](https://github.com/Somorovd/appacademy-super-treats-capstone/assets/18534469/188862e7-e4b0-4658-9f65-1de55e00e8e2)

# Endpoints

## Authentication

GET /logout
  ```javascript
  res: {
    "message": "User logged out"
  }
  ```
POST /login
  ```javascript
  req: {
    "credential",
    "password"
  }

  res: {
    "email",
    "firstName",
    "id",
    "lastName",
    "phone"
  }
  ```
POST /signup
  ```javascript
  req: {
    "email",
    "first_name",
    "last_name",
    "password",
    "phone"
  }
  ```
  ```javascript
  res: {
    "email",
    "first_name",
    "id",
    "last_name",
    "phone"
  }
  ```