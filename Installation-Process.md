### Jenkins is a Continuous Integration Tool  <sup>[`jenkins.io`](https://jenkins.io/) Founder: " Kohsuke Kawaguchi" in 2004</sup>

#### <img src="https://jenkins.io/sites/default/files/jenkins_favicon.ico"> Jenkins is an Automation server developed in Java
[Jenkins](https://wiki.jenkins-ci.org/display/JENKINS/Meet+Jenkins) is one open source tool to perform continuous integration and build automation on Cross Platform to increase productivity. The basic functionality of Jenkins is to execute a predefined list of steps when the trigger is fired. Jenkins can also send out notification about the build success or failure.

##### Starting and Accessing Jenkins <sup>[`wiki.jenkins.io`](https://wiki.jenkins.io/display/JENKINS/Starting+and+Accessing+Jenkins)</sup>

_[**Installing Jenkins**](https://jenkins.io/doc/book/installing/) [Ver. 2.7.2] means starting the server/service. We can start server through "**`command-line`**” or “**`tomcat`**”._

Use below specified URL in your browser to get the dashboard.. 

| Container | Run Command (OR) Deploy |	URL - HTTP listener port's |
| :-- | :-- | :-- |
| Jetty [lightweight] |	java -jar jenkins.war | `http://localhost:8080/` |
| Tomcat | Deploy the Jenkins war file into Web-app directory of Servlet container | `http://localhost:8088/jenkins` |

##### Post-installation setup wizard
After downloading, installing and running Jenkins using one of the procedures above, the post-installation setup wizard begins.

This setup wizard takes you through are a few quick "one-off" steps to unlock Jenkins, customize it with plugins and create the first administrator user through which you can continue accessing Jenkins.

 * Unlocking Jenkins

    Once you run the Jenkins war for the **first time** the Jenkins server start but an initial setup is required.    Start Server using command prompt (**Jetty Container**) and complete the initial setup.<br />
    From the Jenkins console log output, copy the automatically-generated alphanumeric password (between the 2 sets of asterisks).
	```
	Aug 25, 2016 12:14:27 PM jenkins.install.SetupWizard init
	INFO: 
	*************************************************************

	Jenkins initial setup is required. An admin user has been created and a password generated.
	Please use the following password to proceed to installation:

	daf8a0f7980a48b896d08a2f4fb72265

	This may also be found at: C:\Users\yashwanth.m\.jenkins\secrets\initialAdminPassword

	*************************************************************
	```
     Browse to `http://localhost:8080` (or whichever port you configured for Jenkins when installing it) and wait until the Unlock Jenkins page appears.

     <img src="https://jenkins.io/doc/book/resources/tutorials/setup-jenkins-01-unlock-jenkins-page.jpg" alt="Unlock Jenkins page" width="600px" height="350px">

#### Configuring [https certificates](https://wiki.jenkins.io/display/JENKINS/Starting+and+Accessing+Jenkins#StartingandAccessingJenkins-ConfiguringhttpscertificateswithWindows) with Windows

```cmd
C:\Program Files (x86)\Jenkins\jre\bin>keytool -import -alias jenkins -trustcacerts -file response_from_digicert.p7b -keystore keystore
Enter keystore password:
Certificate reply was installed in keystore
```

#### Deploy in Tomcat

The list of available **environment variables** see here: `http://localhost:8088/jenkins/env-vars.html/`

> JENKINS_HOME: The absolute path of the directory assigned on the master node for Jenkins to store data.

Setting JENKINS_HOME `$TOMCAT_HOME/conf/context.xml`
```xml
<Environment name="JENKINS_HOME" value="C:/Users/yashwanth.m/.jenkins/"  type="java.lang.String"/>
```
Securing Jenkins on Tomcat `$TOMCAT_HOME/conf/tomcat-users.xml`
```xml
<role rolename="jenkins"/>
<user username="Yash" password="Yash777" roles="jenkins"/>
```
JENKINS_URL: Full URL of Jenkins, like `http://server:port/jenkins/` (note: only available if Jenkins URL set in system configuration) `http://localhost:8088/jenkins/configure`