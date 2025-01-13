### **Implementing Stacking and Exclusions in Coupons**

---

When building a coupon system, **stacking** and **exclusions** are two crucial features that can greatly enhance the flexibility and control of your discount management. Here’s a detailed look at how to implement these features step-by-step.

---

### **What Are Stacking and Exclusions?**

1. **Stacking**:
   - **Definition**: The ability to combine multiple coupons during checkout.
   - **Use Case**: A customer applies both a "10% OFF" coupon and a "$20 OFF" coupon to maximize savings.

2. **Exclusions**:
   - **Definition**: Restricting certain coupons from being used together.
   - **Use Case**: A "Black Friday 20% OFF" coupon cannot be combined with a "WELCOME10" discount for first-time users.

---

### **Steps to Implement Stacking and Exclusions**

#### **1. Update the Coupon Model**

To support stacking and exclusions, add the following fields to your coupon schema:

```javascript
const CouponSchema = new mongoose.Schema({
  code: { type: String, required: true, unique: true }, // Unique coupon code
  stackable: { type: Boolean, default: true }, // Determines if the coupon can stack with others
  exclusions: [{ type: String }], // List of coupon codes it cannot be combined with
  // Other fields like type, value, expiry, etc.
});
```

- **`stackable`**: A boolean field indicating whether the coupon can be combined with others.
- **`exclusions`**: An array of coupon codes that this coupon cannot be combined with.

---

#### **2. Enhance the Apply Coupon Logic**

The `applyCoupon` function needs to validate stacking and exclusions when multiple coupons are applied.

##### **Key Logic for Stacking and Exclusions**:
1. **Check Stackable**:
   - If a coupon is not stackable (`stackable: false`) and other coupons have already been applied, reject the request.

2. **Check Exclusions**:
   - If a coupon has exclusions (`exclusions`), ensure that none of the applied coupons are in the exclusions list.

##### **Code Example**:
```javascript
exports.applyCoupon = async (req, res) => {
  const { code, cartTotal, appliedCoupons = [] } = req.body;

  try {
    const coupon = await Coupon.findOne({ code });
    if (!coupon) return res.status(404).json({ message: 'Coupon not found' });

    // Validate exclusions
    if (coupon.exclusions && coupon.exclusions.some((excludedCode) => appliedCoupons.includes(excludedCode))) {
      return res.status(400).json({ message: `Coupon ${code} cannot be used with one of the applied coupons.` });
    }

    // Validate stackable
    if (!coupon.stackable) {
      // If the coupon is not stackable, check if there are any already applied coupons
      if (appliedCoupons.length > 0) {
        return res.status(400).json({ message: `Coupon ${code} cannot be combined with other coupons.` });
      }
    } else {
      // If the coupon is stackable, ensure no non-stackable coupons have already been applied
      const conflictingCoupons = await Coupon.find({
        code: { $in: appliedCoupons },
        stackable: false,
      });

      if (conflictingCoupons.length > 0) {
        return res.status(400).json({
          message: `Coupon ${code} cannot be used because one or more applied coupons are not stackable.`,
        });
      }
    }

    // Calculate discount logic here...

    res.status(200).json({
      message: 'Coupon applied successfully',
      discount: calculatedDiscount,
    });
  } catch (error) {
    res.status(500).json({ message: 'Failed to apply coupon', error: error.message });
  }
};
```

---

#### **3. Test the System**

##### **Stacking Allowed**:
- Coupon 1: `{ code: "WELCOME10", stackable: true }`
- Coupon 2: `{ code: "BLACKFRIDAY20", stackable: true }`

**Expected Behavior**: Both coupons can be applied together.

---

##### **Stacking Denied**:
- Coupon 1: `{ code: "BLACKFRIDAY20", stackable: false }`
- Coupon 2: `{ code: "WELCOME10", stackable: true }`

**Expected Behavior**: Coupon 2 is rejected if Coupon 1 is already applied.

---

##### **Exclusion Check**:
- Coupon 1: `{ code: "BLACKFRIDAY20", exclusions: ["WELCOME10"] }`
- Coupon 2: `{ code: "WELCOME10" }`

**Expected Behavior**: Coupon 1 cannot be applied if Coupon 2 is already applied.

---

### **Why Stacking and Exclusions Matter**
1. **Better Control**:
   - Allows admins to define how discounts interact, preventing excessive discounts.

2. **Improved User Experience**:
   - Enables customers to see why certain coupons cannot be applied, reducing frustration.

3. **Flexible Promotions**:
   - Supports complex discount scenarios, such as combining site-wide sales with product-specific offers.

---

### **Future Enhancements**
1. **Dynamic Prioritization**:
   - Automatically prioritize higher-value discounts when exclusions conflict.

2. **Exclusion Groups**:
   - Allow categories of coupons (e.g., site-wide vs. category-specific) to exclude each other.

3. **Analytics**:
   - Track which coupons are frequently excluded or stacked for better promotion strategies.

---

This approach ensures robust handling of stacking and exclusions in your Furniture API's coupon system. Let me know if you need help with testing or further refinements! 🚀