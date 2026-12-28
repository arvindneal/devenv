## maven archetype for a servlet program for java 17
For a Java 17 Servlet application, there is no official Maven archetype specifically for Jakarta Servlet + Java 17, but these are the most common options:

Option 1: Use maven-archetype-webapp (recommended)
mvn archetype:generate \
  -DarchetypeArtifactId=maven-archetype-webapp \
  -DgroupId=com.example \
  -DartifactId=servlet-demo \
  -DinteractiveMode=false


Generated structure:

servlet-demo
├── pom.xml
└── src
    └── main
        └── webapp
            ├── WEB-INF
            │   └── web.xml
            └── index.jsp


Then update the pom.xml for Java 17 and Servlet API.

Jakarta Servlet 6.0 (Tomcat 10.1+, Java 17)
<project>
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>servlet-demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>6.0.0</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>


Example servlet:

package com.example;

import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import java.io.IOException;

@WebServlet("/hello")
public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest req,
                         HttpServletResponse resp)
            throws IOException {

        resp.setContentType("text/plain");
        resp.getWriter().println("Hello Java 17 Servlet");
    }
}

Option 2: Generate a quickstart archetype and add web support
mvn archetype:generate \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DgroupId=com.example \
  -DartifactId=servlet-demo \
  -DinteractiveMode=false


Then:

Change packaging to war
Create src/main/webapp
Add Servlet dependency

This approach is useful if you want a cleaner project without JSP files.

If you're using IntelliJ Community Edition

You can create an empty Maven project and use this minimal pom.xml:

<packaging>war</packaging>

<dependencies>
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>


Then deploy the generated WAR to:

Tomcat 10.1+ (Jakarta namespace jakarta.servlet.*)
Jetty 12
WildFly 30+

Since you've recently been working with Jakarta EE 8/CDI, note that Jakarta EE 8 still uses the old javax.servlet.* package names. If you need a servlet project compatible with Jakarta EE 8 / Payara 5 / WildFly 26, use:

<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>


and import:

import javax.servlet.http.HttpServlet;


instead of jakarta.servlet.*.

## Jakarta EE and sevrlet versions
Here's the evolution of Servlet, Java EE / Jakarta EE, and Java version compatibility:

Platform	Servlet Version	Package Namespace	Typical Java Version
Java EE 6	Servlet 3.0	javax.servlet.*	Java 6+
Java EE 7	Servlet 3.1	javax.servlet.*	Java 7+
Java EE 8	Servlet 4.0	javax.servlet.*	Java 8+
Jakarta EE 8	Servlet 4.0	javax.servlet.*	Java 8+
Jakarta EE 9	Servlet 5.0	jakarta.servlet.*	Java 8+
Jakarta EE 9.1	Servlet 5.0	jakarta.servlet.*	Java 11+
Jakarta EE 10	Servlet 6.0	jakarta.servlet.*	Java 11+ (Java 17 recommended)
Jakarta EE 11	Servlet 6.1	jakarta.servlet.*	Java 17+
The big migration

Jakarta EE 8

import javax.servlet.http.HttpServlet;


Jakarta EE 9+

import jakarta.servlet.http.HttpServlet;


The API is nearly identical. The major change is the package rename from javax.* to jakarta.*.

For your Java 17 projects
If using Jakarta EE 8
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>


Works on:

Payara 5
WildFly 26 and earlier
Tomcat 9
If using Jakarta EE 10 (recommended for new projects)
<dependency>
    <groupId>jakarta.servlet</groupId>
    <artifactId>jakarta.servlet-api</artifactId>
    <version>6.0.0</version>
    <scope>provided</scope>
</dependency>


Works on:

Tomcat 10.1
Jetty 12
WildFly 30+
Payara 6
Open Liberty 23+
Since you're learning Jakarta EE (coming from Spring)

A good progression is:

Learn	Version
CDI	Jakarta EE 10
Servlet	6.0
JSP/JSTL	Jakarta EE 10
JPA	3.1
REST (JAX-RS)	3.1
Security	Jakarta Security 3.0

For new Java 17 development in 2026, I would start with Jakarta EE 10 + Servlet 6.0 + Tomcat 10.1 or Payara 6, unless you're maintaining an older Java EE 8 system. This aligns with current Jakarta APIs and avoids learning the legacy javax.* namespace first.

## for Servlet 4.0
For Servlet 4.0 (the version included in Java EE 8 and Jakarta EE 8), use:

Maven Dependency
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>

Java Version Support

Servlet 4.0 itself requires Java 8 or later, so it works fine with:

Java 8
Java 11
Java 17
Java 21
Package Imports

Use the javax namespace:

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

Maven Project Properties for Java 17
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
</properties>

Complete Minimal POM
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>servlet-demo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
            <version>4.0.1</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>
</project>

Compatible Servers
Server	Servlet Version
Tomcat 9.x	4.0
WildFly 26.x	4.0
Payara 5.x	4.0
GlassFish 5.x	4.0

If you're building a Java 17 + CDI application without Spring and want to stay in the javax.* ecosystem, a common stack is:

Java 17
Servlet 4.0.1 (javax.servlet)
CDI 2.0 (javax.enterprise)
Tomcat 9 (Servlet only) or Payara 5/WildFly 26 (full Java EE/Jakarta EE 8 stack).
