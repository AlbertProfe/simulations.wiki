# Project overview

  - **player** `@Entity` `1:n` **imagePlayer** `@Document` 
  - `MongoDB `dependency and `application.properties` configuration: **string connection**

# Project structure

todo

# POM
[pom.xml]()

- **dependencies**: mongoDB

```xml
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-data-mongodb</artifactId>
	</dependency>
```

- **application.properties**:
[application.propertiesl]()

```xml
	
#MongoDB-DATSSORUCE
spring.data.mongodb.uri=mongodb+srv://simulationUser:1234@clustertest.138fac.mongodb.net/
spring.data.mongodb.database=simulations
```

# Model

## **player** `1:n` **imagePlayer**



## Entities

-  [Model]()


# Repository

- [Repository]()

# Service




> [!NOTE]
> To **populate** the db we should modify `RunnerFillingDB`

- [Service]()

```java

```

#  Output
