# QA API Challenge

This repository contains my Postman collection, environment, and data files used to complete the QA API Challenge.  
It demonstrates API testing scenarios including registration, login, product listing, order creation, and validation of error handling.

---

## 🧰 Tools Used
- **Postman** – for API testing
- **Newman (optional)** – for CLI execution
- **Git & GitHub** – for version control and submission

---

## 🚀 How to Use
1. **Import the Postman Collection**
   - Go to *Postman → Collections → Import → Upload File*  
   - Select `API_Collection.json`.

2. **Import the Environment File**
   - Go to *Environments → Import*  
   - Select `API_Environment.json`.

3. **Set Up Environment Variables**
   - Before running, set the following environment variables:
     ```
     product_name
     product_id
     invalid_product_id
     server_error_product_id
     ```
   - These will be used across multiple requests.

4. **Run the Collection**
   - You can run individual requests or execute the full collection using the **Collection Runner**.
   - Optionally, use **Newman**:
     ```bash
     newman run postman/API_Collection.json -e postman/QA_Environment.json
     ```

---

## 🧠 Test Execution Flow
1. **Authentication**
   - Run *Register User* and *Login User* requests **separately** from the `authentication` folder when performing iterative runs.
   - Use the respective **CSV files** (e.g., `register_test_data.csv` and `login_test_data.csv`) to iterate users.

2. **Collection Runs**
   - When running the **entire collection**, **deselect** `Register User` and `Login User` requests.
   - These are only needed for iterative data-driven runs.

3. **Environment Variables**
   - Set the following environment variables before running:
     ```
     product_name
     product_id
     invalid_product_id
     server_error_product_id
     ```
   - These are required to validate multiple product and order scenarios.

4. **Saved Variables During Execution**
   - `current_user_email` → Saved during successful registration.
   - `token` → Saved after successful login.
   - `order_id` and `ordered_products` → Saved after successful order creation.

5. **Error Handling Checks**
   - The collection includes tests for invalid or missing fields, authentication errors, and server-side validation issues.

---

## ⚙️ Optional Command-Line Run (Newman)
You can run the tests in CLI using:
```bash
newman run postman/API_Collection.json -e postman/API_Environment.json --iteration-data postman/data/register_test_data.csv
```

---

## ✅ Best Practice Notes
- Ensure the base URL in the environment matches the current server under test.
- Reinitialize environment variables between test runs to avoid stale data.
- Always export updated collections before committing to GitHub.

---
