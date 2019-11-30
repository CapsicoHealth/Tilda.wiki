|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 6\|Getting Started Part 6: First Tilda Project]] | [[Main\|Home]] | [[Part 8 -->\|Getting Started Part 8: Run Configuration For Gen]]|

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

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 6\|Getting Started Part 6: First Tilda Project]] | [[Main\|Home]] | [[Part 8 -->\|Getting Started Part 8: Run Configuration For Gen]]|
