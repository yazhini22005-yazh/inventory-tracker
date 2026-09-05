#  Inventory Tracker

A simple and user-friendly **Inventory Management System** built with Python and Streamlit.  
It helps users manage products, monitor stock levels, update product details, and identify low-stock items.

## Features

- ➕ Add new products
- 📋 View all products
- ✏️ Update product details
- 🗑️ Delete products
- 📦 Manage stock quantity
- ⚠️ Low-stock alerts
- 🔍 Search products
- 💰 Store purchase and selling prices
- 📊 View inventory information
- 🖥️ Interactive Streamlit interface

## 🛠️ Technologies Used

- **Python**
- **Streamlit**
- **Pandas**
- **JSON / File-based Storage**
- **Git & GitHub**

## 📂 Project Structure

```text
Inventory-Tracker/
│
├── app.py
├── inventory.json
├── requirements.txt
└── README.md
```

##  Product Information

The system can maintain information such as:

| Field | Description |
|---|---|
| Product ID | Unique product identifier |
| Product Name | Name of the product |
| Category | Product category |
| Purchase Price | Price at which the product was purchased |
| Selling Price | Product selling price |
| Quantity | Available stock quantity |
| Minimum Stock | Minimum required stock level |

##  Low Stock Management

The application checks the current quantity against the minimum stock level.

For example:

```text
Current Stock = 3
Minimum Stock = 5

Status =  Low Stock
```

This helps prevent products from running out of stock.

##  Project Objectives

The main objectives of this project are:

1. Simplify inventory management.
2. Reduce manual record keeping.
3. Track product quantities efficiently.
4. Identify low-stock products.
5. Maintain product pricing information.
6. Provide a simple and interactive user interface.

##  Future Improvements

The project can be enhanced with:

- 🔐 User authentication
- 👥 Admin and staff roles
- 🗄️ MySQL / MongoDB database
- 📊 Advanced dashboards
- 📈 Sales and inventory analytics
- 📥 Excel/CSV import
- 📤 Excel/CSV export
- 🔔 Automatic stock notifications
- 🧾 Invoice generation
- 📱 Mobile-friendly interface
- ☁️ Cloud deployment
- 🤖 AI-based demand prediction

## 📸 Screenshots

Add your project screenshots here:

```text
screenshots/
├── dashboard.png
├── add_product.png
├── product_list.png
└── low_stock.png
```

Example:

```markdown
![Dashboard](screenshots/dashboard.png)
```

## Author

**Your Name**

- GitHub: `https://github.com/your-username`
- LinkedIn: `https://linkedin.com/in/your-profile`

## 📄 License

This project is created for **educational and portfolio purposes**.

---

⭐ If you find this project useful, consider giving the repository a **star**!
