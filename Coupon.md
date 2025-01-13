### Report: Implementing Coupon Functionality into the Furniture API

---

### **Overview**
The coupon functionality was added to the Furniture API to enable flexible discount management, support for promotions, and enhance customer experience. The implementation includes creating a **Coupon Model**, integrating a **Coupon Controller**, and defining **Coupon Routes**.

This report outlines the key components of the coupon system, how they were designed, and their usage within the API.

---

### **1. The Coupon Model**

The **Coupon Model** defines the structure of a coupon and its attributes in the database. Key features of the model include:

- **Fields**:
  - `code`: A unique identifier for the coupon.
  - `type`: Specifies the discount type (e.g., flat or percentage).
  - `value`: The discount value.
  - `productIds`: Optional, specifies which products the coupon applies to.
  - `category`: Optional, applies the coupon to specific product categories.
  - `global`: Boolean, determines if the coupon applies to all products.
  - `minPurchase`: The minimum cart total required to apply the coupon.
  - `expiry`: Expiration date for time-limited promotions.
  - `usageLimit` and `usedCount`: Tracks the maximum usage of the coupon and how many times it has been used.
  - `stackable`: Boolean, indicates whether the coupon can be combined with other coupons.
  - `exclusions`: Specifies other coupon codes that cannot be used together with this coupon.

**Schema Example**:
```javascript
const mongoose = require('mongoose');

const CouponSchema = new mongoose.Schema({
  code: { type: String, required: true, unique: true },
  type: { type: String, enum: ['flat', 'percentage'], required: true },
  value: { type: Number, required: true },
  productIds: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Product' }],
  category: { type: String },
  global: { type: Boolean, default: false },
  minPurchase: { type: Number, default: 0 },
  expiry: { type: Date },
  usageLimit: { type: Number },
  usedCount: { type: Number, default: 0 },
  stackable: { type: Boolean, default: true },
  exclusions: [{ type: String }],
  createdAt: { type: Date, default: Date.now },
});

module.exports = mongoose.model('Coupon', CouponSchema);
```

---

### **2. The Coupon Controller**

The **Coupon Controller** contains the core logic to manage coupons, including creating, listing, applying, and deleting coupons.

#### **Key Functions**
1. **Create Coupon**:
   - Admins can create coupons with required attributes like type, value, and restrictions (e.g., stackable or exclusions).
   - Validates the uniqueness of the coupon code.

2. **List Coupons**:
   - Admin-only endpoint to view all coupons.

3. **Apply Coupon**:
   - Validates coupon eligibility based on:
     - **Exclusions**: Ensures the coupon isn't conflicting with already applied coupons.
     - **Stackable**: Checks if the coupon can be combined with others.
     - **Expiry**: Ensures the coupon hasn't expired.
     - **Usage Limits**: Ensures the coupon hasn't exceeded its usage count.
     - **Product and Purchase Validation**: Checks if the coupon applies to the specific product or meets the minimum purchase requirement.
   - Calculates the discount and returns the discounted price.

4. **Get Active Promotions**:
   - Returns all non-expired coupons.

5. **Delete Coupon**:
   - Admins can delete a coupon by its ID.

---

### **3. The Coupon Routes**

The **Coupon Routes** connect the controller methods to specific API endpoints. Routes are protected by middleware for role-based access where needed.

#### **Endpoints**:
1. **Admin-Only Routes**:
   - `POST /`: Create a new coupon.
   - `GET /`: Fetch all coupons.
   - `DELETE /:id`: Delete a coupon by ID.

2. **Public Routes**:
   - `POST /apply`: Apply a coupon to a cart or product.
   - `GET /promotions`: Retrieve active promotions.

**Example**:
```javascript
const express = require('express');
const {
  createCoupon,
  getAllCoupons,
  applyCoupon,
  deleteCoupon,
  getActivePromotions
} = require('../controllers/couponController');
const authMiddleware = require('../middleware/authMiddleware');
const roleMiddleware = require('../middleware/roleMiddleware');

const router = express.Router();

// Routes
router.post('/', authMiddleware, roleMiddleware('admin'), createCoupon);
router.get('/', authMiddleware, roleMiddleware('admin'), getAllCoupons);
router.post('/apply', applyCoupon); // Public
router.delete('/:id', authMiddleware, roleMiddleware('admin'), deleteCoupon);
router.get('/promotions', getActivePromotions); // Public

module.exports = router;
```

---

### **4. Example Use Cases**

#### **Create a Coupon**
**Request**:
```http
POST /api/coupons
```
**Payload**:
```json
{
  "code": "WELCOME10",
  "type": "percentage",
  "value": 10,
  "global": true,
  "stackable": true,
  "exclusions": ["BLACKFRIDAY20"],
  "minPurchase": 50,
  "expiry": "2025-12-31",
  "usageLimit": 100
}
```

**Response**:
```json
{
  "message": "Coupon created successfully",
  "coupon": { ... }
}
```

---

#### **Apply a Coupon**
**Request**:
```http
POST /api/coupons/apply
```
**Payload**:
```json
{
  "code": "WELCOME10",
  "cartTotal": 200,
  "productId": "63e5a4a4b3f1b2c5d8e0bca7",
  "appliedCoupons": ["BLACKFRIDAY20"]
}
```

**Response**:
```json
{
  "message": "Coupon applied successfully",
  "discount": 20,
  "discountedPrice": 180
}
```

---

#### **Get Active Promotions**
**Request**:
```http
GET /api/coupons/promotions
```

**Response**:
```json
{
  "message": "Active promotions retrieved",
  "promotions": [
    {
      "code": "WELCOME10",
      "type": "percentage",
      "value": 10,
      "expiry": "2025-12-31",
      "stackable": true,
      "exclusions": ["BLACKFRIDAY20"]
    },
    {
      "code": "BLACKFRIDAY20",
      "type": "flat",
      "value": 20,
      "expiry": "2025-12-31",
      "stackable": false
    }
  ]
}
```

---

### **5. Key Features**
1. **Dynamic Discounts**:
   - Supports flat and percentage-based discounts.
   - Allows restrictions like minimum purchase, specific products, and categories.

2. **Promotion Management**:
   - Coupons can be time-limited and restricted to certain products or categories.

3. **Stackable and Exclusion Logic**:
   - Handles combining or restricting coupons seamlessly.

4. **Role-Based Access**:
   - Admins manage coupons, while customers apply them.

5. **Error Handling**:
   - Ensures proper validation for usage limits, expiry, and eligibility.

---

### **Conclusion**
The coupon functionality has been fully integrated into the Furniture API. It allows for robust discount and promotion management while maintaining flexibility for future enhancements such as coupon analytics or notification alerts for customers. This implementation improves customer retention and incentivizes purchases effectively.
