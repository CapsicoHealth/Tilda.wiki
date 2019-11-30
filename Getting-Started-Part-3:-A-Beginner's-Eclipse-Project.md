|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 2\|Getting Started Part 2: Development Environment]] | [[Main\|Home]] | [[Part 4 -->\|Getting Started Part 4: Set Up Tomcat]]|

Different organizations have different standards in how they set up their Java-based projects.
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

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 2\|Getting Started Part 2: Development Environment]] | [[Main\|Home]] | [[Part 4 -->\|Getting Started Part 4: Set Up Tomcat]]|
