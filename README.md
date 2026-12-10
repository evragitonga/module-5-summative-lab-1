# Inventory Management System

A simple application for adding, viewing, updating, and deleting products. It also retrieves product details using a barcode through the Open Food Facts API.

## 1. Setup

**Step 1: Install Python**

Download Python from https://www.python.org/downloads/ and install it.

**Step 2: Fork and Clone the Repository**

Fork the GitHub repository, then clone it:

```bash
git clone https://github.com/evragitonga/module-5-summative-lab-1.git
```

**Step 3: Open the Project Folder**

Open the project folder in your terminal.

**Step 4: Create and Activate a Virtual Environment**

```bash
python -m venv .venv
```

Activate it:

**Windows (Git Bash):**
```bash
source .venv/Scripts/activate
```

**Linux/macOS:**
```bash
source .venv/bin/activate
```

**Step 5: Install Requirements**

```bash
pip install -r requirements.txt
```

## 2. Run the Application

**Step 1: Start the server**

Open a terminal and run:

```bash
python app.py
```

**Step 2: Start main**

Open another terminal and run:

```bash
python main.py
```

The server runs at `http://127.0.0.1:5555`.

## 3. Using the Application

Choose an option from the menu:

1. **Add Product:** Add a product using its barcode, stock, and price.
2. **Get Product:** View a product using its ID.
3. **Get Products:** View all products in the inventory.
4. **Get Product Details by Barcode:** Retrieve product details using a barcode.
5. **Update Stock Levels or Price:** Update the stock or price of a product.
6. **Delete Product:** Remove a product from the inventory.
7. **Exit:** Close the application.

Follow the instructions displayed on the screen to complete each action.

## 4. Technologies Used

- Python
- Flask
- Requests
- Open Food Facts API

## 5. External API Documentation

API Name: Open Food Facts API

Purpose: Retrieves product information using a barcode.

API Documentation: https://openfoodfacts.github.io/openfoodfacts-server/api/

API URL:

```text
https://world.openfoodfacts.org/api/v3.6/product/{barcode}.json
```

Method: GET

Parameter:
- `barcode`: The barcode of the product to retrieve.

Example Request:

```text
https://world.openfoodfacts.org/api/v3.6/product/3017620422003.json
```

**Product Information Retrieved:**

- "code": Product barcode.
- "product_name": Name of the product.
- "brands": Product brand.
- "ingredients_text": Product ingredients.
- "quantity": Product quantity.

**How the API Works:**

1. The user enters a product barcode.
2. The application sends a GET request to Open Food Facts.
3. The API returns product information in JSON format.
4. The application extracts the required product details.
5. The information can be displayed or added to the inventory with stock and price.

## 6. Application API Endpoints

The Flask application provides the following endpoints:

- **GET `/inventory`:** Retrieves all products.
- **GET `/inventory/product/{product_id}`:** Retrieves a product using its ID.
- **GET `/inventory/{barcode}`:** Retrieves product details using a barcode.
- **POST `/inventory/{barcode}`:** Adds a product using its barcode.
- **PATCH `/inventory/{product_id}`:** Updates the stock or price of a product.
- **DELETE `/inventory/{product_id}`:** Deletes a product.

**Example POST Request:**

```json
{
    "STOCK": 20,
    "PRICE": 100
}
```

**Example Successful Response:**

```json
{
    "message": "product created successfully",
    "product_details": {
        "BARCODE": "3017620422003",
        "PRODUCT_NAME": "Nutella",
        "BRANDS": "Ferrero",
        "STOCK": 20,
        "PRICE": 100,
        "ID": 3
    }
}
```
