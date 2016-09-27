In order to use the dbConnection class, there are two important steps that must be done.

# 1. Set up the JDBC
To make a connection to any database, you must have a JDBC driver. For postgresql (the database that our project is built off of), you can download the driver at https://jdbc.postgresql.org/download.html . As of 9/27/16, the pom.xml file for using Maven is set up to use JDBC42 Postgresql Driver, Version 9.4.1211. If you use any other versions, you will need to change the pom.xml file.

Once you have the .jar file downloaded, create a new folder in the project called "resources" and add it to this folder. Back inside the pom.xml file, there should be a section under "dependencies" that says:
<pre>
    &lt;!-- ORACLE database driver --&gt;
    &lt;dependency&gt;
        &lt;groupId&gt;org.postgresql&lt;/groupId&gt;
        &lt;artifactId&gt;postgresql&lt;/artifactId&gt;
        &lt;version&gt;9.4-1202-jdbc42&lt;/version&gt;
    &lt;/dependency&gt;
</pre>
If you downloaded a different version of the JDBC, change the version number. There should also be a section that says something like:
<pre>
    &lt;resources&gt;
        &lt;resource&gt;
            &lt;directory>resources/&lt;/directory&gt;
        &lt;/resource&gt;
    &lt;/resources&gt;
</pre>
If the resources folder is anywhere other than in the outermost directory, change the path from resources/ to something else.

# 2. Provide your credentials for database access
Somewhere in your project, you should also have an xml file that has your credentials. As of right now, it can be placed in the resources folder from step 1. Inside the xml file should be the following code:
<pre>
    &lt;credentials&gt;
        &lt;dbName&gt; &lt;/dbName&gt;
        &lt;username&gt; &lt;/username&gt;
        &lt;password&gt; &lt;/password&gt;
        &lt;hostName&gt; &lt;/hostName&gt;
        &lt;port&gt; &lt;/port&gt;
    &lt;/credentials&gt;
</pre>

Inside each of the tags, you should provide your login information to access the database. Most are straightforward except for the hostName, which should be the url to access the database.

Once you have this file saved, you will have to provide the path to it when calling the getCredentials() method.