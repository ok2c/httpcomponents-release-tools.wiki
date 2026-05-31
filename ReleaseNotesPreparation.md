Release candidate generation
============================

Preparation
-----------

1. Change to the local project directory that contains a local copy of the release branch.

1. Generate a log of chanages since the previous release.

   ```
   httpcore$ git log rel/v4.4.6..4.4.x
   ```

   where `rel/4.4.6` is the tag of the previous official release and `4.4.x` is the name
   of the current development branch

1. Redirect the output to a text file to simplify the review of changes

   ```
   httpcore$ git log rel/v4.4.6..4.4.x > commit-log.txt
   ```

1. Compose release notes for the release.

    * Review the log and pick the commits that are important enough to be mentioned in the
      release notes

    * Compose an opening statement describing the most important changes in the coming
      release

    * Compose a list of most notable features or improvements if this is a feature release
      (ALPHA, BETA or the first GA in the same series). Bug fix GA releases are not
      supposed
      to have any new features.

    * Compose compatibility notes if the release is known to break API or behavioral
      compatibility with the previous releases in the same release series.

    * Compose a log of changes and their respective contributors. Favor contributions from
      non-project members and especially first time contributors.

1. Commit the draft release notes to the release branch and invite other project members
   to review and amend the notes by sending amessage to the `dev@hc.apache.org` list.

1. Once the release notes are complete, squash them into a single commit, cherry-pick
   it to the current development branch and push the branch to the remote project
   repository (assumed to be `origin`).