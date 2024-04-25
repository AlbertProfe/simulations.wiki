# Project Overview

In this lab we are going to:

- Focus on create Maven project
- Test it with API Rest and web and fake data
- Create fake data at @Service



# Create project

<p align="center">
<img src="https://github.com/AlbertProfe/simulations/assets/20115148/c58f9924-6d80-41f9-b4fe-6ee98c3e8ac1" width="750">
</p>

[create project](https://start.spring.io/#!type=maven-project&language=java&platformVersion=3.2.3&packaging=jar&jvmVersion=17&groupId=com.example&artifactId=demo&name=demo&description=Demo%20project%20for%20Spring%20Boot&packageName=com.example.demo&dependencies=web,devtools,lombok,thymeleaf)

# Project

- IDE: IntelliJIdea Community 2023.3

## Project structure

![basic project structure](https://github.com/AlbertProfe/simulations/assets/20115148/bf485c2c-c753-40c5-8420-3de015cb1a73)

## Dependencies

**Maven Project** from [Spring Boot init](https://start.spring.io/)

- [Project Lombok](https://projectlombok.org/)
- [Java Faker](https://github.com/DiUS/java-faker)
- [Spring Boot 3.2.3](https://start.spring.io/)
- [Developer tools](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/html/using-boot-devtools.html)
- [Thymeleaf](https://www.thymeleaf.org/)

[pom.xml](https://github.com/AlbertProfe/simulations/blob/master/pom.xml)

## Tech stack

- Spring Boot 3.2.3
- Thymeleaf 3.1.2
- Api Rest

# Code

## Model

### `simulation` java class

[simulation.java](https://github.com/AlbertProfe/simulations/blob/aa6160619d70a162ffc846c9c97d1cf3fac70ec8/src/main/java/com/example/demo/Simulation.java)


```java
package com.example.demo;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor @AllArgsConstructor
public class Simulation {

    private String id;
    private String createdAt;
    private int time;
    private String user;
}


```
## Configuration

### application.properties

[application.properties](https://github.com/AlbertProfe/simulations/blob/aa6160619d70a162ffc846c9c97d1cf3fac70ec8/src/main/resources/application.properties)

```java
server.port=8083 
```


- [Embedded Web Servers](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html)
- [Change the HTTP Port](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html#howto-change-the-http-port)
- [Use a Random Unassigned HTTP Port](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html#howto-user-a-random-unassigned-http-port)

## Controller & Service

- [Simulation Rest Controller](https://github.com/AlbertProfe/simulations/blob/aa6160619d70a162ffc846c9c97d1cf3fac70ec8/src/main/java/com/example/demo/SimulationRestController.java)
- [Simulation Web Controller](https://github.com/AlbertProfe/simulations/blob/aa6160619d70a162ffc846c9c97d1cf3fac70ec8/src/main/java/com/example/demo/SimulationWebController.java)
- [Simulation Service](https://github.com/AlbertProfe/simulations/blob/aa6160619d70a162ffc846c9c97d1cf3fac70ec8/src/main/java/com/example/demo/SimulationService.java)

## Templates

[simulaions.html](https://github.com/AlbertProfe/simulations/blob/aa6160619d70a162ffc846c9c97d1cf3fac70ec8/src/main/resources/templates/simulations.html)

# Outputs & running

## Screenshots running

### Web

`http://localhost:8083/home`

![home rendered html on client](https://github.com/AlbertProfe/simulations/assets/20115148/40345cd5-8690-4ccd-b0b7-9bf7456c9cc2)

### API rest

`http://localhost:8083/simulations`

![get all simulations](https://github.com/AlbertProfe/simulations/assets/20115148/696e7288-0892-4b67-9369-76bbe6ae256f)
