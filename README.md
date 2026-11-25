# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Coding and Output:
```
import pandas as pd
data = {
'Order_ID': range (1, 21),
'Month': [
'Jan', 'Jan', 'Feb', 'Feb', 'Mar', 'Mar', 'Apr', 'Apr', 'May', 'May', 'Jun', 'Jun', 'Jul', 'Jul', 'Aug', 'Aug', 'Sep', 'Oct',
'Nov', 'Dec'
],
'Product': [
'Laptop', 'Mobile', 'Laptop', 'Tablet', 'Mobile', 'Laptop',
'Tablet', 'Accessories', 'Laptop', 'Mobile', 'Tablet',
'Laptop',
'Mobile', 'Accessories', 'Laptop', 'Tablet', 'Mobile', 'Laptop',
'Mobile', 'Laptop'
],
'Category': [
'Electronics', 'Electronics', 'Electronics', 'Electronics',
'Electronics', 'Electronics', 'Electronics', 'Accessories',
'Electronics', 'Electronics', 'Electronics', 'Electronics',
'Electronics', 'Accessories', 'Electronics', 'Electronics',
'Electronics', 'Electronics', 'Electronics', 'Electronics'
],
'Region': [
'North', 'South', 'East', 'West', 'North', 'South', 'East', 'West', 'North', 'South', 'East', 'West', 'North', 'South', 'East', 'West', 'North', 'South',
'East', 'West'
],
'Quantity': [
5, 12, 7, 6, 15, 8, 10, 20, 9, 14, 7, 11, 18, 25, 10, 8, 16, 12, 20,
15
],
'Unit_Price': [
60000, 25000, 62000, 30000, 27000, 65000, 32000, 5000, 68000, 28000, 31000, 70000, 30000, 4500, 72000, 33000, 29000, 75000, 31000, 78000
],
'Sales': [
300000, 300000, 434000, 180000, 405000, 520000, 320000, 100000, 612000, 392000, 217000, 770000, 540000, 112500, 720000, 264000, 464000, 900000, 620000, 1170000
],
'Profit': [
60000, 45000, 85000, 27000, 65000, 90000, 85000, 25000, 120000, 40000, 70000,
130000,
48000, 20000, 110000, 60000, 35000,
150000,
95000, 190000
],
'Advertising': [
20000, 18000, 25000, 12000, 22000,
28000,
16000, 8000, 30000, 20000, 14000, 35000,
26000, 10000, 32000, 15000, 24000,
40000,
30000, 45000
]
}
df = pd.DataFrame (data)
df
```
<img width="896" height="603" alt="image" src="https://github.com/user-attachments/assets/5d778c31-19e8-4fbe-9444-884926c5bfd0" />

<img width="527" height="756" alt="image" src="https://github.com/user-attachments/assets/c8c4e73b-e42c-4499-8666-75f0c299f26e" />
<img width="577" height="703" alt="image" src="https://github.com/user-attachments/assets/9c6d014f-91f8-4cff-bb9a-9115f101a4f6" />
<img width="547" height="747" alt="image" src="https://github.com/user-attachments/assets/04368c9d-9741-49bd-a978-6137382e6d06" />
<img width="662" height="823" alt="image" src="https://github.com/user-attachments/assets/05ae7e61-4704-4023-8dea-5bea21d045dc" />
<img width="490" height="817" alt="image" src="https://github.com/user-attachments/assets/6aca33c1-b134-47de-8ccc-785636f6c064" />
<img width="575" height="707" alt="image" src="https://github.com/user-attachments/assets/e872099b-9577-4858-9895-f4c8895a6e00" />
<img width="522" height="456" alt="image" src="https://github.com/user-attachments/assets/534be48d-ec61-442f-a524-f514096a021d" />
<img width="607" height="907" alt="image" src="https://github.com/user-attachments/assets/76fd9d22-386d-416a-b0c0-25f3f985ddc6" />
<img width="577" height="636" alt="image" src="https://github.com/user-attachments/assets/267d10be-cd08-4cea-952d-6265e5e7d37f" />
<img width="931" height="715" alt="image" src="https://github.com/user-attachments/assets/bbd7ed81-ef0f-44dd-b270-34e566e4d775" />
<img width="1130" height="726" alt="image" src="https://github.com/user-attachments/assets/711c23bd-b6bc-4fd1-9446-520244788420" />
<img width="521" height="473" alt="image" src="https://github.com/user-attachments/assets/680f0020-a319-4f69-af79-287a368a2b32" />
<img width="582" height="882" alt="image" src="https://github.com/user-attachments/assets/bef7f5f6-9f71-4f72-8d7f-4d372f2efe5b" />


<img width="418" height="816" alt="image" src="https://github.com/user-attachments/assets/bc6b702a-3e90-4a3f-87f5-bb82351744f2" />

<img width="906" height="345" alt="image" src="https://github.com/user-attachments/assets/a09bdae3-3c60-48cc-aa0f-ddc4225f83ce" />




# Result:
-DATA VISUALIZATION USING SEABORN LIBRARY was executed succesfully.
