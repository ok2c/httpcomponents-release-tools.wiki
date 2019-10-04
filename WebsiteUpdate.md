Project website update
======================

Current release content generation
----------------------------------

1. Change to the local project directory.

1. Checkout the release tag

    `httpcore$ git checkout rel/v4.4.7`
    
1. Run Maven `site` command to generate release specific website content.

    `httpcore$ mvn site`

1. Change to the release tools directory.

1. Run `copyReleaseWebContent` website task

    `release-tools$ ./gradlew -b website.gradle -q copyReleaseWebContent` 
    ```
    Copying content of HttpCore 4.4.7 release to /home/oleg/src/apache.org/httpcomponents/hc-website-staging/httpcomponents-core-4.4.x
    ```

1. Change to the project website directory.

1. Make sure all local files are scheduled for addition to the repository.

    `hc-website-staging$ svn add . --force`

1. Commit the local changes to the repository

    `hc-website-staging$ svn commit -m "Updated project website for HttpCore 4.4.7 GA release"`

1. Change to the local project directory.

1. Checkout the top of the development branch or master

    `httpcore$ git checkout 4.4.x`

1. Make necessary changes to the project website source. 

    * Review and update `News`, `Status`, `Download` pages.
    * Check that the ApacheCon advert in the css file is for the appropriate date.

1. Change to the local project website directory.

1. Run Maven `site` command to generate project website content.

    `hc-website$ mvn site -N`

1. Change to the release tools directory.

1. Run `copyProjectWebContent` website task

    `release-tools$ ./gradlew -b website.gradle -q copyProjectWebContent` 
    ```
    Copying project website content to /home/oleg/src/apache.org/httpcomponents/hc-website-staging
    ```

1. Review content of the local project website directory in a browser of your choice and correct any issues if found.

1. Make sure all local files are scheduled for addition to the repository.

    `hc-website-staging$ svn add . --force`

1. Commit the local changes to the repository

    `hc-website-staging$ svn commit -m "Updated project website for HttpCore 4.4.7 GA release"`
