## 🛒Ecommerce Sales Analysis Dashboard 

### 📌Project Overview
- Ecommerce Sales Analysis project analysis Order-level Sales data for the year 2025.
The objective is to understand Sales and Profit Performance, Product and Category
Contribution, Monthly Trends, Customer Locations, Payment preferences, and 
Order Fulfilment Status.

### 🎯Project Objectives
- Clean and prepare raw ecommerce order data for analysis.
- Identify sales and profit trends across months.
- Compare sales across products and categories.
- Identify high-performing cities.
- Understand payment-mode preferences.
- Monitor order status such as delivered, pending, cancelled and returned.
- Build an interactive Power BI dashboard to support business decisions.

### 🛠Tools & Technologies
- Python         - Data Cleaning, Transformation and Analysis
- Pandas         - Data Manipulation and aggregation
- NumPy          - Numerical Operation
- OpenPyXL       - Reading Excel Data
- MySQL          - Relational Database storage and SQL Analysis
- SQLAlchemy     - Python-to-MYSQL Connection
- PyMySQL        - MySQL Database Driver
- Python-dotenv  - Loading Database Credentials from Environment Variables
- Power BI       - Interactive Dashboard and Visual Reporting
- Excel          - Source Dataset

### 📂Dataset Information
**Ecommerce_Unclean_Project.xlsx** It initially Contains **524 rows and 15 Columns**
- **Main Columns**
- Order_ID, Order_Date, Customer_Name, Email, Phone, City, State,
- Product, Category, Qty, Unit_Price, Discount, Payment_Mode,
- Order_Status, Delivery_Date.

 **The Python Notebook Adds Calculated Fields including:**
- Sales = Qty * Unit_Price
- Net_Amount = Sales - (Sales * Discount / 100)
- Profit = Net_Amount * 20% (as implemented in the notebook)
- Month, Year, Weekday derived from Order_Date

### 🧹Data Cleaning

### 📊Data Analysis

### 🗄SQL Queries

### 🐍Python Analysis

### 📈Power BI Dashboard

### 💻Dashboard Preview
![Ecommerce Sales Analysis Dashboard](https://github.com/vaibhav-shimpi86/Ecommerce_Sales_Analysis_Dashboard/blob/56686c87ecf6561b6f870c0ed571cd6f1d75586a/Ecommerce%20Sales%20Analysis%20Dashboard.png)


### 💡Key Business insights

### 🚀Business Recommendations

### 📂Project Files

#### Excel Dataset
![Download Unclean Excel File](Ecommerce_Unclean_Project.xlsx)

#### Power BI Dashboard
![Download Power BI File](ecommerce.pbix)

#### Cleaned Dataset
![View Clean CSV File](Clean_Ecommerce.csv)

#### Python PDF File
![Download Python PDF File](https://github.com/vaibhav-shimpi86/Ecommerce_Sales_Analysis_Dashboard/blob/65e3885109f91f551dddb56069a67725091a8109/ecommerce%20-%20Copy.pdf)


### 👩‍💻Author 

### ✔Conclusion

