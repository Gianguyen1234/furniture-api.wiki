create a new coupon named `EXTRA5` that is stackable with `WELCOME10` and test its functionality.

---

### **Create the New Coupon**

```json
POST /api/coupons
Content-Type: application/json

{
  "code": "EXTRA5",
  "type": "flat",
  "value": 5,
  "productIds": [],
  "category": "all",
  "global": true,
  "minPurchase": 50,
  "expiry": "2025-12-31T23:59:59.999Z",
  "usageLimit": 150,
  "stackable": true,
  "exclusions": []
}
```

---

### **Test Stacking with `WELCOME10`**

#### **Apply `WELCOME10` and Then `EXTRA5`**
Make a `POST` request to the `/api/coupons/apply` endpoint:

```json
POST /api/coupons/apply
Content-Type: application/json

{
  "code": "EXTRA5",
  "cartTotal": 200,
  "productId": "6780b3a8f86bbc6e82152876",
  "appliedCoupons": ["WELCOME10"]
}
```

#### **Expected Response**
```json
{
  "message": "Coupon applied successfully",
  "discount": 5,
  "discountedPrice": 195
}
```

---

#### **Apply `EXTRA5` and Then `WELCOME10`**
Make another `POST` request to the `/api/coupons/apply` endpoint:

```json
POST /api/coupons/apply
Content-Type: application/json

{
  "code": "WELCOME10",
  "cartTotal": 195,
  "productId": "6780b3a8f86bbc6e82152876",
  "appliedCoupons": ["EXTRA5"]
}
```

#### **Expected Response**
```json
{
  "message": "Coupon applied successfully",
  "discount": 20,
  "discountedPrice": 175
}
```

## Exclusion:
```json
{
  "code": "WELCOME10",
  "cartTotal": 200,
  "productId": "63e5a4a4b3f1b2c5d8e0bca7",
  "appliedCoupons": ["BLACKFRIDAY20"]
}
```
### Response:
{
    "message": "Coupon WELCOME10 cannot be used with one of the applied coupons."
}



