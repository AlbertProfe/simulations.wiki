
# Create project


<p align="center">
<img src="https://github.com/AlbertProfe/simulations/assets/20115148/f3215537-c70e-4f23-b172-e17be4cd85da" width="750">
</p>

[create project](https://start.spring.io/#!type=maven-project&language=java&platformVersion=3.2.3&packaging=jar&jvmVersion=17&groupId=com.example&artifactId=demo&name=demo&description=Demo%20project%20for%20Spring%20Boot&packageName=com.example.demo&dependencies=web,devtools,lombok,thymeleaf,data-jpa,h2)

# Project

- IDE: IntelliJIdea Community 2023.3

## Project structure

_to-do image_

## Dependencies

**Maven Project** from [Spring Boot init](https://start.spring.io/)

- [Project Lombok](https://projectlombok.org/)
- [Java Faker](https://github.com/DiUS/java-faker)
- [Spring Boot 3.2.3](https://start.spring.io/)
- [Developer tools](https://docs.spring.io/spring-boot/docs/1.5.16.RELEASE/reference/html/using-boot-devtools.html)
- [Thymeleaf](https://www.thymeleaf.org/)
- [JPA](https://spring.io/projects/spring-data-jpa)
- [H2 database testing](https://www.h2database.com/html/main.html)

[pom.xml](a)

## Tech stack

- Spring Boot 3.2.3
- Thymeleaf 3.1.2
- Api Rest
- Postman to test
- H2 DataBase

# Code

## Model

### `simulation` java class

[simulation java class](a)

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

[application properties](a)

```java

server.port=8083


spring.h2.console.enabled=true
spring.h2.console.settings.trace=false
spring.h2.console.settings.web-allow-others=false


#H2 DATASOURCE
##spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.url=jdbc:h2:mem:0f74afd0-eefb-4b37-af9f-64249cb2ffa2
#spring.datasource.url=jdbc:h2:tcp:/localhost/~/home/albert/MyProjects/MyDBs/h2DBs/monitorBook
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver

#JPA
#spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5Dialect
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect
spring.jpa.defer-datasource-initialization=true

#Remove banner
spring.main.banner-mode=off

#DDL
#example: create table book_table (book_id bigint not null, author varchar(255), isbn varchar(255), pages integer not null, published_year integer, book_title varchar(255), primary key (book_id))
spring.jpa.hibernate.ddl-auto=create
```


- [Embedded Web Servers](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html)
- [Change the HTTP Port](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html#howto-change-the-http-port)
- [Use a Random Unassigned HTTP Port](https://docs.spring.io/spring-boot/docs/2.0.5.RELEASE/reference/html/howto-embedded-web-servers.html#howto-user-a-random-unassigned-http-port)

## Controller & Service

- [Simulation Rest Controller]()
- [Simulation Service]()

## Repository

- [Simulation CRUD Repository]()

## Templates

In this version there are no templates, it is just a API Rest version


# H2 database

**H2 Database** is an open-source relational database management system (RDBMS) written in Java. It is designed to be fast, lightweight, and embeddable, making it suitable for development, testing, and small to medium-sized applications. H2 Database supports standard SQL syntax and provides features such as transactions, triggers, stored procedures, and more.

One of the notable features of H2 Database is its ability to run in embedded mode, where it can be embedded within Java applications, allowing developers to create self-contained applications with an embedded database. Additionally, H2 Database supports in-memory databases, which are stored entirely in RAM, providing extremely fast read and write operations, albeit with data being volatile and not persisted beyond the lifetime of the application.

**H2 Database is popular among developers for its simplicity, performance, and ease of integration, making it a preferred choice for projects requiring an embedded or lightweight database solution.**

## Step-by-step open web console

![image](https://github.com/AlbertProfe/simulations/assets/20115148/fab5d0a8-64a0-439c-baba-09d851a92c4c)

1. **URL**: Navigate to `http://localhost:8083/h2-console`.
2. **Select H2 Embedded**: Choose the H2 embedded database option.
3. **Driver Class and JDBC URL**: Use `org.h2.Driver` as the driver class and `jdbc:h2:mem:**your-hash**` as the JDBC URL.
4. **Username and Password**: Enter `sa` as both the username and password.

## H2 console

![image](https://github.com/AlbertProfe/simulations/assets/20115148/a9b37f36-dd41-4d1b-85b6-5395ddde4e58)



# Outputs & Running 

## Screenshots



### API rest

`http://localhost:8083/simulations`
