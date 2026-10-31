Project source verification and preparation 
===========================================
 
1. Change to the project directory and ensure it is up date with the ASF Git repository, working tree is clean 
   and there are no untracked files.

    `httpcore$ git status`
    ```
    On branch 4.4.x
    Your branch is up-to-date with 'origin/4.4.x'.
    nothing to commit, working tree clean
    ```

1. Review the log of changes since the previous release and update the release notes. 

    `httpcore$ git log 4.4.6..4.4.x`

1. Install the latest snapshot to the local Maven repo to ensure the project compiles, passes style-checks,
   Apache RAT check, API compatibility check (Clirr or JCmdAPI) and all test cases pass.

    `httpcore$ mvn clean verify -Ppre-release-tests` 
   
   IMPORTANT: please make sure to active `pre-release-tests` to include timing sensitive tests (timeout, stale 
   connection check, request cancellation tests) that tend to fail intermittently in CI environments. 

1. Correct any issues reported before proceeding.

1. Proceed with [release candidate generation](ReleaseCandidate).