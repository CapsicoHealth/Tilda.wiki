|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 2\|Second Tutorial Part 2: Basic Scenario]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 4 -->\|Second Tutorial Part 4: Indices and Queries]]|

# Connection Management
Tilda wraps the standard JDBC Connection objects and adds a few extras. We also reuse the 
[Apache Commons DBCP2 library](https://commons.apache.org/proper/commons-dbcp/) to do pooling. The main classes are:
* tilda.db.Connection ([JavaDocs](https://capsicohealth.github.io/Tilda/javadocs/tilda/db/Connection.html), [Source](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/Connection.java)) builds upon [java.sql.Connection](https://www.google.com/search?q=java.sql.Connection).
* tilda.db.ConnectionPool ([JavaDocs](https://capsicohealth.github.io/Tilda/javadocs/tilda/db/ConnectionPool.html), [Source](https://github.com/CapsicoHealth/Tilda/blob/master/src/tilda/db/ConnectionPool.java)) builds upon [org.apache.commons.dbcp2.BasicDataSource](https://www.google.com/search?q=org.apache.commons.dbcp2.BasicDataSource).

```java
package tilda_tutorial;

import java.sql.SQLException;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

import tilda.db.Connection;
import tilda.db.ConnectionPool;

public class Sample
  {

    protected static final Logger LOG = LogManager.getLogger(Sample.class.getName());

    public static void main(String[] args)
      {

        // The tilda.db.Connection class wraps the standard JDBC Connection
        // class and is expected to behave the same way while offering 
        // additional capabilities.
        Connection C = null;

        try
          {
            // The tilda.db.ConnectionPool class manages initialization
            // time aspects of Tilda, and builds on top of 
            // org.apache.commons.dbcp2.BasicDataSource.
            C = ConnectionPool.get("MAIN");

            LOG.info("===== TEST 1 ============================================");

            // Calling our logic and committing or rollbacking as appropriate.   
            if (Test1(C) == true)
              C.commit();
            else
              C.rollback();
          }
        catch (Exception E)
          {
            LOG.error("An exception occurred\n", E);
          }
        finally
          {
            if (C != null)
              try
                {
                  // Resource cleanup with a rollback by default.
                  C.rollback();

                  // The connection is managed by th econnection pool, so 
                  // close() implicitly returns the connection to the pool.
                  C.close();
                }
              catch (SQLException E)
                {
                }
          }

      }

    private static boolean Test1(Connection C)
    throws Exception
      {
        return false;
      }

  }

```

# Code Structure
When you run Gen, Tilda generates a number of artifacts. In the first tutorial, we looked at the SQL and database-side artifacts that could be used in and of themselves. In this tutorial, we look at the Java artifacts and the overall programming model they expose. First, you have to understand the basics of those artifacts:
- By convention (you can make your own, but do establish one), we create a package called ```data``` where all the Tilda generated code and data-access layer is going to be located.
- 


# Reading And Writing Data
Let's start with the top of the pyramid and then explore deeper as needed. With the model as currently defined, Tilda generates a number of Java classes that can be used to access data. The code is simple and hopefully obvious.

The JavaDocs generated show the main information about that class, and its underlying table definition:

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_02_java_app/tutorial_03.001.part3.jpg]]

# Basic main class

# Creating Data

# Writing Data