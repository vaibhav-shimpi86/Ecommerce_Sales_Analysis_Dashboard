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
- Import Pandas and NumPy and load the Excel workbook.
- Inspect he first records, dataset shape, data types and descriptive statistics.
- Check missing values and duplicate records.
- Find **11 duplicate rows** and remove them, leaving **513 rows**.
- Replace text placeholders such as N/A, NULL, and blank strings with missing values.
- Convert text columns to object type where required and remove leading/trailing spaces.
- Standardise customer names, city and state using proper case.
- Keep records whose email field contains @.
- Convert order and delivery dates to datetime.
- Convert quantity, unit price and discount to numeric values.
- Remove records where quantity is zero or negative.
- Fill missing discount with 0, missing phone with Unknown, and missing delivery date with order date.
- Create Sales, Net_Amount, Profit, Month, Year and Weekday fields.
- Export the prepared data as Clean_Ecommerce.csv

### 📊Data Analysis
- Total number of records/orders in the cleaned table.
- Total net sales.
- Sales by product.
- Sales by city.
- Monthly sales.
- Profit by product.
- Number of orders by payment mode.
- Cancelled order count.

**Result shown in the python notebook**
- Cleaned table rows      -  380
- Total Net Amount        -  3515432.15
- Cancelled orders        -  94
- Highest sales product   -  Laptop
- Laptop net sales        -  677183.00
- Highest sales city      -  Pune
- Pune net sales          -  825418.60
- Highest listed month    -  May
- May net sales           -  709917.05
- Most-used payment Mode  -  Wallet (87 orders)
  
1. Other product net sales: Chair 662832.80; Mouse 653062.75; Bottle 598722.10; Watch 498299.65; Shoes 425331.85.
2. Other city net sales: Bengaluru 766916.95; Lucknow 535283.35; Delhi 525510.00; Mumbai 474327.95; Jaipur 387975.30.
3. Payment-mode counts: Wallet 87, COD 86, NetBanking 85, UPI 68, Card 54.

### 🗄SQL Queries
1. **Total number of row/orders**
- SELECT COUNT(*) AS total_orders FROM orders;
2. **Total net sales**
- SELECT SUM(Net_Amount)AS total_net_sales FROM orders;
3. **Product-wise sales**
- SELECT Product, SUM(Net_Amount)AS total_sales<br>
  FROM orders<br>
  GROUP BY Product<br>
  ORDER BY total_sales DSEC;
4. **City-wise sales**
- SELECT City, SUM(Net_Amount)AS total_sales<br>
  FROM orders<br>
  GROUP BY City<br>
  ORDER BY total_sales DESC;
5. **Monthly sales**
- SELECT Month, SUM(Net_Amount)AS total_sales<br>
  FROM orders<br>
  GROUP BY Month<br>
  ORDER BY total_sales DESC;
6. **Payment-mode distribution**
- SELECT Payment_Mode,COUNT(*)AS total_orders<br>
  FROM orders<br>
  GROUP BY Payment_Mode<br>
  ORDR BY total_orders DESC;
7. **Cancelled orders**
- SELECT COUNT(*)AS cancelled_orders<br>
  FROM orders<br>
  WHERE Order_Status = 'Cancelled';
8. **Order-status summary**
- SELECT Order_Status,COUNT(*)AS order_count<br>
  FROM orders<br>
  GROUP BY Order_Status<br>
  ORDER BY order_count DESC;
  
### 🐍Python Analysis
**Python libraries used: pandas, numpy, openpyxl, sqlalchemy, pymysql, and python-dotenv.
- Loads the Excel file into a Pandas DataFrame.
- Checks structure, null values, duplicates and descriptive statistics.
- Cleans and standardises columns.
- Calculates Sales, Net_Amount and Profit.
- Extracts month, year and weekday from the order date.
- Group data to find product, city, month and payment-mode performance.
- Connect to MySQL using SQLAlchemy and reads the orders table into Pandas.
1. **df["Sales"] = df["Qty"] * df["Unit_Price]**
2. **df["Net_Amount"] = df["Sales"] - (df["Sales"] * df["Discont"] / 100)**
3. **df["Profit"] = df["Net_Amount"] * 0.20**
4. **df["Month"] = df["Order_Date"].dt.month_name()**
5. **df["Year"] = df["Order_Date"].dt.year**
5. **df["Weekday"] = df["Order_Date"].dt.day_name()**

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

