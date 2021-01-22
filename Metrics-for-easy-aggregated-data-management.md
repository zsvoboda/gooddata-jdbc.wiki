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

Same for trending sales by month (I use the SQLite date formatting):

```
SELECT STRFTIME('%Y/%m', ORDER_DATE), SUM(ORDER_QUANTITY * PRODUCT_PRICE) AS ORDER_AMOUNT 
	FROM ORDER_LINES O 
	JOIN PRODUCT P 
		ON (P.PRODUCT_ID = O.PRODUCT_ID) 
	GROUP BY 1 
	ORDER BY 1 ASC;
```

The aggregation queries have a lot in common. However, with SQL, I always need to write the correct joins, grouping, etc.  

## Is there a better way?

Let me look at the three scenarios above from a more high-level perspective. In all cases, we work with the same number, the ```SUM(ORDER_QUANTITY * PRODUCT_PRICE)``` that we want to aggregate by ```PRODUCT_NAME```, ```CUSTOMER_CITY```, or by the ```ORDER_DATE```. Let's call it REVENUE for now. Wouldn't it be great if SQL had a good, simple representation for the REVENUE? A representation that I can reuse in a simple way in all queries above to make them much simpler? I wish I can make these queries as simple as this:

```
SELECT PRODUCT_NAME, REVENUE
```

```
SELECT CUSTOMER_CITY, REVENUE
```

```
SELECT STRFTIME('%Y/%m', ORDER_DATE)
```

### Get rid of the joins
The first thing that I'd get rid of are the joins. They are always the same. I'd like to define them in the SQL data model once and don't specify it in every query. I can perhaps use referential integrity constraints (primary keys and foreign keys) for the definition and preprocess the simplified queries to enrich them with the ```JOIN``` conditions inferred from the foreign keys. Check.

### Remove the GROUP BYs
The SQL ```GROUP BY``` clauses can also be generated. I can perhaps use the supported SQL syntax ```GROUP BY 1,2,3,...``` to make the preprocessing simpler. Check.






 



 