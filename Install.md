## Prerequisites  ##

### UNIX, Linux, or OS X ###

The Vireo codebase has been tested on OS X, Ubuntu and Red Hat Enterprise Linux. While it is possible to run Vireo in a Microsoft Windows environment, these instructions will not cover Windows installation or usage.

### Oracle Java JDK 6 ###

Download Java JDK 6 from [Oracle's Web site](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Only Oracle Java has been tested and is known to work correctly. Other Javas (OpenJDK etc) might cause problems. 

### Play framework 1.2.5 ###

**Note** Play version 2 is not yet supported. We hope to move to Play 2 for later releases of Vireo.

To download Play, visit the [releases index at playframework.org](http://download.playframework.org/releases/) and select the package named `play-1.2.5.zip`. 

To install, extract the archive, add the `play` command to your `PATH` and make sure it is executable.

### Relational Database (PostgreSQL) ###

- Generic: Download PostgreSQL from [postgresql.org](http://www.postgresql.org) and follow the installation instructions. 
- Ubuntu: Install PosgreSQL from the official repositories.  

        sudo apt-get install postgresql
        
- OS X: There are several options for Mac installations; we recommend using [Homebrew](http://russbrooks.com/2010/11/25/install-postgresql-9-on-os-x) or the new [Postgres.app](http://postgresapp.com/).
- Find [detailed instructions](http://wiki.postgresql.org/wiki/Detailed_installation_guides) on the PosgreSQL Wiki.