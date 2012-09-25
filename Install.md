This is the installation guide for Vireo an Electronic Thesis and Dissertation Submittal system using a Java / Spring Framework / Play Framework technology stack. This guide covers installing vireo 1.8 in a production level environment. To simplify the first draft of the document it is assumed that a UNIX like operating system like Linux or OS X is being used with a Postgresql database. These are not technically requirements, however the application has not been tested under alternative deployment scenarios. 

## Prerequisites ##
 1. **[Java](http://www.oracle.com/us/technologies/java/)** 1.5 or higher

  Download Java JDK from [Oracle's website](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Other Java implementations may work as well.

 2. **[PostgreSQL](http://www.postgresql.org/)** 8.4, 9.1 or higher

  While other relational database are supported, these instructions only cover using PostgreSQL. [Download and install](http://www.postgresql.org/) the latest version of PostgreSQL. 

 3. **[Python](http://www.python.org/)** 2.4 or higher
  
  You're operating system probably has Python pre-loaded. If not please [download and install python](http://www.python.org/download/) at least version 2.4. 

 4. **[Play! framework](http://www.playframework.org/)** 1.2.5 *(but not 2.x)*
  
  Vireo uses the Play! framework which provides development framework and embedded webserver. [Download and install](http://www.playframework.org/download) Play 1.2.5. Uncompress the zip file and place in your path. Vireo does not yet support version 2.x of the Play Framework but we intend to sometime in the future.


## Installation ##

### 1) Download ###

Download from Vireo 1.8 from our [github download page](https://github.com/TexasDigitalLibrary/Vireo/downloads). Next uncompress the project where you normally deeply web projects from. It is a best practice to create a separate webserver only user for Vireo to run as. If you are following that practice then you should also change the permissions of the uncompressed vireo over to that user.

### 2) Database ###

You need to create a database user and establish the schema for Vireo. 

    // Create the database user vireo. This will ask you to set a password for the user.
    createuser -DSRP vireo
    
    // Create the vireo database owned by the user vireo
    createdb -U vireo -E UNICODE -h localhost vireo
    
    // Create the schema & indexes
    psql -U vireo vireo < [vireo]/conf/sql/postgresql/schema.sql
    psql -U vireo vireo < [vireo]/conf/sql/postgresql/indexes.sql


### 3) Configuration ###

Next you need to configure the application. There are [many configuration settings][Configuration] that are available to adjust for each install. However at a minimum you need to adjust the following:

- **Database connectivity**: `db`, `db.user`, `db.pass`
- **Assetstore paths**: `attachments.path`, `index.path`, `deposits.path`
- **Mail settings**: `mail.smtp.host`, `mail.from`, `mail.replyto`

### 4) Upgrade ###

If you are upgrading from a previous version of Vireo then you need to take [special steps to migrate your data](https://github.com/TexasDigitalLibrary/vireo-data-migration). If not, then you can safely skip this step. Version of vireo prior to 1.8 were based on a different technology stack using DSpace as a core component. With Vireo 1.8 the application has been completely re-written using a different completely different database and filesystem layout. This makes migrating data difficult. Fortunately there are a set of scripts that you can use to extract data out of your old vireo and import it into your new 1.8 version of Vireo. Good luck!

### 5) Framework ###

Next you need to prepare Vireo to be able to run by downloading any dependencies the application has and establishing a secrete key for the application. If the `play` command is not available make sure you have installed the Play framework and added it to your PATH.

    // Download library dependencies
    play deps --sync
    
    // Generate a random key
    play secret

## Deployment Options ##

TODO:
- Directly under play
- Using tomcat
- Apache Proxy
- Shibboleth 

