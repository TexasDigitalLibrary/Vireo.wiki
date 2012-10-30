## Upgrade from any previous version to 1.8

Versions prior to Vireo 1.8 were based upon the DSpace architecture. With Vireo 1.8 the applications has been completely re-written using a different database and filesystem layout. Upgrading from this version of DSpace is difficult and will require a complete migration of your data from the old system into a new Vireo. There are a [set of migration scripts](https://github.com/TexasDigitalLibrary/vireo-data-migration) in a separate project to handle this process. Good Luck. 

## Upgrade from 1.8 to 1.8.1

There is only one change between these versions of Vireo and it deals with how attachments are stored. In the previous version all attachments (pdf documents, supplemental files, etcs) were all lumped together into the attachment's directory. It was decided to change this so that the files are hashed into a series of sub directories. You will need to run the script below to hash the attachments.

*hashAttachments.sh*:
    #/bin/bash

    baseDir=$1
    echo "Hashing attachments in directory: $baseDir"

    for i in `ls -1 $baseDir`; do
        echo $i

        mkdir -p $baseDir/${i:0:2}/${i:2:2}/${i:4:2}/${i:6:2}
        mv $baseDir/$i $baseDir/${i:0:2}/${i:2:2}/${i:4:2}/${i:6:2}/$i

    done


Then run the script supplying the path to the attachments directory:
  $ hashAttachments /path/to/attachments/directory

## Upgrade from 1.8.1 to 1.9

There are several database schema changes between previous versions and 1.9. You will need to upgrade your schema. The recomended configuration is for production instances of Vireo to use `jpa.ddl = validate`. This will ensure that a rogue process can not modify the database schema. However, when upgrading you will need to modify the `ddl` (Data Definition Language) setting at least once, to: `jpa.ddl = update`. Then bring up the application at least once. When the application starts up the schema will be updated to reflect the changes. You may then immediately bring the application back down and restore the `validate` setting.