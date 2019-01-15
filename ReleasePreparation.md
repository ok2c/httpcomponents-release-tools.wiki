Project source verification and preparation 
===========================================
 
1. Change to the project directory and ensure it is up date with the ASF Git repository, working tree is clean and there are no untracked files.

    `httpcore$ git status`
    ```
    On branch 4.4.x
    Your branch is up-to-date with 'origin/4.4.x'.
    nothing to commit, working tree clean
    ```

1. Review the log of changes since the previous release and update the release notes. 

    `httpcore$ git log 4.4.6..4.4.x`

1. Install the latest snapshot to the local Maven repo to ensure the project compiles, passes style-checks and all test cases pass.

    `httpcore$ mvn clean install` 

1. Run Clirr and Apache RAT checks.

    `httpcore$ mvn clirr:check apache-rat:check`

1. Correct any issues reported before proceeding.

1. Proceed with [release candidate generation](ReleaseCandidate).