# What's The Plan?
As we near closing 2019 and get to release an official V1.0 of Tilda, we are starting to look forward to 2020 and our priorities. We have essentially four:
* Tooling
* Tooling
* Tooling
* Database support

Joking aside, Tilda offers many advanced features tooling is currently where Tilda is the weakest. We need a tool for people to edit models and manage the command line utilities in an integrated way. At this time, we believe an Eclipse-based plugin would serve us best. We have been encouraged by tools such as [DBeaver](https://dbeaver.io/) that provide lightweight and fast support for database-driven tools, so we could emulate that. Tilda is also very Java-oriented and so Eclipse does make some sense.

Additionally, although we are total fans of [PostgreSQL](https://www.postgresql.org/) and likely to remain so for the foreseable future, and this was clearly our priority for the past 2 years, we recognize that other databases are also important. Especially in the Healthcare industry where we do most of our work, SQLServer is important to support. Supporting mySQL is also something we have been asked several times. There is also the wish to support other big-data platforms or noSQL solutions.

# Tooling
For many people, the flexibility of the command line tools Tilda provides, and the JSON syntax is easy to learn and use in flexible ways (copy/paste galore). But even more people and organizations might be able to use Tilda if it had more graphical and integrated tooling.

We see the following collection of requirements being key:
- An advanced JSON editor with syntax highlighting, syntax auto-complete and contents auto-complete.
- A graphical ER view of Tilda models including wizards to edit all aspects of the Tilda model without having to ever look at the JSON definitions.
- A seamless back and forth between the visual ER tool and the JSON editor, in particular, with complete formatting preservation and full round-tripping.
- Integration of the Gen/Refresh/Migrate development cycle for Tilda.
- Support a modeling-only or Java-development ways of using Tilda.

We have been oscillating between three approaches: Browser, Electron, or Eclipse. We currently believe that an Eclipse-based pluggin would provide for the best experience and flexibility.

# Database Support
Supporting more database is critical to the long term success of the platform. We see the following priorities:
* SQLServer 2012+
* mySQL 5.7+

# New Features
There will certainly additional core features that will also be addressed. The main [github project](https://github.com/CapsicoHealth/Tilda/projects/1) tracks all of that.

