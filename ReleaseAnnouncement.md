Release announcement
====================

1. Before sending out an announcement, check that the files are available at [Maven Central](https://search.maven.org) 
   and some mirrors. Waiting 24 hours gives the Maven repositories and mirrors a chance to distribute the files.
1. Send out an announcement to the following lists: announce@apache.org , private@hc.apache.org ,
dev@hc.apache.org , httpclient-users@hc.apache.org
	```
	[ANNOUNCEMENT] HttpComponents Core 4.4.7 Released

	The Apache HttpComponents project is pleased to announce 4.4.7 GA release of HttpComponents Core.

	[release specific content]

	Download -
	<http://hc.apache.org/downloads.cgi>
	Release notes -
	<http://www.apache.org/dist/httpcomponents/httpcore/RELEASE_NOTES.txt>
	HttpComponents site -
	<http://hc.apache.org/>

	About HttpComponents Core

	HttpCore is a set of low level HTTP transport components that can be used to build custom client and server side HTTP 
	services with a minimal footprint. HttpCore supports two I/O models: a blocking I/O model based on the classic Java 
	I/O and a non-blocking, event driven I/O model based on Java NIO.
	```
1. Proceed with [post release tasks](PostRelease).