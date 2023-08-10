# Database Schema
![image](https://github.com/Somorovd/appacademy-super-treats-capstone/assets/18534469/188862e7-e4b0-4658-9f65-1de55e00e8e2)

# Endpoints

## Authentication

#### GET /api/auth/logout
  ```javascript
  res: {
    "message": "User logged out"
  }
  ```
#### POST /api/auth/login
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
#### POST /api/auth/signup
  ```javascript
  req: {
    "email",
    "first_name",
    "last_name",
    "password",
    "phone"
  }

  res: {
    "email",
    "first_name",
    "id",
    "last_name",
    "phone"
  }
  ```

#### POST /api/auth/validate_email

  ```javascript
  req: {
    "email"
  }

  res: {
    "message": "email valid"
  }
  ```

#### POST /api/auth/validate_phone
  ```javascript
  req: {
    "phone"
  }

  res: {
    "message": "phone valid"
  }
  ```

## User Businesses

#### GET /api/user_businesses/all
  ```javascript
  res: {
    "businesses": {
      business_id: {
        "address",
        "cuisine",
        "deliveryFee",
        "id",
        "image",
        "name",
        "priceRange",
        "rating",
        "type",
        "userId"
      }
    }
  }
```

#### GET /api/user_businesses/:business_id
  ```javascript
  res: {
    "business": {
      "address",
      "categories": {
        category_id: {
          "count",
          "id",
          "itemIds": [],
          "name",
          "order"
        }
      }, 
      "cuisine",
      "deliveryFee",
      "id",
      "items": {
        item_id: {
          "about",
          "cartItemId",
          "categoryId",
          "createdAt",
          "id",
          "image",
          "name",
          "price",
          "updatedAt"
        }
      },
      "image",
      "name",
      "priceRange",
      "rating",
      "type",
      "userId"
    }
  }
```