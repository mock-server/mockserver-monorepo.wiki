Pull requests are always welcome and appreciated, however, we do ask that you follow these guidelines:
 * Keep each pull request limited to one new feature or bug fix.  This simplifies the merge process and allows us to choose to pull in each set of changes individually.
 * Open a pull request as soon as you have something you'd like to contribute so that we are aware you are working on it and can give you comments along the way.
 * We expect every pull request to be thoroughly tested so please don't expect a pull request to be merged in without good tests.  This includes JUnit tests and cucumber feature tests.

Build Requirements
------------------
 * [Java 1.7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) or higher
 * [Maven 3](http://maven.apache.org/download.cgi)

Getting the project on your system
----------------------------------
First create your own [fork](https://github.com/jamesdbloom/mockserver/fork).

Then
```
git clone https://github.com/<your_user_id>/mockserver.git
cd jamesdbloom
```

Install the git hooks
---------------------
```
./git-hooks/setup-git-hooks
```

Run the maven build
-------------------
```
mvn clean install
```

Note: you can also use gradle to build and run tests