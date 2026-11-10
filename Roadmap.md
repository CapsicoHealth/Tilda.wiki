# What's The Plan?
As we near closing 2026 and get to release a mature v2.7 of Tilda, we are starting to look forward to 2027 and our priorities. We have essentially four:
* Tooling
* Tooling
* Tooling
* Database support

Joking aside, Tilda offers many advanced features and tooling is currently where Tilda is the weakest. We need a tool for people to edit models and manage the command line utilities in an integrated way. We want a web-based tool powered via a local minimal command-line tomcat instance (which we have already prototyped). We also want deeper git/github integration for the many teams using Tilda for building and deploying schemas and forego the Java/Javascript/JSON application sides.

Additionally, although we are total fans of [PostgreSQL](https://www.postgresql.org/) and likely to remain so for the foreseable future, and this was clearly our priority for the past many years, we recognize that other databases are also important. Especially in the Healthcare industry where we do most of our work, SQLServer is important to support. We have done a lot of work to prepare for that. In 2026, we prioritize work for BigQuery bringing full schema-level features, including migration, to work on BigQuery which has become essential for large cloud-based workloads.

# Tooling
For many people, the flexibility of the command line tools Tilda provides, and the JSON syntax is easy to learn and use in flexible ways (copy/paste galore). But even more people and organizations might be able to use Tilda if it had more graphical and integrated tooling.

We see the following collection of requirements being key:
- An advanced JSON editor with syntax highlighting, syntax auto-complete and contents auto-complete. We do that by providing a JSON-Schema definition of the platform to be used by existing tools.
- A graphical ER view of Tilda models including wizards to edit all aspects of the Tilda model without having to ever look at the JSON definitions.
- A seamless back and forth between the visual ER tool and the JSON editor, in particular, with complete formatting preservation and full round-tripping.
- Integration of the Gen/Refresh/Migrate development cycle for Tilda.
- Support a modeling-only or Java-development ways of using Tilda.

We have been oscillating between three approaches: Browser, Electron, or Eclipse. We currently believe that a browser based approach with a local apache tomcat server is best.

# Database Support
Supporting more database is critical to the long term success of the platform. We see the following priorities:
* SQLServer 2016+
* More BigQuery

# New Features
There will certainly additional core features that will also be addressed. The main [github project](https://github.com/CapsicoHealth/Tilda/projects/1) tracks all of that.

