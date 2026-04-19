Apache HttpComponents Release Process
=====================================

HttpComponents Release Tools is a set of Gradle scripts written in Kotlin intended to facilitate the ASF release 
process of Apache HttpComponents projects such as `HttpCore` and `HttpClient` and to make it less error-prone.

**IMPORTANT:** The release scripts have intentionally designed and built to require human manual intervention 
to push any changes to the Git repository. The scripts make it possible to review and test the changes made
by the scripts before they get pushed to the official ASF repository. 

The scripts can however automatically commit changes to the SVN repository containing distribution packages
and website content.

Generally the most productive approach to managing a release it by running two terminal windows: one with the
repository content and another one with the release scripts. One can switch from one terminal window to another
depeneding on a particular phase of the release process. 

Note: HttpCore 4.4.7 release has been used to document the release process and to demonstrate the application of 
HttpComponents Release Tools.

Release steps
---------------
1. [Release infrastructure preparation and configuration](ReleaseInfrastructure)
1. [Project source preparation and verification](ReleasePreparation)
1. [Release candidate generation](ReleaseCandidate)
1. [Release vote](ReleaseVote)
1. [Release candidate promotion and deployment](ReleaseDeployment)
1. [Project website update](WebsiteUpdate)
1. [Release announcement](ReleaseAnnouncement)
1. [Post-release tasks](PostRelease)