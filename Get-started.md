# Getting Started Tutorial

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
  * [[Getting Started Part 1: Introduction]] 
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

# Development Environment
For the tutorials available on this Wiki, we’ll use the following software stack
* Java SE JDK 11.0.3
  * https://www.techspot.com/downloads/5553-java-jdk.html
* Apache Tomcat 9.0.24
  * http://tomcat.apache.org 
* Eclipse IDE for Enterprise Java Developers 2019-06 R
  * https://www.eclipse.org/downloads/packages/
  * :balloon: **NOTE**: Make sure you download the **"Enterprise Java Developer"** version of Eclipse. The plain "Java Developer" version doesn't have all the plugins we routinely use.
[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.000.eclipse-download.jpg]]

* PostgreSQL 11.5
  * https://www.postgresql.org/

Be aware that
* There are no direct dependencies on Tomcat or Eclipse. Any Servlet container or Java IDE will do if you prefer something else. But this tutorial shows how to do things in Eclipse.
* Java 8 is the minimum requirement, but we like to use the latest and greatest
* Postgres 9.6 is the minimum required, but we like to use the latest and greatest (soon to be V12 as of this writing).

We'll cover the following steps:
* Creating A New Workspace And Eclipse Project
* Setting Up Tomcat
* Setting Up The Tilda libraries
* First Tilda Project
* Web Project
* 'Run' Configurations
* Skeleton Tilda Definition File
* Creating An Initial Database


# A Beginner's Eclipse Project
* Different organizations have different standards in how they set up their Java-based projects.
* We like to set up a base-line project where dependencies and environment configurations are set up and inherited from other projects where application code lives
* The application will be composed of a few JARs and a really basic Web application
* If you are a seasoned developer, then you might want to skim through this section very quickly to get set up.
This is really targeted at beginners, younger new employees and so on…

After you have installed the baseline stack and fired up Eclipse, you are presented with a default workspace.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.001.eclipse-bare-workspace.jpg]]

We want to apply some simple customizations to get started. These are highly personal, but you might find some of the suggestions below useful:
* I have never found a use for the Task List and Outline views, so i prefer to remove them and maximize the screen real estate for the editor.
* The “Project Explorer” is nice, but I also like the “Navigator” as it gives you a view of projects that mirrors more closely the actual file system layout.
* The “Console” view will be critical for us as we use many command-line utilities
* Eclipse supports perspectives where you can customize the views you want. I have found this to not be as useful and like for example to have the “debugger” view in the main perspective
* We’ll configure Tomcat and so we also need the “Servers” view.

For the Views in your workspace, you can add new views via the “Window” menu, select “other…” to find the other views we like, and then drag and drop your views according to taste.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.002.extra-views.jpg]]

You then get this:

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.003.eclipse-customized-workspace.jpg]]

Next, create a "root" project, i.e., a project with your main dependencies that actual application projects will depend on. This helps centralize dependency maintenance and other general configurations of your environment. Right-click in the Navigator.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.004.create-jar-project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.005.create-jar-project.jpg]]

Set the project's name to “RootProject”, set the root path to `C:\Projects\TildaTutorial` for example, and disable the `module-info.java` file.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.006.create-jar-project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.007.create-jar-project.jpg]]

Export the JRE.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.008.create-jar-project.jpg]]

Don’t switch perspective. This is a personal thing and i prefer to work out of a single perspective, but your mileage may obviously vary.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.009.create-jar-project.jpg]]

You should then see the Root project in the Navigator (or the Project Explorer).

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.010.create-jar-project.jpg]]

# Set up tomcat
As mentioned earlier, Tomcat is optional and is needed if you are building Java Web apps. Even then, you may want to use another Servlet container and that is all fine. Tilda uses standard Servlet APIs and does not require heavier services from the Java EE platform.

On the “Servers” view, add a new server and pick where you installed Tomcat.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.011.setup-tomcat.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.012.setup-tomcat.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.013.setup-tomcat.jpg]]

Then right click on “RootProject” and select “Properties”, “Java Build Path”, “Libraries”, “Add Library”.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.014.setup-tomcat.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.015.setup-tomcat.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.016.setup-tomcat.jpg]]

Select Tomcat 9 (if that's what you are using).

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.017.setup-tomcat.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.018.setup-tomcat.jpg]]

Export, Apply And Close.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.019.setup-tomcat.jpg]]

# Set up the Tilda libraries
In this section, we'll add the Tilda JAR file and its dependencies. We assume here no special build infrastructure such as Maven or an Ant script for example and rely on the simple base line support in Eclipse for JAR libraries. Obviously again, your environment may call for something different, and that's fine.

Right-click on the "Root" project, Select "New" and add a “lib” folder.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.020.setup-tilda.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.021.setup-tilda.jpg]]

Download the **latest** Tilda release from [[https://github.com/CapsicoHealth/Tilda/releases]] (v0.8.3 as of this writing).

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.022.setup-tilda.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.023.setup-tilda.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.024.setup-tilda.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.025.setup-tilda.jpg]]

Then right click on “RootProject”, select “Properties”, “Java Build Path”, “Libraries”, “Add JARs”.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.026.setup-tilda.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.027.setup-tilda.jpg]]

Export all, Apply and close.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.028.setup-tilda.jpg]]

# First Tilda Project
In this section, we are going to be creating a bit of infrastructure:
* A Java project to hold our Tutorial sample
  * A Dynamic Web project to serve as our runtime baseline and which we’ll build upon in a follow-up tutorial for Java-based usages of Tilda.
  * Configuration files log4j2.xml and tilda.config.json
  * Setting up “Run Configurations” for Gen and Migrate
  * Skeleton _tilda.TildaTutorial.json file
  * Running Gen
  * Creating the TildaTutorial database
  * Running Migrate
* These steps are typically a one-time affair for any new project and take a few minutes to set up.

We want to set up a simple relationship hierarchy of projects where in the future:
* It’s easy to add new dependencies in the Root project that automatically percolate across the entire project
* Each “component” of the tutorial is packaged as a JAR and we can add more in the future
* The Web project provides an overall runtime for execution.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.029b.tutorial project.jpg]]

Sample files we'll use here are available as:
* https://github.com/CapsicoHealth/Tilda/tree/master/docs/documentation/tutorial_sample_files

Documentation for Gen can be found in
* https://github.com/CapsicoHealth/Tilda/wiki/Tilda-Command-Line-Utilities%3A-Gen

Documentation for Migrate can be found in
 * https://github.com/CapsicoHealth/Tilda/wiki/Tilda-Command-Line-Utilities%3A-Migrate

First, create a new Java project “TildaTutorial”.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.029.tutorial project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.030.tutorial project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.031.tutorial project.jpg]]

Make sure that “module-info.java” is unchecked and in the Projects tab, select “Classpath” and add “RootProject”.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.032.tutorial project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.033.tutorial project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.034.tutorial project.jpg]]

In the “Order and Export” tab, make sure all are exported.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.035.tutorial project.jpg]]

# Web Project
Create a new Dynamic Web Project “TildaTutorialWeb”, and then select “Generate web.xml deployment descriptor”.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.036.web project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.037.web project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.038.web project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.039.web project.jpg]]

Copy the files `log4j2.xml` and `tilda.config.json` from the sample files folder https://github.com/CapsicoHealth/Tilda/tree/master/docs/documentation/tutorial_sample_files into your project’s src folder.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.040.web project.jpg]]

Configure “log-path” and your database connection details to match your environment

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.041.web project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.042.web project.jpg]]

Configure the project’s java build path properties, select the “Project” tab and add “TildaTutorial” to the Classpath.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.043.web project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.044.web project.jpg]]

Configure the Web Deployment Assembly details and add the 2 projects we have created previously.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.045.web project.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.046.web project.jpg]]

We are not done yet though. If you now look at the deployment assemblies, you will notice that the RootProject is not defining its library dependencies. This is not automatic.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.046a.web project.jpg]]

We have to go back to the RootProject and make sure all the libraries are defined there as Deployment Assemblies as well. The main issue is that only after you have declared a project as a deployment dependency will Eclipse allow you to configure those dependent projects for deployment as well. So you have to take care of the Web project first, and then get back to the Root project. This is a one-time affair only.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.046b.web project.jpg]]
[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.046c.web project.jpg]]

You can now see the dependent libraries explicitly defined for deployment.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.046d.web project.jpg]]

So now, if you go back to the Web project (right-click, Properties, Deployment Assemblies), you will now see RootProject and its dependencies properly listed.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.046e.web project.jpg]]

# Run Configurations
Tilda provides command-line utilities that are easy to integrate into any IDE. In Eclipse, this is achieved via Run Configurations.

Create a new folder “scripts” for the run configurations we will create.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.047.run configurations.jpg]]

Create a new run configuration for Gen called “Gen Tilda Tutorial” with the Project set as “TildaTutorialWeb” and the main class set as “tilda.Gen”.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.048.run configurations.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.049.run configurations.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.050.run configurations.jpg]]

Parameters should be set to `${project_loc:TildaTutorial}/src/tilda_tutorial/data/_tilda.TildaTutorial.json`.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.051.run configurations.jpg]]

Save to the scripts folder you just created.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.052.run configurations.jpg]]

If you run “Gen” at this time, you will get an error since we haven’t created the Tilda definition file for the tutorial yet.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.053.run configurations.jpg]]

Next, you need to repeat the process to create a second Run Configuration for Migrate. Create a new run configuration for Migrate called “Migrate Tilda Tutorial”, Project is “TildaTutorialWeb”, main class is “tilda.Migrate”, no parameters needed. Save to the scripts folder.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.054.run configurations.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.055.run configurations.jpg]]

If you run “Migrate” at this time, the utility will hang because we haven’t created a database yet.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.056.run configurations.jpg]]

From now on, the 2 run configurations are available through the shortcuts off the menu.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.056b.run configurations.jpg]]

# Tilda Definition
Finally, we'll create a skeleton Tilda definition file and kick start the initial version of the database. Create your project’s folder structure as “/tilda_tutorial/data”. Copy the file `_tilda.TildaTutorial.json` from the samples file folder https://github.com/CapsicoHealth/Tilda/tree/master/docs/documentation/tutorial_sample_files.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.057.tilda definition.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.057b.tilda definition.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.057c.tilda definition.jpg]]

Now run Gen again and get a Woohoo!

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.058.tilda definition.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.059.tilda definition.jpg]]

Once complete, Gen has generated several artifacts. Refresh your workspace so generated files are picked up.
* Make sure no node is selected in the Navigator. Simply click on any node and then Ctrl-Click it again to unselect it
* Right click on a white space in the navigator and select “Refresh”
* Every Gen requires a Refresh

You can see a new _Tilda sub-folder has been created with files in there.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.059b.tilda definition.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.059c.tilda definition.jpg]]

# Create The Initial Database
Create the TildaTutorial database using your favorite DB tool (e.g., PGAdmin, Toad, Azure Studio or DBeaver). Here we use [[DBeaver|https://dbeaver.io/]].

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.060.tilda definition.jpg]]

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.061.tilda definition.jpg]]

You can now run Migrate and get a Woohoo!

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.062.tilda definition.jpg]]

The logs are rich about what's going on and are essentially composed of 6 parts. The initialization, for the first time, will show some errors since the database is effectively empty. Those errors can be ignored.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.063.tilda definition.jpg]]

The utility prompts to start the analysis and warns you about having a backup. Although the Migrate utility is designed to not be destructive (it won't drop tables or columns for example), there is always a risk for any migration that something may go wrong, so having a backup is simply a good practice. Press ‘y’ followed by enter.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.063b.tilda definition.jpg]]

A second warning will show up if you are using a superadmin account (e.g., postgres). For Dev, it’s OK to run with the “postgres” admin account, but the utility flags this as a risk. In prod, you would not use a super user account.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.063c.tilda definition.jpg]]

The analysis yields a number of migration steps for your review. Type “yes” and enter to start the migration proper. Note how so far we only have an empty schema for the TildaTutorial app. Two supporting schemas TILDA and TILDATMP are created to support the database-level runtime portion of Tilda. See [[The Tilda Common Helper Database Functions|https://github.com/CapsicoHealth/Tilda/wiki/Tilda-Common-Helper-Database-Functions]] for example of what is provided.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.063d.tilda definition.jpg]]

Migrate also manages the necessary roles in the database for further work.

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.063e.tilda definition.jpg]]

And in the end, you should get a happy Woohoo!

[[https://capsicohealth.github.io/Tilda/documentation/img/tutorial_01_get_started/tutorial.063f.tilda definition.jpg]]

You can check the DB to see the new schemas and tables created.

# Conclusion
At this point, you have the infrastructure in place to do your development with Tilda
* We have used eclipse here, but any java IDE with the ability to run command-like tools can work.
* We have done a Root/Jar/Web configuration of projects, but other configurations and approaches are entirely doable as well: Tilda doesn’t dictate any of this.
* Some people use notepad++ and the command line for their work
* You can use whatever DB tool you like to work against the database.

There are two tutorials which build on this “getting started” guide in the Wiki.
* [[First Tutorial Part 1: Benefits Of A Transparent Iterative Model-Driven Approach]] 
* [[Second Tutorial Part 1: Compile-time Java Code Generation]]
