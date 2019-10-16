|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 2\|Second Tutorial Part 2: Basic Scenario]]  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 4 -->\|Second Tutorial Part 4: Indices and Queries]]|

# Connection Management
Tilda wraps the standard JDBC Connection objects and adds a few extras. See 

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

        Connection C = null;

        try
          {
            C = ConnectionPool.get("MAIN");
            LOG.info("===== TEST 1 ===============================================================================");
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
                  C.rollback();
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

# Reading And Writing Data
Let's start with the top of the pyramid and then explore deeper as needed. With the model as currently defined, Tilda generates a number of Java classes that can be used to access data. The code is simple and hopefully obvious.



# Basic main class

# Creating Data

# Writing Data