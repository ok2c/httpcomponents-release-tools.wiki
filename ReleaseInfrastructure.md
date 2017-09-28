Release infrastructure preparation 
==================================

1. Clone this repository to a local directory.

`$ git clone https://github.com/ok2c/httpcomponents-release-tools.wiki.git`

2. Clone HttpComponents website project source repository to a local directory.

`$ git clone https://git-wip-us.apache.org/repos/asf/httpcomponents-website.git` hc-website

3. Checkout HttpComponents dist staging location from the ASF Subversion repository to a local directory if it does not already exist. 

`$ svn co https://dist.apache.org/repos/dist/dev/httpcomponents dist-staging` 

4. Checkout HttpComponents project website staging location from the ASF Subversion repository to a local directory if it does not already exist. 

`$ svn co https://svn.apache.org/repos/asf/httpcomponents/site hc-website-staging` 

5. Change to `httpcomponents-release-tools` directory and copy `gradle.properties.template` to `gradle.properties`. 

`httpcomponents-release-tools$ cp gradle.properties.template gradle.properties`

6. Update content of `gradle.properties`.

* Change `HC_WEBSITE_DIR` to refer to the local copy of the project website source repository. 
* Change `HC_DIST_DIR` to refer to the local copy of the dist staging location. 
* Change `HC_WEB_STAGE_DIR` to refer to the local copy of the project website staging location. 
* Provide a signing key location and the signatory ID. The key password can be omitted. Release tools will prompt for a key password at runtime.
```
HC_DIST_DIR = /home/oleg/src/apache.org/httpcomponents/dist-staging
HC_WEBSITE_DIR = /home/oleg/src/apache.org/httpcomponents/hc-website
HC_WEB_STAGE_DIR = /home/oleg/src/apache.org/httpcomponents/hc-website-staging

signing.keyId=AE63EBE5
#signing.password=
signing.secretKeyRingFile=/home/oleg/.gnupg/secring.gpg
```