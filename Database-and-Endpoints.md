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

#### POST /api/user_businesses/new
  ```javascript
  req: {
    "address",
    "cuisine",
    "image",
    "name",
    "type"
  }

  res: {
    "business": {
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
  ```
#### PUT /api/user_businesses/:business_id/edit
  ```javascript
  req: {
    "address",
    "cuisine",
    "delivery_fee",
    "image",
    "price_range",
    "name",
    "type"
  }

  res: {
    "business": {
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
  ```

#### DELETE /api/user_businesses/:business_id/delete
```javascript
  res: {
    "message": "successfully deleted"
  }
```

## Businesses
Differs from User Businesses in that User Businesses will return private business information, such as financials and orders, when those features are implemented. 

Getting User Business data requires authorization.

#### GET /api/businesses/all
Currently same as GET /api/user_businesses/all
#### GET /api/businesses/:business_id
Currently same as GET /api/user_businesses/:business_id

## Categories

#### POST /api/categories/new

```javascript
  req: {
    "business_id",
    "name"
  }

  res: {
    "category": {
      "count",
      "id",
      "itemIds": [],
      "name",
      "order"
    }
  }
```

#### PUT /api/categories/:category_id/edit

```javascript
  req: {
    "name"
  }

  res: {
    "category": {
      "count",
      "id",
      "itemIds": [],
      "name",
      "order"
    }
  }
```

#### PUT /api/categories/reorder

```javascript
  req: {
    "business_id",
    "categories": {
      category_id: order
    }
  }

  res: {
    "categories": {
      category_id: {
        "count",
        "id",
        "itemIds": [],
        "name",
        "order"
      }
    }
  }
```

#### DELETE /api/categories/:category_id/delete

```javascript
  res: {
    "message": "successfully deleted"
  }
```

## Items

#### GET /api/items/:item_id

```javascript
  res: {
    "item": {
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
  }
```

#### POST /api/items/new

```javascript
  req: {
    "about",
    "business_id",
    "category_id"
    "image",
    "name",
    "price",
  }

  res: {
    "item": {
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
  }
```

#### PUT /api/items/:item_id/edit

```javascript
  req: {
    "about",
    "business_id",
    "category_id"
    "image",
    "name",
    "price",
  }

  res: {
    "item": {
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
  }
```

#### PUT /api/items/:item_id/delete

```javascript
  res: {
    "message": "successfully deleted"
  }
```

## Carts

#### GET /api/carts/current
  ```javascript
  res: {
    "carts": {
      cartId: {
        "address",
        "businessId",
        "cartItems": {
           cartItemId: {
             "cartId",
             "id",
             "itemId", 
             "price",
             "quantity"
           }
        },
        "count",
        "id",
        "price"
        "userId"
      },
    }, 
    "items": {
      itemId: {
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
    }
  }
  ```

#### GET /api/carts/:cart_id

```javascript
  res: {
    "cart": {
      "address",
      "businessId",
      "cartItems": {
        cartItemId: {
          "cartId",
          "id",
          "itemId", 
          "price",
          "quantity"
        }
      },
      "count",
      "id",
      "price"
      "userId"
    }
  }
```

#### POST /api/carts/add_item

  ```javascript
  req: {
    "cart": {
      "address",
      "businessId",
      "cartItems": {
        cartItemId: {
          "cartId",
          "id",
          "itemId", 
          "price",
          "quantity"
        }
      },
      "count",
      "id",
      "price"
      "userId"
    },
  }

  res: {
    "cart": {
      "address",
      "businessId",
      "cartItems": {
        cartItemId: {
          "cartId",
          "id",
          "itemId", 
          "price",
          "quantity"
        }
      },
      "count",
      "id",
      "price"
      "userId"
    },
    "cartItemId"
  }
  ```

#### PUT /api/carts/:cart_id/edit

  ```javascript
  req: {
    "address"
  }

  res: {
    "cart": {
      "address",
      "businessId",
      "cartItems": {
        cartItemId: {
          "cartId",
          "id",
          "itemId", 
          "price",
          "quantity"
        }
      },
      "count",
      "id",
      "price"
      "userId"
    }
  }
  ```

#### PUT /api/carts/:cart_id/items/:item_id/edit

  ```javascript
  req: {
    "quantity"
  }

  res: {
    "cartItem": {
      "cartId",
      "id",
      "itemId", 
      "price",
      "quantity"
    },
    "cart": {
      "businessId",
      "count",
      "price"
    }
  }
  ```

#### DELETE /api/carts/:cart_id/delete
  ```javascript
  res: {
    "message": "successfully deleted"
  }
  ```

#### DELETE /api/carts/:cart_id/items/:item_id/delete

  ```javascript
  res: {
    "message": "successfully deleted"
  }
  ```