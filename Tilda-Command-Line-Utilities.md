Tilda provides a number of command-line utilities to manage various processes involved when using the framework. Key utilities are available to generate code, migrate database, reverse engineer existing databases and so on. Additionally, there some purely utilitarian utilities that have enabled us to create cross-platform scripts using basic tasks such as counting lines, generating a password hash etc...

🎈 **NOTE**: All those utilities provide command-line help if called without any parameter, and expect the classpath to be set up properly when calling them via a java.exe command line. A typical Windows CMD script can be found in [java_run.cmd](https://github.com/CapsicoHealth/Tilda/blob/master/scripts/java_run.cmd)

# Main Utilities
## Gen
This utility is central to Tilda as it takes the JSON files that define your models and generate a variety of artifacts, including Java code for ORM functionality, JSON and CSV import and export code generation, SQL scripts, Migration scripts, as well as fully browsable and searchable documentation.

## Docs
This utility extracts HTML documentation and SQL scripts from a deployed environment (via component JARs).

## Migrate
This utility takes the model definitions available in a deployed environment and will migrate the database target to match. It is multi-tenant aware and can migrate multiple databases in a cluster simultaneously.

## Load
This utility implements efficient CSV loading including various modes such as INSERT or UPSERT. It is multi-tenant aware and can import large CSV-based datasets across multiple databases in a cluster.

## Import
This utility implements a general entry point for richer JSON-based dataset importing which allows more flexibility than the CSV-based load, and is backed by custom code plugin to load various aspects of your models. This utility is multi-tenant aware and can import multiple JSON-based sample datasets across multiple databases in a cluster

## Reverse
This utility can take a pre-existing database schema and generate Tilda JSON model definition files automatically in most cases.

# Secondary Helper Utilities
## LineCount
This is a simple utility to count lines in a file. We encountered a case where we wanted to check the integrity of some CSV files that has over 100 million lines. Using traditional count utilities was a pain and often difficult for people working on Linux not familiar with all the command line richness that already exists there. So we created this simple utility that can take in multiple file names, and counts lines with regular progress updates.

**Syntax**
```batchfile
java_run tilda.LineCount <file_name>+
```
**Sample Output**
```
java_run tilda.LineCount C:\Projects\repos\CMSData\data\claims.csv C:\Projects\repos\CMSData\data\claims_processed.csv

1003.231139.527| Counting lines in 'C:\Projects\repos\CMSData\data\claims.csv'.
1003.231142.733| Processed 5,000,000 lines so far at 1,562,908.4 lines/s.
1003.231144.960| Processed 10,000,000 lines so far at 1,838,212.1 lines/s.
1003.231146.795| Processed 15,000,000 lines so far at 2,063,983.4 lines/s.
1003.231147.666| Processed 17,377,462 lines for 'C:\Projects\repos\CMSData\data\claims.csv' in 8s 143ms (2,133,846.8 lines/s).
1003.231147.666| Counting lines in 'C:\Projects\repos\CMSData\data\claims_processed.csv'.
1003.231150.288| Processed 5,000,000 lines so far at 1,906,961.0 lines/s.
1003.231152.571| Processed 10,000,000 lines so far at 2,043,553.1 lines/s.
1003.231154.644| Processed 13,622,500 lines for 'C:\Projects\repos\CMSData\data\claims_processed.csv' in 6s 971ms (1,953,980.1 lines/s).
1003.231154.644| DONE
```

## PswdHash
**Syntax**
```batchfile
java_run tilda.PswdHash <clear_text>+
```
**Sample Output**
```
java_run tilda.PswdHash 1234567890

ErAyJqbYvpxujNXlXcbHkgyqo53xSquS1ePqk0DRyKTT0LjkMU8fbvExukvxzrkYarh8gBrw1clbG++4ztriuQ==
```


## SearchAndReplace
