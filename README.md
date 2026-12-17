# Area Calculator – Maven, Jenkins, SonarQube and Docker

This project uses the supplied `App.java`, `AppTest.java`, and Dockerfile.

## Local Maven commands

```bash
mvn clean
mvn test
mvn package
java -jar target/area-calculator-1.0-SNAPSHOT.jar
```

Expected application output:
- Area of Circle = 78.5
- Area of Square = 16.0

The two JUnit 5 tests check the circle and square calculations.

## Jenkins prerequisites

Configure these Global Tool names in Jenkins:
- JDK installation: `JDK17`
- Maven installation: `Maven3`

Configure a SonarQube server in **Manage Jenkins → System** with server name `SonarQube`.
Add a Jenkins Secret Text credential with ID `SONAR_TOKEN`.

Add a Jenkins Username with password credential:
- ID: `DOCKERHUB_CREDENTIALS`
- Username: your Docker Hub username
- Password: a Docker Hub access token (not your account password)

Install/configure the Pipeline, Git, JUnit, and SonarQube Scanner for Jenkins plugins as needed.
The Jenkins agent must have Java 17, Maven, and Docker available.

## Before running Jenkins

Edit `Jenkinsfile` and replace `YOUR_DOCKERHUB_USERNAME` with your Docker Hub username.
This pipeline uses Windows `bat` commands. On a Linux Jenkins agent, change `bat` to `sh`
and use shell variable syntax.

Create a SonarQube project with project key `area-calculator`, or allow analysis to create it
if your SonarQube configuration permits that.

## Docker

The Dockerfile expects the Maven JAR in `target/` and runs it with Java 17.
