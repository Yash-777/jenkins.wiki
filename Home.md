Jenkins Version details contains in this file `.jenkins\jenkins.install.InstallUtil.lastExecVersion`.


#### [Starting and Accessing Jenkins](https://wiki.jenkins.io/display/JENKINS/Starting+and+Accessing+Jenkins)

The easiest way to execute Jenkins is through the built in Jetty servlet container. You can execute Jenkins like this: <sup>[Stack Post](https://stackoverflow.com/a/15265306/5081877)</sup>
```cmd
java -jar jenkins.war --httpPort=9090

http://localhost:9090/
User Name: Yash
Password : Yash777
```

---

#### Plugins<sup>[Stack Post](https://stackoverflow.com/a/6131552/5081877)</sup>

```
C:\Users\yashwanth.m\.jenkins\plugins\
```

Jenkins stores the configuration for each job within an eponymous directory in `jobs/`. The job configuration file is `config.xml`.

```
C:\Users\yashwanth.m\.jenkins\jobs\Yash_JOB\config.xml
```

---

#### Eclipse IDE

Jenkins eclipse [market place](https://marketplace.eclipse.org/category/free-tagging/jenkins)
