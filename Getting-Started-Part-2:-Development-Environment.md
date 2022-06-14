|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 1\|Getting Started Tutorial]] | [[Main\|Home]] | [[Part 3 -->\|Getting Started Part 3: A Beginner's Eclipse Project]]|

For the tutorials available on this Wiki, we’ll use the following software stack although you should get the latest and greatest versions available at the time you do the tutorials.
* Java SE JDK 11.0.3
  * https://www.techspot.com/downloads/5553-java-jdk.html
* Apache Tomcat 9.0.24
  * http://tomcat.apache.org 
* Eclipse IDE for Enterprise Java Developers 2019-06 R
  * https://www.eclipse.org/downloads/packages/
  * :balloon: **NOTE**: As of 2022-06, there is still a compatibility issue between Eclipse and the Google Cloud Toolkit (which Tilda might use for FHIR and BigQuery functionality starting with V2). Please download the 2021-09 JEE version of Eclipse until further notice https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/2021-09/R/eclipse-jee-2021-09-R-win32-x86_64.zip.
  * :balloon: **NOTE**: Make sure you download the **"Enterprise Java Developer"** version of Eclipse. The plain "Java Developer" version doesn't have all the plugins we routinely use.
[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.000.eclipse-download.jpg]]

* PostgreSQL 11.5
  * https://www.postgresql.org/

Be aware that
* There are no direct dependencies on Tomcat or Eclipse. Any Servlet container or Java IDE will do if you prefer something else. But this tutorial shows how to do things in Eclipse.
* Java 8 is the minimum requirement, but do use the latest and greatest available if possible.
* Postgres 9.6 is the minimum required, but do use the latest and greatest available if possible (soon to be V12 as of this writing).

We'll cover the following steps:
* Creating A New Workspace And Eclipse Project
* Setting Up Tomcat
* Setting Up The Tilda libraries
* First Tilda Project
* Web Project
* 'Run' Configurations
* Skeleton Tilda Definition File
* Creating An Initial Database

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 1\|Getting Started Tutorial]] | [[Main\|Home]] | [[Part 3 -->\|Getting Started Part 3: A Beginner's Eclipse Project]]|
