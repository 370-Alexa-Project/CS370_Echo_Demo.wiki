In order to use the dbConnection class, there are two important steps that must be done.

# 1. Set up the JDBC

If you were to use this class outside of our Alexa Skill project, you would need to use the Postgresql driver. You may be able to add it manually, but if you are using a Maven or Gradle project, you can auomatically connect the driver with code from https://mvnrepository.com/artifact/org.postgresql/postgresql/9.4-1202-jdbc42.

For the Alexa Skill Project, our Maven and Gradle builds automatically include the driver.

# 2. Provide your credentials for database access
Somewhere in your project, you should also have an xml file that has your credentials. For our Alexa Skill project, name it DbConnection.xml and place it in the resources folder. Inside the XML file, paste the following code.
<pre>
    &lt;credentials&gt;
        &lt;dbName&gt; &lt;/dbName&gt;
        &lt;username&gt; &lt;/username&gt;
        &lt;password&gt; &lt;/password&gt;
        &lt;hostName&gt; &lt;/hostName&gt;
        &lt;port&gt; &lt;/port&gt;
        &lt;localPathToSSL&gt; &lt;/localPathToSSL&gt;
    &lt;/credentials&gt;
</pre>

Inside each of the tags, you should provide your login information to access the database. Most are straightforward except for maybe the hostName, which should be the url to access the database. The localPathToSSL tag should have the path to the .pem file that contains the SSL. In our Alexa Skill, this should be **rds-ca-2015-root.pem** . If you were to run this class locally on your own computer, you would likely need to say **resources/rds-ca-2015-root.pem** .

### Note - You do NOT want to put this on github. Otherwise, anyone will be able to see the login information for the database. 

Once you have this file saved, you will have to provide the path to the XML file when calling the getCredentials() method.

# Example Code
```java
package com.wolfpack.voice;

import com.wolfpack.database.DbConnection;
import java.util.*;

public class temp {
	public static void main(String[] args) {
		DbConnection dbc = new DbConnection();

		// Get the credentials for logging into the database
		if (dbc.getCredentials("resources/dbCredentials.xml")) {
			// Connect to the database
			dbc.getRemoteConnection();

			// Run a query and store it in m
			Map<String, Vector<String>> m = dbc.runQuery(
					"SELECT summary, start, \"end\" FROM ssucalendar.events WHERE start > now();");
			// Print out the first 50 events that were returned from the query
			dbc.printResultMap(m);

			// Use variableName.get(column name).get(row number) to get a piece
			// of information.
			System.out.println("\nThe next event is " + m.get("summary").get(0) + ".");

		} else {
			System.out.println("Couldn't get the credentials.");
		}

		System.out.println("DONE");
	}
}

```