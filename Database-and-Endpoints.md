# Database Schema
![image](https://github.com/Somorovd/appacademy-super-treats-capstone/assets/18534469/188862e7-e4b0-4658-9f65-1de55e00e8e2)

# Endpoints

## Authentication

GET /api/logout
  ```javascript
  res: {
    "message": "User logged out"
  }
  ```
POST /api/login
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
POST /api/signup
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

POST /api/validate_email

  ```javascript
  req: {
    "email"
  }
  ```

  ```javascript
  res: {
    "message": "email valid"
  }
  ```

POST /api/validate_phone

  req: {
    "phone"
  }
  ```

  ```javascript
  res: {
    "message": "phone valid"
  }
  ```