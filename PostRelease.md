Post-release tasks
==================

JIRA administration
-------------------

1. Update JIRA project data: `Project -> Administer project -> Versions: Manage`.

* `HttpCore` - https://issues.apache.org/jira/browse/HTTPCORE
* `HttpClient` - https://issues.apache.org/jira/browse/HTTPCLIENT

2. Mark the current version as `Released`.

3. This may also be a good moment to mark old unsupported release versions as `Archived` and to add new release targets.

Report the release
------------------

Add release details to [Apache Committee Report Helper](https://reporter.apache.org/addrelease.html?httpcomponents)(https://reporter.apache.org/addrelease.html?httpcomponents).

Cleanups
---------

Delete old versions from the [dist staging location](https://www.us.apache.org/dist/httpcomponents/)(https://www.us.apache.org/dist/httpcomponents/).