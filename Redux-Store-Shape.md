```javascript
"store": {
  "businesses": {
    "allBusinesses": {
      [businessId]: {...businessData}
    },
    "singleBusiness": {
      ...businessData,
      "items": [...itemIds]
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