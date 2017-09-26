## Install Guide
1. Install [XAMPP](https://www.apachefriends.org/de/download.html)
2. Start the Apache and MySQL modules
3. Open PHPMyAdmin at [http://localhost/phpmyadmin](http://localhost/phpmyadmin), create a database. We assume it’s called __ese__. You can call it whatever you want, just keep track of where this name is used. Keep MySQL running in XAMPP!
4. Follow this guide: [https://spring.io/guides/gs/accessing-data-mysql/](https://spring.io/guides/gs/accessing-data-mysql/). You have probably already done this during the “getting started” phase of the ESE exercises. Follow it again anyway, and don’t make any adjustments yet. Do it up to (and excluding) the section _Build an executable JAR_. You can use any IDE you want, but we suggest using the [Spring Tool Suite](https://spring.io/tools/sts/all).
5. Now, make some adjustments. In the <code>pom.xml</code>:
    1.  Change the <code>spring-boot-starter-web</code> dependency to <code>spring-boot-starter-thymeleaf</code>
    2.	(Optional) At the beginning of the POM, change the <code>groupId</code> and a <code>artifactId</code> to something you like, e.g. <code>ch.unibe.eseteamXYZ</code> and <code>ESEApp</code>
6. In the <code>application.properties</code> file:
    1. Change the <code>ddl-auto</code> property from <code>create</code> to <code>update</code>. Tables will still be automatically created from entities, but they will no longer be dropped every time you restart the project (i.e. the data becomes persistent).
    2. Change <code>db_example</code> to <code>ese</code> (or whatever name you chose in the previous step) in the data source URL
    3. Change the username from <code>springuser</code> to <code>root</code> (by default, the only user on XAMPP's MySQL server is _root_)
    4. Remove the password (just <code>ThePassword</code>, after the <code>=</code>-symbol, not the entire line) (by default, the _root_ user on XAMPP's MySQL server has no password)
7. In <code>MainController.java</code>:
    1. Remove all methods
    2. Remove the line <code>@RequestMapping(path="/demo")</code>
8. In the resources folder, add a folder called <code>templates</code>. There, you can later add Thymeleaf-HTML-templates, the way you learned in this guide: [https://spring.io/guides/gs/serving-web-content/](https://spring.io/guides/gs/serving-web-content/) 
9. To handle a first test request, you can revisit this guide: [https://spring.io/guides/gs/serving-web-content/](https://spring.io/guides/gs/serving-web-content/). You should:
    1. Add the <code>greeting()</code> method to the <code>MainController</code> class
    2. Add the <code>greeting.html</code> file to your templates folder
    3. Start the app and point your browser to [http://localhost:8080/greeting](http://localhost:8080/greeting), or something like [http://localhost:8080/greeting?name=Your%20Name%20goes%20Here](http://localhost:8080/greeting?name=Your%20Name%20goes%20Here)
10. Write or create a reasonable _.gitignore_ file before you commit and push to your group repo. You should track the _src_ folder and the _pom.xml_, but not _target_ folders and no IDE-specific folders and files (and neither the database, but that shouldn’t be in your repo folder anyway). You can use the tool [gitignore.io](https://www.gitignore.io/) (with keywords like _Eclipse_, _Intellij_, _Java_, _OSX_, _Windows_, _Linux_) to quickly create _.gitignore_ files.

Note: You can use the classes <code>User</code> and <code>UserRepository</code> as references for creating JPA entities and repositories. If you are unsure how to store and retrieve objects to and from the database, revisit [this guide](https://spring.io/guides/gs/accessing-data-jpa/). For an overview of the supported keywords inside <code>CrudRepository</code> method names, have a look at the [Spring Data JPA reference page](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#jpa.query-methods.query-creation).

## Tips
You can now start developing your application. All HTML files and Java classes (except for <code>Application.java</code>) are just examples. You can replace or modify them to fit your application.

It is recommended to organize your Java classes into packages. For example, you can put all controllers into a package <code>hello.controller</code>, model objects into <code>hello.model</code> and repository objects into <code>hello.model.repository</code>. Note that <code>hello</code> is the base package for all your sources (if you followed this guide). You can rename this to whatever you want (which means that your other packages will be named <code>yourbasepackaname.controller</code> instead of <code>hello.controller</code>, etc.). Also note that by default, Spring only searches for components (controllers, etc.) the package where <code>Application.java</code> is located, and in child packages thereof. You can change this behaviour, e.g. because you want to move <code>Application.java</code> into a separate package, like <code>hello.application</code>. For that, you need annotate the <code>Application.java</code> class with <code>@ComponentScan("hello")</code> (replace <code>hello</code> with the name of your base package, in case you changed it). 
The following image is an example of how a decent packaging could look like:
![Here is an example structure](https://i.imgur.com/pX5FZov.jpg).

During development, you may have to start thinking about forms, authentication and testing. You can find further resources here:
* [Validating Form Input](https://spring.io/guides/gs/validating-form-input/)
* [Handling Form Submission](https://spring.io/guides/gs/handling-form-submission/)
* [Securing a Web Application](https://spring.io/guides/gs/securing-web/)
* [Testing the Web Layer](https://spring.io/guides/gs/testing-web/)

Use these guides to extend your existing application, POM, etc. You may already have worked through these guides during the "getting started" assignment.