This short article describes how to access GoodData workspace from Apache Zeppelin notebook. 

# Download GoodData JDBC driver 

Download the latest version of the [GoodData JDBC Driver](https://github.com/zsvoboda/gooddata-jdbc/releases) (check the assets list). 

# Install Apache Zeppelin 

I use the official Docker image and follow the [setup described in the Zeppelin documentation](https://zeppelin.apache.org/download.html).  

# Map the Docker image directories to local disk

Create this directory structure in your home directory:

```
zeppelin
+- lib
+- logs
+- notebook 
```

Copy the [GoodData JDBC Driver JAR](https://github.com/zsvoboda/gooddata-jdbc/releases) (e.g. gooddata-jdbc-0.74.jar) to the lib directory.

# Run the Docker image

```
docker run -p 8080:8080 --rm -v ~/zeppelin/logs:/logs -v ~/zeppelin/notebook:/notebook -v ~/zeppelin/lib:/java-lib -e ZEPPELIN_LOG_DIR='/logs' -e ZEPPELIN_NOTEBOOK_DIR='/notebook' --name zeppelin apache/zeppelin:0.9.0
```

# Create GoodData interpreter

Create a new JDBC interpreter.

![](images/gd.create.interpreter.png)

Select ```jdbc``` interpreter group.

![](images/gd.select.jdbc.interpreter.group.png)

Fill interpreter's JDBC properties

-  *default.url* : ```jdbc:gd://<your-gooddata-server-domain>/gdc/projects/<your-gooddata-workspace-id>```
-  *default.user* : your GoodData username
-  *default.password* : your GoodData password
-  *default.driver* : ```com.gooddata.jdbc.driver.AfmDriver```

*NOTE:* You can use this [guide to creating a demo GoodData workspace](https://github.com/zsvoboda/gooddata-jdbc/wiki/GoodData-metrics-tutorial).

![](images/gd.jdbc.driver.props.png)

Add the JDBC driver file in the mapped local directory to the _Dependencies_ section

![](images/gd.jdbc.driver.deps.png)

Later you can always find the GoodData interpreter, edit it, and restart it

![](images/gd.find.interpreter.png)

# Create new notebook

Create a new Zeppelin notebook 

![](images/gd.create.new.notebook.png)

Use the newly created _GoodData_ interpreter

![](images/gd.use.gooddata.interpreter.png)

# Query GoodData workspace

Query GoodData workspace. If you followed the [guide to creating a demo GoodData workspace](https://github.com/zsvoboda/gooddata-jdbc/wiki/GoodData-metrics-tutorial), you can see [couple example queries here](https://github.com/zsvoboda/gooddata-jdbc/blob/main/scripts/orders.maql)

![](images/gd.zeppelin.query.png)

# Play with the data visualizations

![](images/gd.zeppelin.table.png)

![](images/gd.zeppelin.viz.png)

# Enjoy and send me your Zeppelin scripts!











 









