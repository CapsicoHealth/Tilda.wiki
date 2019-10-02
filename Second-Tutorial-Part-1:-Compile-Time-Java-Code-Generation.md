|Previous|Main|Next|
| :--- | :---: | ---: |
|  | [[Main\|Exploring Tilda: A 4-way Path]] | [[Part 2 -->\|Second Tutorial Part 2: Basic Scenario]]|


# This Tutorial
In the [[First Tutorial|First Tutorial Part 1: Benefits Of A Transparent Iterative Model-Driven Approach]], we explored the modeling capabilities of Tilda and the ability to iteratively define tables and complex views. For some projects, this may be all you need to do: maintain a rich schema, produce documentation, enjoy automated iterative deployments with automated migrations. This is a simple way to use Tilda with at the core simple managed SQL-based assets (DDL files). This is applicable for example for data warehouse projects or schemas in general where data population and access is done via tools (for example, an ETL suite such as Pentaho Kettle to populate the database and a reporting tool such as Tableau to display data).

For some other projects however, you may want to access the data through an application, for example, a Java-based Web application. In this tutorial, we'll cover the basic architecture of the Java code Tilda generates and how to use them, in particular:
* Reading and writing from tables
* Reading from views
* Methods of access via indices and queries
* Data export capabilities
* Custom where-clauses
* Custom queries

We expect someone to take about 45mn to get through this 12-parts material, and an accompanying video that shows an actual development session takes between 60 and 90mn to go through. The parts are:
  * First Tutorial Part 1: Benefits Of A Transparent Iterative Model-Driven Approach
  * [[First Tutorial Part 2: Basic Scenario]]