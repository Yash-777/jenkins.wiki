
#### Jenkins <sup>[`Archived OpenJDK General-Availability Releases`](https://jdk.java.net/archive/), [Jenkins War Packages](https://get.jenkins.io/war/)</sup>

The **`JENKINS_HOME`** directory is the root of the directory structure on disk that Jenkins uses to perform builds and keep archives. The Jenkins home directory is listed in Manage Jenkins > System under the Home directory heading. On Windows by default, this is set to `C:\ProgramData\Jenkins\.jenkins`  or `C:\Users\yashwanth\.jenkins`.

> Set the JENKINS_HOME environment variable to specify the desired folder where Jenkins should store its data.

```cmd
set JENKINS_HOME=.\jenkins
echo %JENKINS_HOME%

java -jar jenkins.war --httpPort=8087
java -jar jenkins.war --httpPort=8087 usejenkinsFolder=./jenkins
```

```log
ServerConsole:
INFO    hudson.WebAppMain#contextInitialized: Jenkins home directory: D:\ProjectSetup\Jenkins\2.308\.\jenkins 
    found at: EnvVars.masterEnvVars.get("JENKINS_HOME")
INFO    o.e.j.s.handler.ContextHandler#doStart: Started w.@3c49fab6{Jenkins v2.308,/,file:///D:/ProjectSetup/Jenkins/2.308/jenkins/war/,AVAILABLE}
    {D:\ProjectSetup\Jenkins\2.308\.\jenkins\war}

ServerUI:
Unlock Jenkins: D:\ProjectSetup\Jenkins\2.308\jenkins\secrets\initialAdminPassword
```

-----

Welcome to Jenkins!
This page is where your Jenkins jobs will be displayed. To get started, you can set up distributed builds or start building a software project.


----


#### Getting started with Pipeline

> [Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)

Simple groovy script <sup>[codebeautify.org](https://codebeautify.org/javaviewer/cbacc095)</sup>
```groovy
pipeline {
    //Execute the Pipeline, or stage, on any available agent. For example: agent any
    agent any
    environment { 
        CC = 'clang'
    }
    tools {
        maven 'apache-maven-3.0.1' 
    }
    triggers {
        cron('H */4 * * 1-5')
    }
    parameters {
        string(name: 'PERSON', defaultValue: 'Mr Jenkins', description: 'Who should I say hello to?')
        booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')
        choice(name: 'CHOICE', choices: ['One', 'Two', 'Three'], description: 'Pick something')
        password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
    }
    stages {
        stage('Example') {
            agent any
            options {
                // Timeout counter starts BEFORE agent is allocated
                timeout(time: 1, unit: 'SECONDS')
            }
            steps {
                echo 'Hello World'
                echo "Hello ${params.PERSON}"
            }
        }
        stage('Example Deploy') {
            when {
                expression { BRANCH_NAME ==~ /(production|staging)/ }
                anyOf {
                    environment name: 'DEPLOY_TO', value: 'production'
                    environment name: 'DEPLOY_TO', value: 'staging'
                }
            }
            steps {
                echo 'Deploying'
            }
        }
    }
    post { 
        always { 
            echo 'I will always say Hello again!'
        }
        success {}
        failure {}
    }
}
```

The post section defines one or more additional [steps](https://www.jenkins.io/doc/book/pipeline/syntax/#declarative-steps) that are run upon the completion of a Pipeline’s or stage’s run (depending on the location of the post section within the Pipeline). post can support any of the following [post-condition](https://www.jenkins.io/doc/book/pipeline/syntax/#post-conditions) blocks: `always`, `changed`, `fixed`, `regression`, `aborted`, `failure`, `success`, `unstable`, `unsuccessful`, and `cleanup`.

----

Use Sleep Command <sup>[stackoverflow post](https://stackoverflow.com/a/21621163/5081877)</sup>

```
sh 'sleep 10'

sleep .5 # Waits 0.5 second.
sleep 5  # Waits 5 seconds.
sleep 5s # Waits 5 seconds.
sleep 5m # Waits 5 minutes.
sleep 5h # Waits 5 hours.
sleep 5d # Waits 5 days.
```

---

<details>
  <summary>Jenkins Pipeline scripts</summary>

  ```groovy
pipeline {
  agent any
  options {
    // This is required if you want to clean before build
    skipDefaultCheckout(true)
  }
  //=====================================================================================
  // The environment directive specifies a sequence of key-value pairs which will be 
  // defined as environment variables for all steps, or stage-specific steps, depending 
  // on where the environment directive is located within the Pipeline.
  // 
  // Documentation: https://www.jenkins.io/doc/book/pipeline/syntax/#environment
  //
  //=====================================================================================
  environment {
    // Define email recipients for notifications. Those should be the key stakeholders
    // related to the development process like team leaders and devops
    RECIPIENTS = 'yashwanthM@gmail.com, jenkins-user@example.com'

    // User to conect to the AWS Servers via ssh
    USER = 'admin'

    MYAPP_REPOSITORY_URL = 'git@git.servername:pathto/myrepo/MyWorldMyApp.git'

    MYAPP_REPOSITORY_CREDENTIALS = 'Plattform-GitLab-Access-Credentials'

  }
  //=====================================================================================
  // A section defining tools to auto-install and put on the PATH. This is ignored if 
  // agent none is specified.
  // 
  // Documentation: https://www.jenkins.io/doc/book/pipeline/syntax/#tools
  //
  //=====================================================================================
  tools {
    // Installed the JDK 17 LTS
    jdk 'JAVA_HOME'
    // Install the Maven version configured and add it to the path.
    maven 'mvn-3.6.3'
  }
  //=====================================================================================
  // Stages for the Development Pipeline
  //=====================================================================================
  stages {
    stage('Build') {
      stages {
        stage('Getting MyWorldMyApp from SCM') {
          steps {
            // Clean before build
            cleanWs()

            // print the Environment Variables
            sh 'printenv | sort'

            // Calculating the environment parameters depending on the market according to the Branch model
            deriveSourceBranch()

            echo '>> Starting Build Stage with the following Enviroment Configuration: '
            echo "Gitlab source repository URL : ${env.gitlabSourceRepoURL}"
            echo "   Source Branch Name    : ${env.SOURCE_BRANCH_NAME}"
            echo '>> Checkout the MyWorldMyApp source code from the corresponding repository on GitLab SCM'
            // Checkout the code from the corresponding repository
            checkout(
              [
                $class: 'GitSCM',
                branches: [
                  [name: "${env.SOURCE_BRANCH_NAME}"]
                ],
                extensions: [],
                userRemoteConfigs: [
                  [
                    credentialsId: "${env.MYAPP_REPOSITORY_CREDENTIALS}",
                    url: "${env.gitlabSourceRepoURL}"
                  ]
                ]
              ])

            echo " destination : ${env.DESTINATIONSERVER}"
            // Calculating the environment parameters depending on Deployment parameters
            getEnviromentParameters()

            // print the Environment Variables
            sh 'printenv | sort'
          }
        }

        stage('Building MyWorldMyApp') {
          parallel {
            //=====================================================================================
            // Building MyWorldMyApp API Stage
            //=====================================================================================
            stage('Building MyWorldMyApp API') {
              steps {
                echo '>> Building MyWorldMyApp API'

                // JAVA_HOME, Maven version for logging purpose
                echo "   >> Using JAVA_HOME [" + env.JAVA_HOME + "]"
                sh "mvn --version"

                // Compile the API Application for MyWorldMyApp
                sh "mvn clean install -P local -Dmaven.test.skip=true -Dclient=${env.CLIENT}"

              }
            }
            //=====================================================================================
            // Building Maven-Angular UI Stage
            //=====================================================================================
            stage('Building Maven-Angular UI') {
              steps {
                echo '>> Building Maven-Angular UI'

                // Compile the Angular Application for MyWorldMyApp-UI
                sh "mvn -f MyWorldMyApp-ui/pom.xml clean install -P ${env.ENVIRONMENT}"

              }
            }
          }
        }
      }
      post {
        failure {
          echo '>> Error during the execution of Build stage'
          sendErrorEmail()
          error('>> Error during the execution of Build stage')
        }
      }

    }

    stage('DB Flyway Migration') {
      when {
        expression {
          env.IS_TM_DEPLOYMENT.toBoolean()
        }
      }
      steps {
        script {
          
          // Stop the MyWorldMyApp & Clean the application
          tomcatStop();
          flywayScript();
          tomcatStart();

          echo "!!! Deployment of MyWorldMyApp Branch ${SOURCE_BRANCH_NAME} in ${env.ENVIRONMENT_TO_DEPLOY} successfully !!!"
        }
      }
      post {
        failure {
          echo '>> Error during the execution of TM Deploy stage'
          sendErrorEmail()
          error('>> Error during the execution of TM Deploy stage')
        }
      }
    }

  }
}
def tomcatStop() {
  echo "  ===== tomcatStop   : ${env.FLYWAY_HOST}"

   sh """ssh -tt ${env.USER}@${env.FLYWAY_HOST} -o StrictHostKeyChecking=no << EOF
      /sbin/service tomcat stop
      sleep 10
   exit
   EOF
   """
}
def tomcatStart() {
  echo "  ===== tomcatStart   : ${env.FLYWAY_HOST}"

   sh """ssh -tt ${env.USER}@${env.FLYWAY_HOST} -o StrictHostKeyChecking=no << EOF
         echo "tomcat starting...."
         /usr/sbin/service tomcat start
         sleep 60
         /usr/sbin/service tomcat status
      exit
      EOF
      """
}
def executePostmanCollection(plansFolder) {
  env.plansFolder = plansFolder
  sh 'sleep 10'

  // paste plans script below
  echo "=============================="
  echo "------ Plans Execution ------- : ${env.plansFolder}"
  echo "=============================="

   sh """
      cd ${WORKSPACE}/resources/postman_collection
      newman run "../postman/${env.plansFolder}/myWork.postman_collection.json" -e env.json
   """

  sh 'sleep 10'
}
def flywayScript() {
  echo "=================================== flywayScript - start()"

  //=====================================================================================
  // Building FLYWAY GroovyScript-[DB = return["CM": "Clean DB", "CMWP": "Clean DB with Plans", "M": "Upgrade"]]
  //=====================================================================================
  echo "destination : ${ENVIRONMENT_TO_DEPLOY}"
  echo "FLYWAY Host IP : ${env.FLYWAY_HOST}"
  echo "Client : ${env.CLIENT}"
  echo "Environment : ${env.ENVIRONMENT}"

  if (params['DB'] != null && params['DB'].equals('CMWP').toBoolean()) {
    def timestamp = getTimestamp('UTC', 'YYYYMMdd-HHmmss');
    echo ">> Maven Goal: flyway:clean flyway:migrate, Timestamp: ${timestamp}"
    echo "mvn --non-recursive -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/ -Dflyway.configFiles=resources/config/${env.CLIENT}/${env.ENVIRONMENT}/flyway.conf flyway:clean flyway:migrate"

    sh "mvn --non-recursive -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/ -Dflyway.configFiles=resources/config/${env.CLIENT}/${env.ENVIRONMENT}/flyway.conf flyway:clean flyway:migrate"
    
    executePostmanCollection('filepath')
    
  } else if (params['DB'] != null && params['DB'].equals('CM').toBoolean()) {
    def timestamp = getTimestamp('UTC', 'YYYYMMdd-HHmmss');
    echo ">> Maven Goal: flyway:clean flyway:migrate, Timestamp: ${timestamp}"
    echo "mvn --non-recursive -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/ -Dflyway.configFiles=resources/config/${env.CLIENT}/${env.ENVIRONMENT}/flyway.conf flyway:clean flyway:migrate"

    sh "mvn --non-recursive -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/ -Dflyway.configFiles=resources/config/${env.CLIENT}/${env.ENVIRONMENT}/flyway.conf flyway:clean flyway:migrate"
  } else if (params['DB'] != null && params['DB'].equals('M').toBoolean()) {
    def timestamp = getTimestamp('UTC', 'YYYYMMdd-HHmmss');
    echo ">> Maven Goal: flyway:migrate, Timestamp:: ${timestamp}"
    echo "mvn --non-recursive -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/ -Dflyway.configFiles=resources/config/${env.CLIENT}/${env.ENVIRONMENT}/flyway.conf flyway:migrate"

    sh "mvn --non-recursive -Dflyway.url=jdbc:mysql://${env.FLYWAY_HOST}:3306/ -Dflyway.configFiles=resources/config/${env.CLIENT}/${env.ENVIRONMENT}/flyway.conf flyway:migrate"
  } else {
    echo '>> Please select any one Maven Goal'
    //  error('>> You missed to select Maven Goal, make sure to give to perform cleanDB...!')
  }

  echo "Fly way migration on ${env.SOURCE_BRANCH_NAME} in ${env.ENVIRONMENT_TO_DEPLOY} with ${env.JOB_NAME} Job"
  echo "=================================== flywayScript - end()"
}

def sendErrorEmail() {
  script {
    // Get email from last committer
    def COMMITTER_EMAIL = sh(script: "git show -s --pretty=\"%an <%ae>\" ${env.SOURCE_BRANCH_NAME}", returnStdout: true)
      .split("<")[1].split(">")[0].trim()
    echo "Last committer email: ${COMMITTER_EMAIL}"

    // Sending emails to recipients and last committer
    step([$class: 'Mailer',
      notifyEveryUnstableBuild: true,
      recipients: env.RECIPIENTS + ', ' + COMMITTER_EMAIL,
      sendToIndividuals: true
    ])
  }
}

def deriveSourceBranch() {

  echo '   >> Resolving the git repo URL ... '
  // The pipeline was lauched manually
  if (env.gitlabSourceRepoURL == null) {
    env.gitlabSourceRepoURL = env.MYAPP_REPOSITORY_URL
  }
  echo '   >> Calculating the environment parameters depending on the market ... '

  // Calculate the Source Branch which start the pipeline and put the Branch Path into the enviroment variable SOURCE_BRANCH_NAME
  def sourceBranchName = 'origin/master'
  if (env.gitlabSourceBranch != null) { // The pipeline was lauched by the GitLab using a WebHook
    sourceBranchName = 'origin/' + env.gitlabSourceBranch
  } else if ("$BranchName" != null) {   // The pipeline was lauched manually by a user from Jenkins
    sourceBranchName = "$BranchName"
  } else { // Error
    error('>> There was an error calculating the Source Branch Name.')
  }
  env.SOURCE_BRANCH_NAME = sourceBranchName
   
   if (env.SOURCE_BRANCH_NAME == null || env.SOURCE_BRANCH_NAME.trim() == "") {
      echo "==================================="
      echo "You missed to select BRANCH!"
      echo "==================================="
      error('>> You missed to select BRANCH!')
   }
}

def getEnviromentParameters() {
  // Calculate the parameters to Deploy the MyWorldMyApp into the AWS Servers
  if ("$BranchName" != null) { // The pipeline was lauched manually by a user from Jenkins
    if (params.Environment != null) { // Dev, QA, UAT, PROD, PROD2
      env.ENVIRONMENT = params.Environment.toLowerCase()
    }
    if (params.CountryName != null) {
      env.COUNTRY = params.CountryName.toLowerCase()
    }

    env.DESTINATIONSERVER = params['Destination Server']

    env.ENVIRONMENT_TO_DEPLOY = env.DESTINATIONSERVER
    def HOSTIP = sh(
      script: "aws ec2 describe-instances --filters Name=tag:Name,Values=${env.ENVIRONMENT_TO_DEPLOY} --query Reservations[*].Instances[*].{Instance:PrivateIpAddress} --output text",
      returnStdout: true
    ).trim()
    echo env.ENVIRONMENT_TO_DEPLOY + ' ip is ' + HOSTIP
    def branch = "${env.SOURCE_BRANCH_NAME}".replaceAll("/", "_")
    echo "Branch after replacing slash character: " + branch

    env.FLYWAY_HOST = HOSTIP;

  } else { // Error
    error('>> There was an error calculating the Environment to Deploy the MyWorldMyApp.')
  }

  env.CLIENT = env.COUNTRY
}
def getTimestamp(timeZone, pattern) {
  def d = new Date()
  def tz = TimeZone.getTimeZone(timeZone)
  def formattedStr = d.format(pattern)
  return formattedStr
}
  ```
</details>

-----

#### [JDKs used in Jenkins](https://www.jenkins.io/doc/book/platform-information/support-policy-java/)

> Supported Java versions: If you install an unsupported Java version, your Jenkins controller will not run

| Supported Java versions | Long term support (LTS) release |
| :-- | :-- |
| Java 8, Java 11, or Java 17 | 2.346.1 (June 2022) |
| Java 8 or Java 11 | 2.164.1 (March 2019) |

> Using Active Choices with Scriptler scripts

#### Active Choices Parameter: Configuration Options [(Example 01)](https://plugins.jenkins.io/uno-choice/#plugin-content-active-choices-parameter-configuration-options-example-01)

The script must return a **`java.util.List`**(`KeyAndDisplay`), an Array or a **`java.util.Map`**(`key:DisplayValue`), as in the example below:

```
Environment - return["dev": "Dev","qa": "QA" , "uat": "UAT"]
Environment - return [Dev, QA, UAT, PROD, PROD2]

CountryName - return ["pl": "Poland", "ind", "India"]
CountryName - return ["pl", "ind"]
```

![](https://cdn.jsdelivr.net/gh/jenkinsci/active-choices-plugin@master/docs/images/004.gif)

#### Active Choices Reactive Parameter: Configuration Options [Example 2](https://plugins.jenkins.io/uno-choice/#plugin-content-active-choices-reactive-parameter-configuration-options-example-02)

```
if ( CountryName == "pl" ) {
  return ["PL_Option_1", "PL_Option_2"]
} else if ( CountryName == "ind" ) {
  return ["IND_Option_1", "IND_Option_2"]
}
```

![](https://cdn.jsdelivr.net/gh/jenkinsci/active-choices-plugin@master/docs/images/008.gif)

#### [Git Parameter](https://plugins.jenkins.io/git-parameter/)

This plugin allows you to assign git branch, tag, pull request or revision number as parameter in your builds.

Important! There is no need to set up anything special in plugin settings. This plugin will read GIT SCM configuration from your projects. This plugin used directly the `Git Plugin` and `Git Client Plugin`.

![](https://cdn.jsdelivr.net/gh/jenkinsci/git-parameter-plugin@master/docs/images/image2018-9-20_22-0-7.png)