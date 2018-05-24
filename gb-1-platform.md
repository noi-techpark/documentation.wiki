
# Part 1 - Geobank Platform Guidelines

Geobank is a collection of software, databases and services coordinated and
hosted by IDM Südtirol / Alto Adige. Currently, Geobank systems are related to
mobility and tourism. In the future Geobank might diversify into more fields.

Companies and developers contributing to Geobank must follow the guidelines
listed in this document ("the guidelines") as close as possible.

The aim of the guidelines is to simplify the hosting and maintenance of the
software, databases and services by the Geobank developers and maintainers at
IDM ("the Geobank team").

There are scenarios where an exemption from the guidelines is acceptable.
Following is a non exhaustive list of such scenarios.

 1. Use of foreign technologies.
 
    The development of a Geobank component requires the use of platforms,
    languages or generally technologies that are different than the ones listed
    in the guideline. An example might be a component that depends on an already
    developed custom library written in a programming language not listed in the
    guidelines.
    
 2. Use of technologies that are not mentioned in the guidelines.
 
    Future Geobank component might require technology that is not listed at all
    in the guidelines. An example is a component that must be hosted on specific
    hardware needed for machine learning platforms.

If a Geobank contributor encounters such a scenario, the developers must contact
the Geobank team to discuss the specific scenario. If the exemption is
reasonable and can be motivated the Geobank team will agree and allow it. To
avoid misunderstandings, contributors must expect to get a written statement
about such a decision.


## Programing Languages, Environments and Related Technologies


### Java

The chosen programing language for Geobank is Java, more precisely the Java
Platform, Standard Edition (Java SE).

Source code will be compiled with either the OpenJDK (01) or the Oracle Java SE
JDK (02), which share the same code base anyway. Resulting binaries will run in
the corresponding JVMs.


**Java Version**

Java is generally very backwards-compatible, so code written for a previous
edition of the JDK will likely compile on the next compiler version and run on
the next JVM version. However, contributors ought to use a reasonably modern
version of Java in order to avoid deprecation warnings and make use of modern
language features.

Contributors can expect the Geobank team to use the current stable version of
the language. Of course, a certain delay is to be expected between the time a
Java release becomes generally available and the time OS vendors and hosting
providers make it available. This delay, that can easily be in the order of one
year, must be taken into account.


**Environments**

Geobank Java components can be developed as:

* Java libraries

* Java **standalone applications**, running headless

* Java **server applications** running in Apache Tomcat:

    * API/REST end points

    * web applications

More information about standalone and server applications can be found
under &rarr; Platforms.

Geobank components must not be developed as fat clients (e.g. Swing, SWT).
Web applications are the preferred technology.

While native Android applications can be developed in Java, they should also be
avoided as they are not a cross platform solution (Android vs. IOS). For the
mobile space, (mobile) web applications or cross platform environments based on
JavaScript are preferred (see &rarr; JavaScript).


**Documentation**

Source code must be commented following the established Javadoc style guide and
tags (03).

Complex section of the code (for example not-trivial algorithms) must have
dedicated comment sections.

Higher-level documentation must be available as well. If it can be kept in a
simple, text-based format, such as plain text, MarkDown or HTML. The rationale
behind this is that these formats - unlike binary file formats such as ODT or
DOCX - can be versioned in a source code management system. 


**Builds**

The Geobank team runs automatized nightly builds (and tests) of Geobank
software components. It must therefore be possible to rebuild the binaries
(JARs or WARs) starting from the source code all the way to the complete
binaries in a headless environment.

Developers must provide standard build configurations for one of the
usual Free / Open Source Software ("FOSS") build tools used in the Java space
(such as Maven or Ant). Alternatively a simple Makefile or shell script (the
nightly build system runs on Linux) will suffice.

Considerations about testing are described in another document.


**Use of Third-Party Libraries**

Most Java projects use one or more third-party libraries. Regarding such
libraries, the following guidelines apply:

 *  the library must be stable, well known and well supported,

 *  the library must be distributed under a FOSS license,

 *  avoid creating pile-ups of libraries with overlapping functionality.
 

### JavaScript

While the primary programing language for Geobank is Java, there are use cases
where JavaScript is accepted or even dictated by the environment (i.e. web
front ends).

The Geobank team endorses the language revision ECMAScript 2015 (a.k.a. ES 6)
and encourages a modern, expressive use of the language (e.g. block scoped
variables, function expressions, promises and many more).

The usage of JavaScript falls into the two categories: front ends and Node.js,
as detailed in the following paragraphs.


**JavaScript Web Front Ends**

Most modern web applications will use JavaScript in the web front end. The
Geobank team is agnostic about how the front end is implemented (classic
web application vs. single page web application).
 
In the likely case that JavaScript front end libraries and frameworks are used,
the following guidelines apply:
 
 *  the library or framework  must be stable, widely used and well supported
    - avoid using cutting edge libraries with APIs that are not settled yet,

 *  the library or framework must be distributed under a FOSS license,

 *  the library or framework must be cleanly imported into the project,

 *  either by means of a JavaScript package manager with a configuration file
    (such as npm and package.json) or manually using clearly labeled include
    paths (such as `/vendor/name/version/file.js`).
  
To avoid having to support many programing languages, source code **must not** be
developed in a transpiled language (e.g. TypeScript or CoffeeScript),
 
In terms of browser compatibility, developers can use ES 2015, as said.
According to (04), ES2015 is well supported in all modern browsers (Chrome,
Firefox, Safari, Edge) in the desktop as well as the mobile version. 

Generally speaking, support of legacy browsers (MS Internet Explorer) is not
an issue. Cross-browser testing is, of course, still necessary and expected.

If a build system, such as webpack is used, its use must be clearly documented
as the Geobank team must integrate it into their nightly builds system.


**JavaScript Running in Node.js**

Besides the front end, JavaScript code can be also used for headless or server
applications, provided they are of somewhat limited complexity.

In case the developer needs to create large pieces of business logic or complex
web applications, Java ought to be the preferred environment.

Most front end guidelines mentioned in the previous section apply here as well,
in particular the comments about libraries. A complete `package.json` file is a
must here. It is required that the Node.js project can be installed simply by
running `npm install`.

Use cases for Node.js in the Geobank are:

 *  simple REST end points

 *  simple web applications

 *  tools that operate on JSON data

 *  scripting / glue code


The Geobank team generally uses an LTS releases of Node.js (05) not long after
it becomes available. Allow some time for the hosting provider to make it
available, though.


### SQL

See &rarr; PostgreSQL.


### HTML and CSS

Web front ends are, of course, developed using HTML and CSS in their current
versions.

It is important that all web pages render correctly in all modern browsers
(Chrome, Firefox, Safari, Edge). 

Generally speaking, support of legacy browsers (MS Internet Explorer) is not an issue.
Cross-browser testing is, of course, still necessary and expected.  A minimum
requirement is that all HTML validates against (06).

As most web traffic is nowadays coming from mobile devices, all general purpose
web UIs exposed to end users should be implemented to work well on mobile
devices by using standard techniques, such as responsive design.

In some, if not most, contexts it is also necessary to take accessibility
aspects into account when designing web pages.


### XML and JSON

XML and JSON are both important data description languages that are heavily
used in the context of Java, JavaScript, web applications and APIs.

They are both used and welcome in the Geobank.

JSON is of particular interest as that is the preferred data exchange 
format for REST end points. It also plays a role in the persistence layer,
as Geobank allows the use of JSON records in PostgreSQL tables
(see &rarr; PostgreSQL).


## Platforms and Architectural Considerations


### Java server applications running in Apache Tomcat 

Apache Tomcat is a well established, light weight FOSS web server that implements
among others the Java Servlet specification (07).

The Geobank uses Tomcat to run Java server applications in the previously 
mentioned contexts:

 * API/REST end points

 * web applications

The desired design is that only API/REST end points directly access the
database server, while web applications just talk to the API/REST end points.

The Geobank team generally uses the latest or previous release of Tomcat.


**Automatic Deployment**

Each Tomcat instance normally runs a few web applications. Expect a Geobank web
application's WAR file to be bundled together with other WAR files to run on a given
instance.

The automatic build systems takes care of this bundling and deploying. It is therefore
very important that all WARs can be build automatically, as mentioned in the section
about Java.


**No File System Persistence**

Currently the Geobank team uses Amazon Web Services for Tomcat hosting, in particular
the managed service known as Elastic Beanstalk. While there is no hard dependency
on this provider that could be changed at any point in the future, some architectural
choices in Elastic Beanstalk have shaped the way the Geobank teams thinks about how 
web applications should be engineered.

First and foremost, servers are considered volatile. This means a Geobank component
running in Tomcat cannot expect to see a persistent file system!

All web applications must therefore be developed with the database as the only
persistent storage layer.

This architectural choice has a few advantages:

 *  web applications can be distributed over more than one web server (horizontal
    scaling), increasing availability and performance,

 *  backup and disaster recovery is very much simplified - a failing instance can
    just be replaced by a new instance and the application can be redeployed.

Developers must pay particular attention to this point: there is no
persistent file system. Hence no changeable configuration files, no application
specific log files. Everything ought to be stored in the database.

**Data Source**

One subtle point is the question "Where is the JDBC data source and password
stored?". It cannot be stored in a file and it must not be stored in the
source code or context files. The recommended way to store this information is
in environment properties.

The system will set these variables when launching Tomcat:

`JDBC_CONNECTION_DRIVER=org.postgresql.Driver`

`JDBC_CONNECTION_STRING=jdbc:postgresql://host:5432/db?user=username&password=secret`

The developer can read them with:

`System.getProperty("JDBC_CONNECTION_DRIVER");`

`System.getProperty("JDBC_CONNECTION_STRING");`

**RAM Usage**
 
The Geobank encompasses a considerable number of web applications that are
bundled together to run on a few Tomcat server instances. Contrary to popular
belief, RAM is not an infinite resource. Contributors are kindly reminded to
pay attention to the RAM usage of their web applications. Load testing is
expected.


### Java standalone applications, running headless

Besides wapplications running in Tomcat, the Geobank also has headless
standalone applications written in Java or JavaScript/Node.js.

These are meant for special use cases, such as compute intensive jobs or
batch processing, made upon request.

Almost everything said in the previous section about Tomcat, applies here as
well.

Again, the preferred way to run these applications is in an environment where
servers are volatile and the only persistence layer is the database.


### PostgreSQL

PostgreSQL is one of the most established RDBMS on the market and generally
described as being by far the most advanced FOSS RDBMS (08).

PostgreSQL has been chosen as the primary database system for Geobank.

There is a major new release of PostgreSQL per year and each release is
supported for 5 years. Contrary to the case of the other products mentioned in
this guide, the Geobank team generally will not run the latest or even previous
version of PostgreSQL.  Expect the version available for Geobank to lag about
2-3 years behind the latest available release.

**Extensions**

Most, if not all of the extension distributed with PostgreSQL (10) can be
expected to be available.

The third-party spatial query extension PostGIS (11) is also available.

Other extensions are very likely not available (ask the Geobank team if in
doubt).

**Accessing the Database**

Application developers will get one or more unprivileged database roles to
access the database. Access will be done via JDBC when using Java, or via any
of the available PostgreSQL modules for Node.js when using JavaScript.

The data source strings must be parsed from the environment variables (see
&rarr; Apache Tomcat).

The maximum number of concurrent database sessions will be generally limited
per role.

Developer must clarify with the Geobank team what an acceptable number is,
depending on the application.

PostgreSQL will refuse a connection if that number is exceeded. Developers
must take this number into account, whether they configure a connection pool
or not.

Geobank databases generally are configured to not all connections from any host
but the application servers.

Contributors must follow well known best practices when querying
the database from Java or JavaScript:

 *  when processing large datasets, consider setting smaller values of 
    `fetchsize` or equivalent parameter to avoid buffering huge result sets
    in memory and running out of RAM

 *  when performing a huge number of DML statements consider switching off
    any client side autocommit feature and rather bundle statements into
    transactions

 *  don't open transactions without closing them (don't leave sessions idle
    in transaction)   
    

**Database Design and Usage**

This section is moved into its own document (Part 2 - Geobank Database Guidelines).

## Document Changelog:

* 2018-05-24 version 1.0
* 2018-03-30 version 1.0-beta


## Links

 *  (01) http://openjdk.java.net/
 *  (02) http://www.oracle.com/technetwork/java/javase/downloads/index.html
 *  (03) http://www.oracle.com/technetwork/java/javase/tech/index-137868.html
 *  (04) https://kangax.github.io/compat-table/es6/
 *  (05) https://github.com/nodejs/Release
 *  (06) https://validator.w3.org/
 *  (07) http://tomcat.apache.org/
 *  (08) https://www.postgresql.org/
 *  (09) https://www.postgresql.org/support/versioning/
 *  (10) https://www.postgresql.org/docs/10/static/contrib.html
 *  (11) https://postgis.net/
 
