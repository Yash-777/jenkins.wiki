#### Jenkins
Jenkins is a frame work which coordinates one another, Plugins are developed based on the contract provided by Jenkins In Jenkins based on the requirement the required Plugins  can be installed.

```cmd
java -jar jenkins.war --httpPort=9090
```

The list of available **environment variables** [see here...](http://localhost:8088/jenkins/env-vars.html/)
> * **JENKINS_HOME**: The absolute path of the directory assigned on the master node for Jenkins to store data.
>   <br />Setting JENKINS_HOME `$TOMCAT_HOME/conf/context.xml`
>    ```xml
>    <Environment name="JENKINS_HOME" value="C:/Users/yashwanth.m/.jenkins/"  type="java.lang.String"/>
>    ```
>   Securing Jenkins on Tomcat `$TOMCAT_HOME/conf/tomcat-users.xml`
>    ```xml
>    <role rolename="jenkins"/> <user username="Yash" password="Yash777" roles="jenkins"/>
>    ```
> * **JENKINS_URL**: Full URL of Jenkins, like `http://server:port/jenkins/` (note: only available if Jenkins URL set in system configuration)    `http://localhost:8088/jenkins/configure`
> * **JAVA_HOME** to use specific JDk to a JOB.
> * **MAVEN_HOME** POM binary, **ANT_HOME**  for build and dependency automation. 


#### Jenkins CLI
You can access various features in Jenkins through a command-line tool. See the Wiki for more details of this feature.To get started, download `jenkins-cli.jar`, and run it as follows:

```cmd
java -jar jenkins.war --httpPort=9090

java -jar jenkins-cli.jar -s http://localhost:9090/
```

Deployed in Tomcat URLs:
```
http://localhost:8088/jenkins/cli/
http://localhost:8088/jenkins/jnlpJars/jenkins-cli.jar
```

#### Remote Access API

> * **username**  - When security is enabled on Jenkins, the username you want to use to authenticate
> * **api-token** - Can be obtained from `http://<hostname>:<port>/<prefix>/user/<username>/configure`

```url
http://<username>:<api-token>@<hostname>:<port>/<prefix>/job/<job-name>/build?token=<Token Name>

http://Yash:eeca7672e9d48100f015e361b2622cb0@localhost:8088/jenkins
      /job/Yash_Job_Project/build?token=authorizedToken_build&cause=mybuildNotes_message
```

_**API TOKEN**_: every user automatically gets an API token. You can see this value from `http://your.jenkins.server/me/configure` . This page also allows you to get new API token as needed. It can be then submitted to Jenkins via BASIC authentication when making an HTTP request.

HTTPS client authentication: [j_acegi_security_check](https://wiki.jenkins-ci.org/display/JENKINS/Disable+security)

---

#### Maven [Jenkins Plugin](https://jenkinsci.github.io/maven-hpi-plugin/)

You can use any Java stuff and library you need for the business logic. The plugin UIs are implemented in [**`Jelly`**](http://commons.apache.org/proper/commons-jelly/).

 * [Setting Up Environment](https://wiki.jenkins.io/display/JENKINS/Plugin+tutorial)

 * Creating a New Plugin
```
mvn archetype:generate -Dfilter=io.jenkins.archetypes:empty-plugin
```



