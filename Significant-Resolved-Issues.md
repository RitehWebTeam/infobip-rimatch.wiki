## Introduction
This page serves as a repository for significant resolved issues encountered throughout the development process. For each documented issue, you'll find a clear description of the problem encountered, the steps taken to resolve it, and any relevant takeaways or lessons learned. This information serves as a valuable resource for future reference and troubleshooting.

## Inconsistent line endings causing problems in Windows environment

### Context

Our project involved development across three environments:
1. **Linux with Docker**
2. **Windows WSL with Docker**
3. **Windows without Docker**
    - Here the backend was started directly with the JDK and the frontend was started using node/npm

New team members using **Windows with Docker** encountered unexpected build failures due to inconsistencies in line endings.

### The problem

When the backend docker image was being built the command `RUN ./mvnw dependency:go-offline` was failing and reporting an error that the `mnvw` file doesn't exist.

_Backend Dockerfile:_
```dockerfile
FROM eclipse-temurin:17-jdk-focal

RUN apt-get update && apt-get -y upgrade
RUN apt-get install -y inotify-tools

RUN mkdir -p /app
WORKDIR /app
COPY .mvn ./.mvn
COPY mvnw pom.xml ./

RUN chmod u+x ./mvnw
# This is failng
RUN ./mvnw dependency:go-offline 

COPY docker-entrypoint.sh .
COPY src ./src

EXPOSE 8080
EXPOSE 5005

CMD ["sh", "./docker-entrypoint.sh"]
```

The Dockerfile shows that `mnvw` is copied into the image with the command `COPY mvnw pom.xml ./` so it must exist. This was also confirmed by adding 
`RUN ls -al` right before the error which showed that `mvnw` file is there.

### The solution

Investigation revealed a [StackOverflow post](https://stackoverflow.com/questions/37419042/container-command-start-sh-not-found-or-does-not-exist-entrypoint-to-contain) which explained that Git for Windows by default converts line endings to Windows format (CRLF, `\r\n`) which disrupts shell scripts like `mvnw`, as they require Unix-style line endings (LF, `\n`) to work properly.

After manually changing the line endings from CRLF to LF the image was successfully built. 🎉 

#### Improving the solution

The current solution needed users to know about this problem and then manually worry about the line endings which is not an ideal situation. 
It would be much better if the files always had the correct line endings set automatically.

Again, after some research a useful GitHub docs [page](https://docs.github.com/en/get-started/getting-started-with-git/configuring-git-to-handle-line-endings) was discovered which talked about the `.gitattributes` file which allows configuration of line endings for different file types, this was exactly what was needed. Furthermore, a [GitHub repo](https://github.com/gitattributes/gitattributes) containing `.gitattributes` templates for different project types was found and it was used to create a `.gitattributes` file which covered our entire project.

## APK build not connecting to backend

### The Problem
After building the mobile app with `eas build` as APK, we noticed we could not log in to the app. Axios was returning default `Network error` and nothing else. Prior to that App was working in development mode. Problem only occurred in production mode.

### The Solution
The solution was found on this on expo's github [page](https://github.com/expo/expo/issues/22887) under closed issues. User that solved the issue for us suggested that we add a line of code in AndroidManifest file. The line that solved the issues was `android:usesCleartextTraffic="true"` which was added in application part of the manifest. After that no new issues regarding backend presented.