```javascript
"store": {
  "businesses": {
    "allBusinesses": {
      [businessId]: {...businessData}
    },
    "singleBusiness": {
      ...businessData,
      "items": [...itemIds]
    }, 
    "orders": {
      "active": orderName,
      "default": [...businessIds],
      orderName: [...businessIds]
    }
  },
  "carts": {
    [cartId]: {
      ...cartData,
      "cartItems": {
        [cartItemId]: {
          ...cartItemData,
          itemId
        }
      }
    }
  },
  "items": {
    "allItems": {
      [itemId]: {...itemData}
    }, 
    "singleItem": {
      ...itemData
    }
  },
  "session": {
    "address", 
    "delivery",
    "user": {...userData}
  },
  "userBusinesses": {
    "allBusinesses": {
      [businessId]: {...userBusinessData}
    },
    "singleBusiness": {
      ...userBusinessData,
      "items": [...itemIds]
    }
  }
}
```