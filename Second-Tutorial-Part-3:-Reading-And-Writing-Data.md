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

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_03_java_app/tutorial_03.001.part3.jpg]]

- By convention (you can make your own, but do establish one), we create a package called ```data``` where all the Tilda generated code and data-access layer is going to be located.
- Tilda creates a folder called ```_Tilda``` where its generated artifacts are created. These files are fully javadoc'ed and are human readable (the 'T' in Tilda is for Transparency) but shouldn't be touched: they get completely rewritten every time Gen is executed. The name ```_Tilda``` has an underscore in front of it, an uncommon practice in Java regarding how to name packages, but most IDEs show packages and files by alphabetical order, so we wanted that package to show up first consistently across any project for easy identification.
- As we have seen in the first tutorial, an SQL and an HTML file are generated for the DDL needed for defining the schema and all its objects, and the HTML documentation.
- In addition, for every table/view generated in the model, 2 classes are generated: ```TILDA__XXX.java``` and ```TILDA__XXX_Factory.java```. We will go into the details of those classes in more details later on. They are prefixed with ```TILDA__``` for two reasons: (1) to make them look like generated things and avoid being used in your app, and (2) to also avoid these classes from getting auto-completed in modern IDEs vs the application-level classes.
- Finally, there is a ```TILDA__1.0.java``` class that contains schema-level logic and reusable code for all the entity-related classes.
- In the ```data``` folder, application-level classes are generated for developers to put their custom data access logic there. The class ```Xxx_Data.java``` inherits from ```_Tilda/TILDA__XXX.java``` and ```Xxx_Factory.java``` inherits from ```_Tilda/TILDA__XXX_Factory.java```. All Tilda code creates instances of app-level classes, and the underlying Tilda classes are not instantiatable directly.
- As their name indicate, the ```Xxx_Data``` class represents an instance of a record in a data store, and the ```Xxx_Factory``` class contains factory-level methods to create instances of the data class or handle various transformations (such as JSON or CSV serialization/deserialization).
- Note that a single entity defined in the Tilda JSON definition file may result in multiple java-level objects to be generated (such as with View Realization which we use in this tutorial, or table cloning).

# Basic APIs


# Reading And Writing Data
Let's start with the top of the pyramid and then explore deeper as needed. With the model as currently defined, Tilda generates a number of Java classes that can be used to access data. The code is simple and hopefully obvious.

The JavaDocs generated show the main information about that class, and its underlying table definition:

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_02_java_app/tutorial_03.001.part3.jpg]]

# Basic main class

# Creating Data

# Writing Data