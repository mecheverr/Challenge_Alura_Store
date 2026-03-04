# 📊 Retail Store Performance Analysis

## 📌 Project Overview

This project was developed as part of the **Alura LATAM Data Science Challenge**.  
The objective is to analyze the performance of four retail stores to help **Mr. Juan decide which store should be sold**.

Using **Python, Pandas, and Matplotlib**, an exploratory data analysis was performed to evaluate different business indicators such as:

- revenue
- product categories
- customer satisfaction
- shipping costs
- geographic sales distribution

The analysis identifies patterns in customer behavior and store performance, enabling a **data-driven decision** regarding which store has the lowest overall performance.

## 🎯 Objectives

The main goal of this project is to determine **which store should be sold** based on the following factors:
- Total revenue per store
- Most and least sold product categories
- Average customer ratings
- Most and least sold products
- Average shipping cost
- Geographic distribution of sales (optional analysis)

## 🧰 Tech Stack
-	Python
- Pandas → Data manipulation and analysis
- Matplotlib → Data visualization
- Google Colab / Jupyter Notebook
- GitHub

## 📂 Dataset

The dataset contains transactional sales data from four different stores.

### Data source

Alura LATAM Challenge dataset:
```
tienda_1.csv
tienda_2.csv
tienda_3.csv
tienda_4.csv
```
### Features included in the dataset
- Product
- Product Category
-	Price
-	Shipping Cost
-	Purchase Date
-	Seller
-	Purchase Location
-	Customer Rating
-	Payment Method
-	Installments
-	Latitude
-	Longitude

## 📊 Exploratory Data Analysis

### 1️⃣ Total Revenue per Store

Total revenue was calculated by summing the Price column for each dataset.
| Store | Revenue |
|------|--------|
| Store 1 | 1,150,880,400 |
| Store 2 | 1,116,343,500 |
| Store 3 | 1,098,019,600 |
| Store 4 | 1,038,375,700 |

**📌 Store 1 generated the highest revenue, while Store 4 generated the lowest.**

### 2️⃣ Sales by Product Category

The analysis shows that the most popular product categories across all stores are:
-	**Furniture**
-	**Electronics**

Categories with lower sales include:
- Books
- Home accessories
- Musical instruments

This indicates that **technology and household products dominate customer demand**.

### 3️⃣ Customer Satisfaction (Average Ratings)
| Store | Average Rating |
|------|----------------|
| Store 1 | 3.98 |
| Store 2 | 4.04 |
| Store 3 | 4.05 |
| Store 4 | 4.00 |

**📌 Store 3 shows the highest customer satisfaction**.

### 4️⃣ Best and Worst Selling Products

**Store 1**

Best selling → Microondas
Least selling → Auriculares con micrófono

**Store 2**

Best selling → Iniciando en programación
Least selling → Juego de mesa

**Store 3**

Best selling → Kit de bancas
Least selling → Bloques de construcción

**Store 4**

Best selling → Cama box
Least selling → Guitarra eléctrica

### 5️⃣ Average Shipping Cost
| Store | Average Shipping Cost |
|------|-----------------------|
| Store 1 | 26,018 |
| Store 2 | 25,216 |
| Store 3 | 24,805 |
| Store 4 | 23,459 |

**📌 Store 4 offers the lowest shipping cost**, which could be attractive for customers.

## 📈 Data Visualizations

The project includes several visualizations to better understand sales patterns:

**Revenue Comparison**

Bar chart showing total revenue per store.

**Sales by Category**

Bar chart showing product category distribution.

**Customer Ratings**

Line chart comparing the average customer ratings per store.

**Shipping Cost Distribution**

Scatter plot displaying shipping cost variability.


## 🌎 Geographic Sales Analysis (Extra)

Using the **latitude and longitude** data, geographic sales patterns were explored through:
	•	Scatter plots
	•	Heatmaps

The results show that **sales tend to concentrate in urban areas**, suggesting that population density and economic activity influence purchasing behavior.

## 📌 Final Recommendation

After evaluating all performance indicators, **Store 4 is the recommended store to be sold.**

**Key reasons**
	•	It has the **lowest total revenue**
	•	Its commercial performance is lower compared to the other stores
	•	Although it has the lowest shipping cost, this advantage does not compensate for its lower sales volume

📊 Therefore, the recommendation is for **Mr. Juan to keep Stores 1, 2, and 3**, which demonstrate stronger financial and commercial performance.

## 👨‍💻 Author
**Melany Echeverría.**
