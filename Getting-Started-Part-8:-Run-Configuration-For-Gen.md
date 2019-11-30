|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 7\|Getting Started Part 7: Web Project]] | [[Main\|Home]] | [[Part 9 -->\|Getting Started Part 9: Run Configuration For Migrate]]|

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

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 7\|Getting Started Part 7: Web Project]] | [[Main\|Home]] | [[Part 9 -->\|Getting Started Part 9: Run Configuration For Migrate]]|
