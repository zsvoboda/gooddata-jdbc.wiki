This tutorial describes how to run the metric-based examples from [this article](https://github.com/zsvoboda/gooddata-jdbc/wiki/SQL-and-aggregated-data:-is-there-a-better-way%3F). It uses [GoodData XAE](https://help.gooddata.com/doc/en/reporting-and-dashboards/maql-analytical-query-language/xae-extensible-analytics-engine).

# Sign up with GoodData FREE
Register for a new account with [GoodData FREE](https://www.gooddata.com/free).

# Create a new workspace
Create a new workspace in your GoodData account.

![](images/gd.create.workspace.png)

and give it a name

![](images/gd.workspace.name.png)

# Import CSV files
Click on the Import CSV files button

![](images/select.csv.png)

# Drop the CUSTOMER.csv file on the dialog

![](images/drop.customer.png)

# Name the new dataset CUSTOMER and setup columns

Name the new dataset CUSTOMER (capital letters) and select name and type for the dataset's columns  

- CUSTOMER_ID: Primary key
- CUSTOMER_NAME: Attribute
- CUSTOMER_CITY: Attribute
- CUSTOMER_REGION: Attribute
- CUSTOMER_STATE: Attribute

![](images/customer.editor.png)