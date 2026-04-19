Release infrastructure preparation 
==================================

1. One is expected to have the following tools installed and functional in order to be able to 
   complete the release process successfully:

   * Git tool chain (as provided by a Linux distro, Homebrew for MacOS, or Git for Windows)
   * Java 17 JDK or newer
   * GPG tool chain (as provided by a Linux distro, Homebrew for MacOS, or Git for Windows)
   * GPG agent configured and working correctly with the local GPG setup.
   * SVN client (optional). It may be necessary for manual recovery in case of an expected problem with SVN 
     repositories.

1. Make sure GPG works correctly and has a valid signing key to be used for release artefact signing.

    `gpg --list-key olegk@apache.org`

    ```
    pub   dsa1024 2006-02-07 [SCA]
        0785B3EFF60B1B1BEA94E0BB7C25280EAE63EBE5
    uid           [ultimate] Oleg Kalnichevski <olegk@apache.org>
    sub   elg2048 2006-02-07 [E]
    ```    

1. Make note of the key id

1. Clone this repository to a local directory.

    `$ git clone https://github.com/ok2c/httpcomponents-release-tools.git`

1. Checkout HttpComponents dist staging location from the ASF Subversion repository to a local directory if it does 
   not already exist. 

    `$ svn co https://dist.apache.org/repos/dist/dev/httpcomponents dist-staging` 

1. Change to `httpcomponents-release-tools` directory and copy `gradle.properties.template` to `gradle.properties`. 

    `httpcomponents-release-tools$ cp gradle.properties.template gradle.properties`

1. Update content of `gradle.properties`.

    * Change `HC_DIST_DIR` to refer to the local copy of the dist staging location. 
    * Provide a signing key ID and the signatory ID. The key password can be omitted. Release tools will prompt 
      for a key password at runtime.
    * Provide ASF user name to be used to access ASF SVN repositories
    ```
    HC_DIST_DIR = /home/oleg/src/apache.org/httpcomponents/dist-staging
    
    signing.keyId=0785B3EFF60B1B1BEA94E0BB7C25280EAE63EBE5
    signing.gnupg.keyName=0785B3EFF60B1B1BEA94E0BB7C25280EAE63EBE5

    asf.svn.user=olegk
    ```
    
1. Proceed with [project source preparation and verification](ReleasePreparation).