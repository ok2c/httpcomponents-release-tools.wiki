Release vote
============

Release vote preparation 
------------------------

1. Run `prepareVote` release task. It will generate output like below.

    `release-tools$ ./gradlew -b release.gradle -q prepareVote`
    ```
    ----------------8<-------------[ cut here ]------------------
    [VOTE] Release HttpCore 4.4.7 based on RC1
    
    Please vote on releasing these packages as HttpCore 4.4.7.
    The vote is open for the at least 72 hours, and only votes from
    HttpComponents PMC members are binding. The vote passes if at least
    three binding +1 votes are cast and there are more +1 than -1 votes.
    
    Release notes:
     https://dist.apache.org/repos/dist/dev/httpcomponents/httpcore-4.4.7-RC1/RELEASE_NOTES-4.4.x.txt
    
    Maven artefacts:
     [link]
    
    Git Tag: 4.4.7-RC1
     https://github.com/apache/httpcomponents-core/tree/4.4.7-RC1
    
    Packages:
     https://dist.apache.org/repos/dist/dev/httpcomponents/httpcore-4.4.7-RC1
     revision 21553
    
    Hashes:
     53dd38e2e4621e673e99315add2d21ab httpcomponents-core-4.4.7-src.tar.gz
     988645af25291135c48516ac03fea3ef httpcomponents-core-4.4.7-src.zip
     3f6283deeed23c3e9223c3fbd36f26a1 httpcomponents-core-4.4.7-bin.zip
     913d9aebaeca2b93654a5b70050e4ea3 httpcomponents-core-4.4.7-osgi-bin.tar.gz
     d70d39a51a6ec57309b515ff1bf8b51f httpcomponents-core-4.4.7-bin.tar.gz
     8be72e2cbeb0ed35533978e41de28971 httpcomponents-core-4.4.7-osgi-bin.zip
    
    Keys:
     http://www.apache.org/dist/httpcomponents/httpcore/KEYS
    
    --------------------------------------------------------------------------
    Vote: HttpCore 4.4.7 release
    [ ] +1 Release the packages as HttpCore 4.4.7.
    [ ] -1 I am against releasing the packages (must include a reason).
    ----------------8<-------------[ cut here ]------------------
    ```
1. Replace Maven artifacts `[link]` placeholder with the Nexus staging repository URL from https://repository.apache.org

1. Call release vote on dev@hc.apache.org by sending the edited text.

Release vote outcome
-------------------

Tally votes after the voting deadline elapsed (usually 72 hours, but may be extended if not
enough votes have been cast)

### Vote fails

1. Change to the local project directory.

1. Delete the release branch from the remote project repository (assumed to be `origin`) and make sure the operation is successful.

    `git push origin --delete release-4.4.7`
    ```
    To https://gitbox.apache.org/repos/asf/httpcomponents-core.git
     - [deleted]             release-4.4.7
    ```
1. Login to the [ASF Nexus repository manager](https://repository.apache.org/index.html#welcome) (https://repository.apache.org/) and drop the release artifacts from the staging repository.

1. Run `deleteDist` release task to drop staged RC dist.

    `release-tools$ ./gradlew -q -b release.gradle deleteDist`
    ```
    Deleted https://dist.apache.org/repos/dist/dev/httpcomponents/httpcore-4.4.7-RC1
    ```
    
1. Fix the problems found during the release candidate preparation or release vote in the development branch.

1. Restart release process by preparing a new [release candidate](ReleasePreparation). 

### Vote passes

1. Find the original original voting thread in the [mailing archive](https://lists.apache.org/list.html?dev@hc.apache.org) (https://lists.apache.org/list.html?dev@hc.apache.org).

1. Find the voting thread, click on `Permalink` button and copy the URL.

1. Prepare vote result message using the following template.
    ```
    [VOTE][RESULT] HttpComponents Core 4.4.7 release
    
    The vote to release HttpComponents Core 4.4.7 has passed with the following results
    
    +1 (4 binding votes in total)
    aaaa <aaaa -at- apache.org> *
    bbbb <bbbb -at- apache.org>
    cccc <cccc -at- apache.org> *
    dddd <dddd -at- apache.org> *
    eeee <eeee -at- apache.org> *
    
    -1 (1 binding vote in total)
    
    ffff <ffff -at- apache.org> *
    
    * binding votes
    
    Original voting thread:
    [insert voting thread link here]
    ```

1. Send a message with results to dev@hc.apache.org and private@hc.apache.org

1. [Promote](ReleaseDeployment) the RC to an official release.
