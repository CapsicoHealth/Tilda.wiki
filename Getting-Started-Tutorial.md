|Previous|Main|Next|
| :--- | :---: | ---: |
|  | [[Main\|Home]] | [[Part 2 -->\|Getting Started Part 2: Development Environment]]|

In this tutorial, we'll follow the steps needed for you to get started with Tilda, and in particular, get set up for the tutorials available such as [[First Tutorial Part 1: Benefits Of A Transparent Iterative Model-Driven Approach]] and [[Second Tutorial Part 1: Compile-time Java Code Generation]].

This material is also available as a [PowerPoint presentation](https://capsicohealth.github.io/Tilda/documentation/Tilda%20-%20Getting%20Started.pptx) or a [PDF document](https://capsicohealth.github.io/Tilda/documentation/Tilda%20-%20Getting%20Started.pdf) and should take anywhere between 30mn and 60mn depending on your environment and your level of experience with the tools we recommend. We'll cover the following:
* Set up your development environment with Java, Eclipse, Tomcat and Postgres
* Create the baseline projects
* Hook up Tilda's command line utilities

# Prerequisites
We have used Tilda with very Junior teams. In general, it's better if:
* You are somewhat familiar with Java development and a Java IDE, even if coding Java is optional.
* You have some passing experience/familiarity with JSON
* You have some passing experience/familiarity with SQL

# Goals
* Tilda rests on human-readable and editable JSON-based model definitions that can be edited in any JSON-capable editor and are processed via a variety of command-line utilities:
  * Gen: validate the model(s), generate ORM code artifacts and searchable/navigatable HTML documentation
  * Docs: Outputs HTML and SQL documentation to the file system from the model(s)
* The ‘T’ in Tilda stands for “Transparent”, and all artifacts are generated in human-readable form, fully commented and documented
  * Although Tilda allows to model complex data, the framework is architected from the ground up so that all artifacts generated are clear and clean so that the connection between an element in a Tilda definition file and its impact on the runtime or database is easy to see
  * Generated code relies heavily on the Java compiler to actualize in code many patterns, so that complex migrations (moving tables, changing indices, adding/removing columns etc…) has a direct compile-time impact that can then be easily remedied with standard code editors and refactoring methodologies.
* The ‘I’ in Tilda stands for “Iterative”, and all processes and utilities when working with the framework encourage a fluid team-based iterative approach from design to deployment.
  * Migrate: migrates a database to the model(s)

# The Tutorial
  * Getting Started Part 1: Introduction
  * [[Getting Started Part 2: Development Environment]] 
  * [[Getting Started Part 3: A Beginner's Eclipse Project]] 
  * [[Getting Started Part 4: Set Up Tomcat]] 
  * [[Getting Started Part 5: Set Up The Tilda Libraries]] 
  * [[Getting Started Part 6: First Tilda Project]] 
  * [[Getting Started Part 7: Web Project]] 
  * [[Getting Started Part 8: Run Configuration For Gen]] 
  * [[Getting Started Part 9: Run Configuration For Migrate]] 
  * [[Getting Started Part 10: Tilda Definition]] 
  * [[Getting Started Part 11: Create The Initial Database With Migrate]] 
  * [[Getting Started Part 12: Conclusion]]


|Previous|Main|Next|
| :--- | :---: | ---: |
|  | [[Main\|Home]] | [[Part 2 -->\|Getting Started Part 2: Development Environment]]|
