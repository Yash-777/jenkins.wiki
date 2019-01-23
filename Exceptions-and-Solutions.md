#### [`Jenkins User Documentation`](https://jenkins.io/doc/)

Jenkins is a self-contained, open source automation server which can be used to automate all sorts of tasks related to building, testing, and delivering or deploying software.

Jenkins can be installed through native system packages, Docker, or even run standalone by any machine with a Java Runtime Environment (JRE) installed.

---

#### `Jenkins ver. 2.7.2` <sup>[`Upgrading Guide`](https://jenkins.io/doc/upgrade-guide/2.7/)</sup>

Execute Windows batch command
```
start cmd.exe /c E:\Jenkins_TestNG\run.bat
```

Build Console log while executing batch file.

```
Started by user Yashwanth Merugu
Building in workspace E:\Jenkins_TestNG
FATAL: org/jenkinsci/plugins/workflow/job/WorkflowRun
java.lang.NoClassDefFoundError: org/jenkinsci/plugins/workflow/job/WorkflowRun
	at org.jenkinsci.plugins.workflow.job.WorkflowJob$SCMListenerImpl.onCheckout(WorkflowJob.java:653)
	at hudson.model.AbstractBuild$AbstractBuildExecution.defaultCheckout(AbstractBuild.java:609)
	at jenkins.scm.SCMCheckoutStrategy.checkout(SCMCheckoutStrategy.java:86)
	at hudson.model.AbstractBuild$AbstractBuildExecution.run(AbstractBuild.java:529)
	at hudson.model.Run.execute(Run.java:1741)
	at hudson.model.FreeStyleBuild.run(FreeStyleBuild.java:43)
	at hudson.model.ResourceController.execute(ResourceController.java:98)
	at hudson.model.Executor.run(Executor.java:410)
Finished: FAILURE
```

Solution Jenkins versions tested. [Ftp War Stable](http://ftp-nyc.osuosl.org/pub/jenkins/war-stable) Version
 * Jenkins ver. 2.24
 * Jenkins ver. 2.89.4
----

When adding the plugins to Jenkins: [WorkflowRun.html](https://javadoc.jenkins.io/plugin/workflow-job/org/jenkinsci/plugins/workflow/job/class-use/WorkflowRun.html)
```
Caused by: java.io.IOException: Structs Plugin v1.17 failed to load.
 - You must update Jenkins from v2.24 to v2.60.3 or later to run this plugin.
	at hudson.PluginWrapper.resolvePluginDependencies(PluginWrapper.java:621)
	at hudson.PluginManager.dynamicLoad(PluginManager.java:863)

Caused by: java.io.IOException: Credentials Plugin v2.1.18 failed to load.
 - Structs Plugin v1.7 failed to load. Fix this plugin first.
	...
Caused by: java.io.IOException: TODO Plugin v1.0 failed to load.
 - Credentials Plugin v1.25 failed to load. Fix this plugin first.
	at hudson.PluginWrapper.resolvePluginDependencies(PluginWrapper.java:621)
	at hudson.PluginManager.dynamicLoad(PluginManager.java:863)
```

---