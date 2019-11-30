|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 10\|Getting Started Part 10: Tilda Definition]] | [[Main\|Home]] | [[Part 12 -->\|Getting Started Part 12: Conclusion]]|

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

|Previous|Main|Next|
| :--- | :---: | ---: |
|[[<-- Part 10\|Getting Started Part 10: Tilda Definition]] | [[Main\|Home]] | [[Part 12 -->\|Getting Started Part 12: Conclusion]]|