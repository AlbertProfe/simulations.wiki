# Project Overview

In this lab we are going to:

- Focus on API Rest and H2 JPA
- Delete web features
- Work on @OneToMany with 2 @Entities
- Define DDD

# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/21ab2787-db2d-43dd-83fb-42b62f849c66)

# POM

[pom.xml](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/pom.xml)

* new dependencies: **JPA** and **H2**

```xml
<dependency>
	<groupId>com.h2database</groupId>
	<artifactId>h2</artifactId>
	<scope>runtime</scope>
</dependency>
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

# Model

## JPA @OneToMany bidirectional

<img src="https://github.com/AlbertProfe/simulations/assets/20115148/2b3835d0-8187-44f2-ad21-f96f9afc3c5c" width=350>

## Entities

Annotations:

* `@OneToMany`: Establishes one-to-many relationship. Example: `Player` can have multiple `Simulation`. Used in JPA/Hibernate. Annotation: @OneToMany(mappedBy = "Player").`mappedBy`: Indicates the field on the inverse side of a **bidirectional** relationship. Specifies the field in the owning side that maps the relationship. Example: In a bidirectional OneToMany, mappedBy points to the field in the ManyToOne side.
* `@ManyToOne`: Specifies many-to-one relationship. Multiple instances are associated with one instance of another entity. Example: Many `simulation` belong to one `player`.
* `@JoinColumn`: Customizes join column. Example: Specifies foreign key column in @ManyToOne or @OneToOne relationships. Annotation: @JoinColumn(name = "PLAYER_FK").
* `@JsonIgnore`: Excludes field from serialization/deserialization. Example: Hides sensitive or irrelevant data in JSON responses. Annotation: @JsonIgnore.


### Player

![image](https://github.com/AlbertProfe/simulations/assets/20115148/84fcc447-0a28-4374-b0d0-525bcfccb2c1)


``` java
package com.example.demo.model;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.util.ArrayList;
import java.util.List;


@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Player {

    @Id
    private String id;
    private String player;
    private int age;
    private boolean active;

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Simulation> simulations = new ArrayList<>();

    public void addSimulation(Simulation simulation) {
        this.getSimulations().add(simulation);
        //if (simulation.getId() != null) simulation.getId().getSimulations().remove(simulation);
        simulation.setPlayer(this);
    }
}

```

### Simulation

![image](https://github.com/AlbertProfe/simulations/assets/20115148/bc39cf17-1a47-4236-942a-94b83717f701)


```java
package com.example.demo.model;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@NoArgsConstructor @AllArgsConstructor
@Entity
public class Simulation {

    @Id
    private String id;
    private String createdAt;
    private int timeElapsed;
    @JsonIgnore
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name="PLAYER_FK")
    private Player player;


}

```

# DataBase 

## H2 in-memory configuration

**datasource**

[application.properties](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/resources/application.properties)

```java
server.port=8089

#H2 DATASOURCE
spring.datasource.url=jdbc:h2:mem:0f74afd0-eefb-4b37-af9f-64249cb2ffa2
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver

spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect

#DDL
spring.jpa.hibernate.ddl-auto=create-drop

```

## CRUD Repository

* [PlayerRepository](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/repository/PlayerRepository.java)
* [SimulationRepository](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/repository/SimulationRepository.java)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/87d1537c-5653-41ee-941c-8d0741062f1d)


## Populate DB with fake data

**Fake data for `simulation` object**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/03fb2e05-4cf1-4c33-b912-88f7ae03a4f8)

## Command line runner
 
**Runner**

[RunnerFillingDB.java](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/utils/RunnerFillingDB.java)

## Service to Populate DB

**Player & Simulation**

* [PlayerService](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/service/PlayerService.java)
* [SimulationService](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/service/SimulationService.java)

We need to **assign** player to simulation related to `@ManyToOne` relationship (the _many_ side). When `JPA` writes objects to DB table/columns, there must be the `id` from `player` as **Foreign Key** in `simulation` table.

`simulation` table must have a column with the **Foreign Key** from `playe`r: `PLAYER_FK`

In **Java** `player` is an object. In **DB**, `simulation` table, `player` is an `id` (`PLAYER_FK`), `player` id as a **Foreign Key** 

```java
public void populate() {

        // locale in english
        Faker faker = new Faker(new Locale("en-GB"));
        List<Simulation> simulations;
        // ref variable creation UUID
        String uniqueID;

        for (int i = 0; i <10 ; i++ ){

            uniqueID = UUID.randomUUID().toString();
            Player player =  new Player();
            player.setId(uniqueID);
            player.setActive(true);
            player.setPlayer( faker.artist().name());
            player.setAge(faker.number().numberBetween(10, 100));

            simulations = simulationService.createFakeSimulations();

            for (int j = 0; j <10 ; j++ ) {
                player.addSimulation(simulations.get(j));
            }
            playerRepository.save(player);

        }
}
```

# Controller

## Rest Controller

![image](https://github.com/AlbertProfe/simulations/assets/20115148/fbd33061-cbfb-4eb2-b598-50436c28a275)

* [Player Rest Controller](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/controller/PlayerRestController.java)
* [Simulation RestController](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/controller/SimulationRestController.java)



# Output

## H2 console

`http://localhost:8089/h2-console/`

`SELECT * FROM PLAYER`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/2b5c942b-6167-4e5f-9367-71283ad04b4d)


`SELECT * FROM SIMULATION `

![image](https://github.com/AlbertProfe/simulations/assets/20115148/93de64c3-4c43-41be-8e70-9acdbb9c2747)


## Postman API Rest

`http://localhost:8089/api/v1/player/players`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/5a416a22-615c-49be-9c52-8d9e0f051bac)


