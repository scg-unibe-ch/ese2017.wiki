## Registration (_Mandatory_)

To register for the project, you must have an account on [GitHub](github.com) and register for the class on [Piazza](http://piazza.com/unibe.ch/fall2017/ese2017).
Then fill out your details in the [registration form](https://goo.gl/forms/v3D9Sv1cDlQyR79I2).
In the form you can give your preferred project partners, we will then form groups of 4 or 3 people if necessary, trying to respect your preferences.

The registration will close on **Tuesday September 26 @ 23:59**.
The groups will be communicated the following Wednesday.

## Dive into Spring MVC (_Recommended_)

Make yourself familiar with the development in Spring MVC.
This means you have to learn how to use [Spring](https://spring.io/docs) and [Maven](http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html).
Make sure you have a recent [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) installed.
You can also use [STS](https://spring.io/tools/sts), an Eclipse specifically for Spring.
STS provides also an easy integration of some [tutorials](https://spring.io/guides/gs/sts/).

To get started with Spring, we recommend completing the following [guides](https://spring.io/guides):

* [Build a simple web server](https://spring.io/guides/gs/serving-web-content/)
* [Use JPA to persist data*](https://spring.io/guides/gs/accessing-data-jpa/)
* [Create forms](https://spring.io/guides/gs/handling-form-submission/)
* [Testing](https://spring.io/guides/gs/testing-web/)

If you are able to build a basic blog application that lets you create, read, update and delete blog posts in the browser, you should be prepared for the project.
In the best case, you even have tests.

Other guides that introduce features that will become relevant in the course of the project are:

* [Form validation](https://spring.io/guides/gs/validating-form-input/)
* [MySQL as a database*](https://spring.io/guides/gs/accessing-data-mysql/)
* [Authentication](https://spring.io/guides/gs/securing-web/)

## Databases and MySQL*
Notice that the guide [Use JPA to persist data](https://spring.io/guides/gs/accessing-data-jpa/) does not yet deal with MySQL, so you don't have to worry about setting up a MySQL database just yet. You will first have to do that in the guide [MySQL as a database](https://spring.io/guides/gs/accessing-data-mysql/). Below are some useful tips concerning the MySQL guide.

### Local MySQL server
To set up a MySQL database we suggest using [XAMPP](https://www.apachefriends.org/de/index.html). This tool automatically installs a MySQL server and provides a PHPMyAdmin GUI at [http://localhost/phpmyadmin](http://localhost/phpmyadmin) which allows you to access, create and edit the database. In the XAMPP control panel, just start the _Apache_ and _MySQL_ modules, then point your browser to [http://localhost/phpmyadmin](http://localhost/phpmyadmin). 

The default user name is _root_ and there is no password. You shouldn't be asked about that when logging in to PHPMyAdmin, but it's important when you want to connect your application to the database, e.g. while completing the MySQL guide.

### Keeping tables when re-running the project
Once you have completed the MySQL guide, you may notice that the tables of your database are dropped every time you re-run the project. This is due to the line <code>spring.jpa.hibernate.ddl-auto=create</code> in the <code>application.properties</code> file. If you want your tables to be kept when re-running the project, you can simply change this property from <code>create</code> to <code>update</code>. Like this, Spring will only update the schema when necessary, but it won't drop the tables when starting the application.