1. Change to the local project directory.

1. Switch to the release tag.

   `httpcore$ git checkout rel/v4.4.7`
   ```
   Note: switching to 'rel/v4.4.7'.

   You are in 'detached HEAD' state. You can look around, make experimental
   changes and commit them, and you can discard any commits you make in this
   state without impacting any branches by switching back to a branch.
   ```
1. Generate release reports.

   `httpcore$ mvn clean site`

1. Switch back to the release tools directory.

1. Run `deploySite` release task to deploy the release reports as the LATEST
   component version in the 4.4 release series.

   `release-tools$ ./gradlew deploySite`

   This command execution can take a substantial while.

   Once the command is completed the deployed release content can be found at
   the following location:

   http://hc.apache.org/components/httpcomponents-core-4.4.x/LATEST/

1. Review the release reports. At this point it is still possible to make changes
   to the report definitions and to re-generate them.

1. Run `promoteSite` release task to promote the release reports to the official
   release location.

   `release-tools$ ./gradlew promoteSite`

   The official release reports can be found at the following location:

   http://hc.apache.org/components/httpcomponents-core-4.4.x/4.4.7/

1. Checkout HC Website Project.

   Clone the project from the following location: `git@github.com:apache/httpcomponents-website.git`
   if necessary.

1. Make necessary changes to the project website source. 

   * Review and update `News`, `Status`, `Download` pages.
   * Update `documentation.links` to reference the latest release.
   * Check that the ApacheCon advert in the css file is for the appropriate date.

1. Commit the local changes to the repository

    The website will be automatically deployed by this [CI Job](https://ci-builds.apache.org/job/HttpComponents/job/HttpComponents%20Website/job/master/)

1. Proceed with the [Release announcement](ReleaseAnnouncement).
