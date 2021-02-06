Release candidate generation
============================

Preparation
-----------

1. Change to the local project directory

1. Create a release branch.

   `httpcore$ git checkout -b release-4.4.7`
   ```
   Switched to a new branch 'release-4.4.7'
   ```
1. Push the release branch to the remote project repository (assumed to be `origin`) and make sure the operation 
   is successful and there are no rejections.

    `git push origin release-4.4.7 -u`
    ```
    To https://gitbox.apache.org/repos/asf/httpcomponents-core.git
     * [new branch]          release-4.4.7 -> release-4.4.7
    ```
1. Switch back to the release tools directory.

1. Update `HC_RELEASE_DIR` in the of `gradle.properties` to reference the local Git clone of the component being 
   released.

    ```
    HC_RELEASE_DIR = /home/oleg/src/apache.org/httpcomponents/httpcore
    ```

1. Make sure that the local project location of does not have uncommitted changes or untracked files

1. Run `releaseDetails` release task and review the project details such as branch, tag and actual version. Make sure 
   the project version is qualified as SNAPSHOT.

    `release-tools$ ./gradlew releaseDetails`
    ```
    Project directory /home/oleg/src/apache.org/httpcomponents/httpcore
    Git branch release-4.4.7
    No tag

    Apache HttpComponents Core 4.4.7-SNAPSHOT
    - module httpcore
    - module httpcore-nio
    - module httpcore-osgi
    - module httpcore-ab
    ```

Release artifact generation
-------------------------

1. Run `createRC` release task to create an RC based on the actual SNAPSHOT version.

    `release-tools$ ./gradlew createRC`
    ```
    Preparing release HttpCore 4.4.7
    Committing changes for release HttpCore 4.4.7
    Creating tag for HttpCore 4.4.7 RC1
    4.4.7-RC1 tag created
    ```
1. Run `releaseDetails` release task once more in order to review project details.

    `release-tools$ ./gradlew releaseDetails`
    ```
    Project directory /home/oleg/src/apache.org/httpcomponents/httpcore
    Git branch release-4.4.7
    Release tag 4.4.7-RC1
    
    Apache HttpComponents Core 4.4.7
    - module httpcore
    - module httpcore-nio
    - module httpcore-osgi
    - module httpcore-ab
    ```
1. Change to the local project directory.

1. Push the release commit to the remote project repository (assumed to be `origin`) and make sure 
   the operation is successful and there are no rejections.

    `httpcore$ git push origin`
    ```
    To https://gitbox.apache.org/repos/asf/httpcomponents-core.git
       xxxxxxxxx..yyyyyyyyy  4.4.x -> 4.4.x
    ```
1. Push the release tag to the remote project repository (assumed to be `origin`) and make sure
   the operation is successful and there are no rejections.

   `httpcore$ git push origin 4.4.7-RC1`
    ```
    To https://gitbox.apache.org/repos/asf/httpcomponents-core.git
     * [new tag]             4.4.7-RC1 -> 4.4.7-RC1
    ```

1. Deploy release artifacts to the staging repository of ASF Nexus repository manager. The `apache-release` profile 
   parameter  will cause release artifacts to be signed prior to deployment to the Nexus repository manager. 
   The artifacts will be held in the staging repository until they are promoted or deleted.   

    `httpcore$ mvn deploy -Papache-release`

Please note `apache-release` profile is used by projects that inherit settings from `org.apache:apache` version 23 
or newer. Older projects should use the `release` profile.

1. This command assumes presence of a functional gpg setup and of a gpg agent on the local system. If a gpg agent is 
   not present, please provide a pass-phrase at the command line. 

    `httpcore$ mvn deploy -Papache-release -Dgpg.passphrase=MySecret`

1. Login to the [ASF Nexus repository manager](https://repository.apache.org/) (https://repository.apache.org/)

    * Log in with your ASF username
    * Select 'Staging Repositories'
    * Check that the correct files are present (e.g. binary, source, Javadoc)
    * Close the upload directory and put the full release name including the release version and RC number such as
      `HttpCore 4.4.7 RC1` as a description of the staged artifacts
    * This will allow the files to be seen publicly, but the files won't be added to the Central Maven repo yet.
    * You can then delete any unwanted files (such as .asc.md5 and .asc.sha1) (N.B. You cannot delete files until the 
      upload is closed).
    * Check that the files at the public URL look OK.
    * If not, you can delete them all and try again. 
    
    **Important!** The public URL, which will look something like https://repository.apache.org/content/repositories/orgapachehttpcomponents-nnn/, 
   must be copied into the Release Vote e-mail (see below)

Release binary and source dist generation
-----------------------------------------

1. Generate javadocs for the entire project.  

   `httpcore$ mvn javadoc:aggregate`

1. Switch back to the release tools directory.

1. Run `assemble` dist task to generate dist files. 

    `release-tools$ ./gradlew assemble`

1. Run `showDistArtefacts` dist task and review the dist details such as release tag, binary artifacts and dist file 
   locations.

    `release-tools$ ./gradlew showDistArtefacts`

    ```
    Distribution Apache HttpComponents Core 4.4.7
    Repository tag 4.4.7
    Repository URL https://github.com/apache/httpcomponents-core/tree/4.4.7
    -----
    -----
    Binary artifacts: 
    - /home/oleg/.m2/repository/org/apache/httpcomponents/httpcore/4.4.7/httpcore-4.4.7.jar
    - /home/oleg/.m2/repository/org/apache/httpcomponents/httpcore-nio/4.4.7/httpcore-nio-4.4.7.jar
    - /home/oleg/.m2/repository/org/apache/httpcomponents/httpcore-ab/4.4.7/httpcore-ab-4.4.7.jar
    - /home/oleg/.m2/repository/commons-cli/commons-cli/1.2/commons-cli-1.2.jar
    -----
    Dist artifacts: 
    - /home/oleg/src/apache.org/httpcomponents/release-tools/build/dist/httpcomponents-core-4.4.7-bin.tar.gz
    - /home/oleg/src/apache.org/httpcomponents/release-tools/build/dist/httpcomponents-core-4.4.7-osgi-bin.tar.gz
    - /home/oleg/src/apache.org/httpcomponents/release-tools/build/dist/httpcomponents-core-4.4.7-src.tar.gz
    - /home/oleg/src/apache.org/httpcomponents/release-tools/build/dist/httpcomponents-core-4.4.7-bin.zip
    - /home/oleg/src/apache.org/httpcomponents/release-tools/build/dist/httpcomponents-core-4.4.7-osgi-bin.zip
    - /home/oleg/src/apache.org/httpcomponents/release-tools/build/dist/httpcomponents-core-4.4.7-src.zip
    ```

1. Review content of dist files, signatures, MD5 and SHA-512 hashes.

1. Run `prepareDistStaging` release task to prepare the local dist staging location.

   `release-tools$ ./gradlew prepareDistStaging`

    ```
   Dist staging location: /home/oleg/src/apache.org/httpcomponents/dist-staging
   Updating 'dist-staging':
   At revision xxxxx.
    ```

1. Run `stageRCDist` release task to commit dist files to the remote staging location.

    `release-tools$ ./gradlew stageRCDist`

1. Proceed with [release vote](ReleaseVote).