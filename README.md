# Tomcat WAR Project

A minimal Maven web application for **Apache Tomcat 10.1** (Jakarta Servlet 6.0).

## Requirements
- JDK 17
- Apache Maven 3.8+
- Apache Tomcat 10.1

## Build the WAR
From the project root (the folder containing `pom.xml`):

```bash
mvn clean package
```

The WAR file will be created at:

```text
target/tomcat-war-project.war
```

## Deploy to Tomcat
Copy the WAR to Tomcat's `webapps` directory:

```bash
cp target/tomcat-war-project.war /path/to/apache-tomcat-10.1/webapps/
```

Start or restart Tomcat if needed. Tomcat normally deploys the WAR automatically.

## Test
Open:

```text
http://SERVER_PUBLIC_IP:8080/tomcat-war-project/
http://SERVER_PUBLIC_IP:8080/tomcat-war-project/hello
```

Make sure the server security group/firewall allows TCP port 8080.

## Important
This project uses `jakarta.servlet` and is intended for **Tomcat 10.1**.
For Tomcat 9, the application must use the older `javax.servlet` API instead.
