## Features
- Create new products
- Retrieve product details by Id
- Update existing products
- Delete products
- List all products
- List products by category
- List price history of products
- Get Inventories by Products
- Track stock levels by keeping thei history
- Handle inventory transactions
- Update inventory records by entry or exit
- Ensure data integrity with validation
- Secure access with JWT authentication

> The service will be available at `http://localhost:8000` or `https://localhost:8001`.

## Ocelot Endpoints

### Create Product
- **URL:** `/api/products`
- **Method:** `POST`
- **Authorization:** `Bearer`
- **Request Body:**
    ```json
    {
        "name": "string",
        "description": "string",
        "price": "decimal",
        "category": "string",
        "sku": "string"
    }
    ```
- **Response: 201 Created**
    ```Guid
    "uuid"
    ```

### Get All Products
- **URL:** `/api/products`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    [
        {
            "id": "uuid",
            "name": "string",
            "description": "string",
            "price": "decimal",
            "currency": null,
            "category": "string",
            "sku": "string"
        },
        {
            "id": "uuid",
            "name": "string",
            "description": "string",
            "price": "decimal",
            "currency": null,
            "category": "string",
            "sku": "string"
        }
    ]
    ```

### Get Product by Id
- **URL:** `/api/products/{id}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    {
        "id": "uuid",
        "name": "string",
        "description": "string",
        "price": "decimal",
        "currency": null,
        "category": "string",
        "sku": "string"
    }
    ```

### Get Product by Category
- **URL:** `/api/products/categories/{category}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    {
        "id": "uuid",
        "name": "string",
        "description": "string",
        "price": "decimal",
        "currency": null,
        "category": "string",
        "sku": "string"
    }
    ```

### Update Product
- **URL:** `/api/products/{id}`
- **Method:** `PUT`
- **Authorization:** `Bearer`
- **Request Body:**
    ```json
    {
        "name": "string",
        "description": "string",
        "price": "decimal",
        "category": "string",
        "sku": "string"
    }
    ```
- **Response: 204 NoContent**


### Get Price History by Product Id
- **URL:** `/api/pricehistories/{productId}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    [
        {
            "id": "uuid",
            "productId": "uuid",
            "productName": "string",
            "productSku": "string",
            "oldPrice": "decimal",
            "newPrice": "decimal",
            "currency": "string",
            "action": "ActionType",
            "timestamp": "datetime"
        },
        {
            "id": "uuid",
            "productId": "uuid",
            "productName": "string",
            "productSku": "string",
            "oldPrice": "decimal",
            "newPrice": "decimal",
            "currency": "string",
            "action": "ActionType",
            "timestamp": "datetime"
        }
    ]
    ```
    #### ActionType
    - **Entry** = 0 = "entry"
    - **Increased** = 1 = "increased"
    - **Reduced** = 2 = "reduced"
    - **Exit** = 3 = "exit"

### Delete Product
- **URL:** `/api/products/{id}`
- **Method:** `DELETE`
- **Authorization:** `Bearer`
- **Response: 204 NoContent**

### Get Inventory Item By Product Id

- **URL:** `/api/inventories/products/{productId}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Request:** 
    ```json
    {}
    ```
- **Response: 200 Ok**
    ```json
    [
        {
            "productName": "string",
            "quantity": "number",
        },
        {
            "productName": "string",
            "quantity": "number",
        }
    ]
    ```

### Adjust Inventory Item Entry By Product Id

- **URL:** `/api/inventories/products/{productId}/entry`
- **Method:** `PUT`
- **Authorization:** `Bearer`
- **Request:** 
    ```json
    {
        "quantity": "number"
    }
    ```
- **Response: 204 No Content**

### Adjust Inventory Item Exit By Product Id

- **URL:** `/api/inventories/products/{productId}/exit`
- **Method:** `PUT`
- **Authorization:** `Bearer`
- **Request:** 
    ```json
    {
        "quantity": "number"
    }
    ```
- **Response: 204 No Content**

### Get Inventory History Item By Product Id

- **URL:** `/api/inventoryhistories/products/{productId}`
- **Method:** `GET`
- **Authorization:** `Bearer`
- **Response: 200 Ok**
    ```json
    [
        {
            "productName": "string",
            "quantity": "number",
        },
        {
            "productName": "string",
            "quantity": "number",
        }
    ]
    ```