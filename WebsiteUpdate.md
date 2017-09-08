Project website update
======================

Current release content generation
----------------------------------

1. Change to the local project directory.

2. Checkout the release tag

`httpcore$ git checkout 4.4.7`

3. Run Maven `site` command to generate release specific website content.

`httpcore$ mvn site`

4. Change to the release tools directory.

5. Run `copyReleaseWebContent` website task

`release-tools$ ./gradlew -b website.gradle -q copyReleaseWebContent` 
```
Copying content of HttpCore 4.4.7 release to /home/oleg/src/apache.org/httpcomponents/hc-website-staging/httpcomponents-core-4.4.x
```

6. Change to the project website directory.

7. Make sure all local files are scheduled for addition to the repository.

`hc-website-staging$ svn add . --force`

8. Commit the local changes to the repository

`hc-website-staging$ svn commit -m "Updated project website for HttpCore 4.4.7 GA release"`

9. Change to the local project directory.

10. Checkout the top of the development branch or master

`httpcore$ git checkout 4.4.x`

11. Make necessary changes to the project website source. 

* Review and update `News`, `Status`, `Download` pages.
* Check that the ApacheCon advert in the css file is for the appropriate date.

12. Change to the local project website directory.

13. Run Maven `site` command to generate project website content.

`hc-website$ mvn site -N`

14. Change to the release tools directory.

15. Run `copyProjectWebContent` website task

`release-tools$ ./gradlew -b website.gradle -q copyProjectWebContent` 
```
Copying project website content to /home/oleg/src/apache.org/httpcomponents/hc-website-staging
```

16. Review content of the local project website directory in a browser of your choice and correct any issues if found.

17. Make sure all local files are scheduled for addition to the repository.

`hc-website-staging$ svn add . --force`

18. Commit the local changes to the repository

`hc-website-staging$ svn commit -m "Updated project website for HttpCore 4.4.7 GA release"`
