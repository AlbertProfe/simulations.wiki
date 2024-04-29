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

### imagePlayer

```java
package com.example.demo.model;

import jakarta.persistence.Id;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.springframework.data.mongodb.core.mapping.Document;
@Data
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "imagePlayer")
public class ImagePlayer {

    @Id
    private String id;
    private String nameImage;
    private String type;
    private Double size;
    private Byte dateImage;
}
```

# Repository

- [Repository]()

# Service




> [!NOTE]
> To **populate** the db we should modify `RunnerFillingDB`

- [Service]()

```java

```

#  Output
