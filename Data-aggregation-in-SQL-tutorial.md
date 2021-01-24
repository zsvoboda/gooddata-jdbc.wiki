This tutorial describes how to run the SQL-based examples from [this article](https://github.com/zsvoboda/gooddata-jdbc/wiki/SQL-and-aggregated-data:-is-there-a-better-way%3F). 

You can also check a [GoodData XAE version](https://github.com/zsvoboda/gooddata-jdbc/wiki/GoodData-metrics-tutorial) of the queries below.

# Files

I use [DBeaver](https://dbeaver.io/) console and [SQLite](https://www.sqlite.org/index.html) database engine. You can download the [SQLite database file](https://github.com/zsvoboda/gooddata-jdbc/blob/main/data/sqlite/orders.db) with the tutorial data. Also, you can find all SQL statements used in this tutorial in this [script file](https://github.com/zsvoboda/gooddata-jdbc/blob/main/scripts/orders.sql). 

# Check out tutorial files

```
git clone https://github.com/zsvoboda/gooddata-jdbc.git
```

or download the repository files as a [ZIP file](https://github.com/zsvoboda/gooddata-jdbc/archive/main.zip). Alternatively, you can download just following files:

- [SQLite database file with data](https://github.com/zsvoboda/gooddata-jdbc/blob/main/data/sqlite/orders.db)
- [SQL script](https://github.com/zsvoboda/gooddata-jdbc/blob/main/scripts/orders.sql)

# Download DBeaver

Download [DBeaver](https://dbeaver.io/download/) for your operating system and install it. Browse the [DBeaver documentation](https://github.com/dbeaver/dbeaver/wiki) if you run into trouble. 

# Setup SQLite database in DBeaver

Start DBeaver and create a new connection _Database / New Database Connection_

![](images/dbeaver.new.connection.png)

# Select the SQlite database 

![](images/dbeaver.select.sqllite.png)

# Select the ```orders.db``` file 

![](images/dbeaver.orders.db.file.png)

# Run the SQL statements 

All SQL statements are in [this script file](https://github.com/zsvoboda/gooddata-jdbc/blob/main/scripts/orders.sql). 

Read the [original article](https://github.com/zsvoboda/gooddata-jdbc/wiki/SQL-and-aggregated-data:-is-there-a-better-way%3F) for the query descriptions. 

You can also read the [tutorial that shows how the queries above can be simplified with GoodData XAE](https://github.com/zsvoboda/gooddata-jdbc/wiki/GoodData-metrics-tutorial) of the queries below.




