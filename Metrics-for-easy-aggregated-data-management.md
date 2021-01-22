# Managing aggregated data with SQL
SQL is great for working with raw data. SELECTs, INSERTs, DELETEs, and UPDATES work great for the CRUD (Create, Read, Update, Delete) operations. However, SQL sucks when you start working with aggregated data. Let me demonstrate it on a simple sales orders example. You'll be able to try it yourself with a simple SQLite setup described below.  

## Working with aggregated data in SQL 
I have the following data model:

![](images/demo.data.model.png)

SQL uses the ```GROUP BY``` statement for data aggregation. So if I want to slice and dice sales by product, I'll end up with this SQL query 

```
SELECT PRODUCT_NAME, SUM(ORDER_QUANTITY * PRODUCT_PRICE) AS ORDER_AMOUNT 
	FROM ORDER_LINES O 
	JOIN PRODUCT P 
		ON (P.PRODUCT_ID = O.PRODUCT_ID) 
	GROUP BY PRODUCT_NAME 
	ORDER BY 1 ASC;
```
Similarly, if I want to slice the sales by customer's city, I get: 

```
SELECT CUSTOMER_CITY, SUM(ORDER_QUANTITY * PRODUCT_PRICE) AS ORDER_AMOUNT 
	FROM ORDER_LINES O JOIN PRODUCT P ON (P.PRODUCT_ID = O.PRODUCT_ID) 
	JOIN CUSTOMER C 
		ON (C.CUSTOMER_ID = O.CUSTOMER_ID) 
	GROUP BY CUSTOMER_CITY 
	ORDER BY 1 ASC;
```
Same for trending sales by month:
```
SELECT STRFTIME('%Y/%m', ORDER_DATE), SUM(ORDER_QUANTITY * PRODUCT_PRICE) AS ORDER_AMOUNT 
	FROM ORDER_LINES O 
	JOIN PRODUCT P 
		ON (P.PRODUCT_ID = O.PRODUCT_ID) 
	GROUP BY 1 
	ORDER BY 1 ASC;
```



 



 