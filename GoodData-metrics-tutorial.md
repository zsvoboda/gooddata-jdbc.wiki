This tutorial describes how to run the metric-based examples from [this article](https://github.com/zsvoboda/gooddata-jdbc/wiki/SQL-and-aggregated-data:-is-there-a-better-way%3F). It uses [GoodData XAE](https://help.gooddata.com/doc/en/reporting-and-dashboards/maql-analytical-query-language/xae-extensible-analytics-engine). 

You can also check a [tutorial that shows the SQL version of the queries here](https://github.com/zsvoboda/gooddata-jdbc/wiki/Data-aggregation-in-SQL-Tutorial).

# Sign up with GoodData FREE
Register for a new account with [GoodData FREE](https://www.gooddata.com/free).

# Check out the CSV files

You'll need three CSV files to setup the GoodData XAE. 

- [CUSTOMER.CSV](https://github.com/zsvoboda/gooddata-jdbc/blob/main/data/csv/CUSTOMER.csv)
- [PRODUCT.CSV](https://github.com/zsvoboda/gooddata-jdbc/blob/main/data/csv/PRODUCT.csv)
- [ORDER_LINES.CSV](https://github.com/zsvoboda/gooddata-jdbc/blob/main/data/csv/ORDER_LINES.csv)

Download them one by one or checkout the whole repository using git:

```
git clone https://github.com/zsvoboda/gooddata-jdbc.git
```

# Create a new workspace
Create a new workspace in your GoodData account.

![](images/gd.create.workspace.png)

and give it a name

![](images/gd.workspace.name.png)

# Import CSV files
Click on the Import CSV files button

![](images/select.csv.png)

# Create Logical Data Model (LDM) 

The LDM captures relationships between data, for your metric definitions and selects don't have to specify joins. 

## Create _CUSTOMER_ dataset 

Drop the CUSTOMER.csv file on the dialog

![](images/drop.customer.png)

### Name the new dataset CUSTOMER and setup columns

Name the new dataset _CUSTOMER_ (capital letters) and select name and type for the dataset's columns  

- _CUSTOMER_ID_: Primary key
- _CUSTOMER_NAME_: Attribute
- _CUSTOMER_CITY_: Attribute
- _CUSTOMER_REGION_: Attribute
- _CUSTOMER_STATE_: Attribute

![](images/customer.editor.png)

Your LDM should look like this

![](images/canvas.1.png)

## Create _PRODUCT_ dataset 

Again, drop the PRODUCT.csv file on the LDM canvas, name the new dataset _PRODUCT_. Name and type the columns:

- _PRODUCT_ID_: Primary key
- _PRODUCT_NAME_: Attribute
- _PRODUCT_CATEGORY_: Attribute
- _PRODUCT_PRICE_: Measure

![](images/product.editor.png)

Your LDM should look like this

![](images/canvas.2.png)

## Create _ORDER_LINES_ dataset

Finally, drop the ORDER_LINES.csv file on the LDM canvas. Name the new dataset _ORDER_LINES_ and set up it's columns in the following way:

- _ORDER_LINES_ID_: Primary key
- _ORDER_ID_: Attribute
- _PRODUCT_: Reference to the _PRODUCT_ dataset
- _CUSTOMER_: Reference to the _CUSTOMER_ dataset
- _ORDER_STATUS_: Attribute
- _ORDER_DATE_: Date (yyyy-MM-dd)
- _ORDER_QUANTITY_: Measure

![](images/order.line.editor.png)

### Selecting references to other datasets

Select the _PRODUCT_ dataset reference 

![](images/reference.product.png)

Select the _CUSTOMER_ dataset reference 

![](images/reference.customer.png)

## Publish the LDM

Your final LDM should look like this

![](images/canvas.3.png)

Publish the LDM by clicking on the _Publish_ button.

![](images/publish.ldm.png)

Make sure that the _Upload data from imported CSV files_ checkbox remains checked before pushing the _Publish_ button.

![](images/publish.dialog.png)

# Connect your GoodData workspace from DBeaver 

## Download DBeaver

Download [DBeaver](https://dbeaver.io/download/) for your operating system and install it. Browse the [DBeaver documentation](https://github.com/dbeaver/dbeaver/wiki) if you run into trouble. 

## Download GoodData JDBC driver 

Download the latest version of the [GoodData JDBC Driver](https://github.com/zsvoboda/gooddata-jdbc/releases) (check the assets list) and store the JDBC driver somewhere on your disk. 

## Connect GoodData workspace from DBeaver

Start DBeaver and create a new driver from _Database / Driver Manager_ menu. Click on _New_ button. 

![](images/driver.manager.png)

Fill the following values in the _Driver Manager_ dialog:

- _Driver Name_: _GoodData Workspace_ 
- _Class Name_: _com.gooddata.jdbc.driver.AfmDriver_
- _URL Template_: _jdbc:gd://<your-gd-domain-name>/gdc/projects/<your-workspace-id>_
    - _<your-gd-domain-name>_ is your GoodData FREE server name (e.g. ftyue..na.gooddata.com)
    - _<your-workspace-id>_ is your GoodData workspace ID. A 32 character long hash from your GoodData browser URL (e.g. _c6twzq9razmtx5d1plhdlf27usf1j47e_)

You also must reference the JDBC JAR file that you just downloaded by clicking on the _Add File_ button.

![](images/driver.manager.dialog.png)

Finally, use the new driver to create a new DBeaver connection by selecting the Start _Database / New Database Connection_ menu item.

Search for _GoodData_ and select the _GoodData Workspace_ item. 

![](images/new.connection.png)

and fill your GoodData username and password on the next screen. Click _Finish_ and you are done.

# Connect your new datasource and open SQL editor

The new datasource should appear in the left DBeaver pane. Right-click on it and select _Connect_ from the popup menu. After few seconds, you should be connected. 

![](images/connection.png)

Expand the connection item and you should see all CSV columns in the hierarchy under the new connection. 

![](images/hierarchy.png) 

Open a new SQL editor by right-clicking on the connection and selecting _SQL Editor_ from the popup menu.

![](images/sql.editor.png) 

# Execute queries

```
CREATE METRIC "REVENUE" AS SELECT SUM("ORDER_QUANTITY" * "PRODUCT_PRICE");
CREATE METRIC "QUANTITY" AS SELECT SUM("ORDER_QUANTITY");
```

Now you can execute additional queries from this [article](https://github.com/zsvoboda/gooddata-jdbc/wiki/SQL-and-aggregated-data:-is-there-a-better-way%3F). The queries are also in this [script file](https://github.com/zsvoboda/gooddata-jdbc/blob/main/scripts/orders.maql)

# Visualizing data in GoodData 

After you create the metrics via executing all ```CREATE METRIC``` statements from the script, you can click on the _Analyze_ menu in GoodData browser window and visualize your data. 

![](images/analyze.png)   

# Learning more about GoodData

Check out [GoodData Learn](https://www.gooddata.com/learn) for documentation, getting started guides, university courses, and community forum.

You can also read [this tutorial that shows the SQL version of the queries from this article](https://github.com/zsvoboda/gooddata-jdbc/wiki/Data-aggregation-in-SQL-Tutorial).










