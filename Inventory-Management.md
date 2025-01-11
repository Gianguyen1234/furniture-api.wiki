### Report: Implementation of Inventory Management in Furniture API

---

#### **Objective**
The primary goal was to enhance the Furniture API by introducing inventory management features. This implementation enables tracking product stock levels, updating stock after orders, restocking inventory, and identifying products with low stock levels. 

---

#### **Enhancements Made**

1. **Stock Tracking**  
   - A `stock` field already existed in the `Product` model to maintain product inventory.
   - New APIs were created to manage and update this stock field dynamically.

2. **New Features**
   - **Reduce Stock**: Updates the inventory when an order is placed, ensuring stock is deducted based on the purchased quantity.
   - **Restock Items**: Allows administrators or relevant personnel to increase stock levels for a product.
   - **Low Stock Alerts**: Retrieves a list of products with stock levels below a specified threshold for better inventory monitoring.

3. **Endpoints**
   The following endpoints were introduced:
   - `POST /api/inventory/reduce`: Deducts stock for a product after an order.
   - `POST /api/inventory/restock`: Adds stock to a product.
   - `GET /api/inventory/low-stock`: Retrieves a list of products with stock levels below a threshold.

---

#### **Implementation Details**

1. **Model**  
   The `Product` model was already well-structured, and the `stock` field (`Number`) was used for inventory management. No structural changes were needed.

2. **Controllers**
   The `inventoryController.js` was introduced with the following functions:
   - `reduceStock`: Validates if sufficient stock is available, deducts stock, and saves the updated product.
   - `restock`: Increases the stock quantity of a specified product.
   - `getLowStockProducts`: Retrieves all products with stock below a configurable threshold (default: 5).

3. **Routes**
   A new `inventoryRoutes.js` file was created to define the inventory-related routes and link them to the respective controller methods.

4. **Integration**
   The inventory routes were registered in the main application file (`app.js`) with the path `/api/inventory`.

5. **Error Handling**
   Proper error handling mechanisms were implemented:
   - 404 errors for missing products.
   - 400 errors for insufficient stock during stock reduction.
   - 500 errors for server-related issues.

---

#### **Example API Requests**

1. **Reduce Stock**
   - **Endpoint**: `POST /api/inventory/reduce`
   - **Request Body**:
     ```json
     {
       "productId": "63e5a4a4b3f1b2c5d8e0bca7",
       "quantity": 2
     }
     ```

2. **Restock Items**
   - **Endpoint**: `POST /api/inventory/restock`
   - **Request Body**:
     ```json
     {
       "productId": "63e5a4a4b3f1b2c5d8e0bca7",
       "quantity": 10
     }
     ```

3. **Get Low Stock Products**
   - **Endpoint**: `GET /api/inventory/low-stock?threshold=5`
   - **Response**:
     ```json
     {
       "message": "Low stock products retrieved",
       "products": [
         {
           "name": "Wooden Chair",
           "stock": 3,
           "category": "Chairs"
         },
         {
           "name": "Modern Desk",
           "stock": 2,
           "category": "Desks"
         }
       ]
     }
     ```

---

#### **Testing**
Basic tests were suggested to verify the functionality:
- Ensure stock is correctly reduced or increased.
- Validate error cases for invalid product IDs or insufficient stock.
- Check that low-stock products are retrieved accurately.

Tests can be written using frameworks like **Jest** or **Mocha**.

---

#### **Future Improvements**

1. **Low Stock Notifications**
   - Integrate with an email or SMS service to send alerts when stock falls below a critical level.
   - Example: Use **Nodemailer** or **Twilio** for notifications.

2. **Threshold Customization**
   - Allow users to configure individual product thresholds for low-stock alerts.

3. **Batch Operations**
   - Add support for batch stock updates to handle multiple products in a single API call.

4. **Role-Based Access**
   - Restrict inventory management operations to admin users using the existing role-based middleware.

---

#### **Conclusion**
The new inventory management system enhances the Furniture API by improving stock visibility and control. These features ensure that the application can handle real-world inventory requirements effectively, laying a strong foundation for further improvements such as automated notifications and advanced analytics.

---

Thao Nguyen