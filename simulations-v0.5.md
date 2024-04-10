# Pull-request to add `subscription` domain


- [Merge pull request #1 from sergijmejia/master](https://github.com/AlbertProfe/simulations/commit/ad9ed6550d69746d4039a66c3f918123dfbbd93a) by [Sergio Mejia](https://github.com/AlbertProfe/simulations/commits?author=sergijmejia)
- pull-request **without conflict**: [Subscription added #1 merged](https://github.com/AlbertProfe/simulations/pull/1)

# Project structure
![image](https://github.com/AlbertProfe/simulations/assets/20115148/d06748eb-8d00-4bbe-8fdd-e3dd55cbc7bc)
![image](https://github.com/AlbertProfe/simulations/assets/20115148/63fe7f7e-bcd2-4f94-b492-c9843b76c5a5)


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
![image](https://github.com/AlbertProfe/simulations/assets/20115148/389f4c33-68dc-4cef-a910-da3061ee7c3a)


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
//.. imports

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

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Subscription> subscriptions = new ArrayList<>();

    public void addSimulation(Simulation simulation) {
        this.getSimulations().add(simulation);
        //if (simulation.getPlayer() != null) simulation.getPlayer().getSimulations().remove(simulation);
        simulation.setPlayer(this);
    }

    public void addSubscription(Subscription subscription) {
        this.getSubscriptions().add(subscription);
        //if (subscription.getgetPlayer() != null) subscription.getPlayer().getSubscriptions().remove(subscription);
        subscription.setPlayer(this);
    }
}



```

### Subscription

![image](https://github.com/AlbertProfe/simulations/assets/20115148/61714998-a7dd-4957-aaa5-95c5f00b5217)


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
public class Subscription {

    @Id
    private String id;
    private String subscriptionStartedAt;
    private Boolean subscriptionActive;
    private String payment;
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
* [SubscriptionRepository](https://github.com/AlbertProfe/simulations/blob/ad9ed6550d69746d4039a66c3f918123dfbbd93a/src/main/java/com/example/demo/repository/SubscriptionRepository.java)

```java
package com.example.demo.repository;

import com.example.demo.model.Subscription;
import org.springframework.data.repository.CrudRepository;

public interface SubscriptionRepository extends CrudRepository<Subscription, String> {}
```

## Populate DB with fake data

**Fake data for `subscription` object**

## Command line runner
 
**Runner**

[RunnerFillingDB.java](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/utils/RunnerFillingDB.java)

## Service to Populate DB

**Player & Subscription**

* [PlayerService](https://github.com/AlbertProfe/simulations/blob/ad9ed6550d69746d4039a66c3f918123dfbbd93a/src/main/java/com/example/demo/service/PlayerService.java)
* [SubscriptonService](https://github.com/AlbertProfe/simulations/blob/ad9ed6550d69746d4039a66c3f918123dfbbd93a/src/main/java/com/example/demo/service/SubscriptionService.java)



# Controller

## Rest Controller

* [Player Rest Controller](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/controller/PlayerRestController.java)
* [Subscription RestController](https://github.com/AlbertProfe/simulations/blob/ad9ed6550d69746d4039a66c3f918123dfbbd93a/src/main/java/com/example/demo/controller/SubscriptionRestController.java)



# Output

## H2 console

`http://localhost:8089/h2-console/`


## Postman API Rest

[postman api docs simulation](https://documenter.getpostman.com/view/7473960/2sA2xnwV4w)

`http://localhost:8089/api/v1/player/players`

`http://localhost:8089/api/v1/subscription/subscriptios`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/0db6c450-549c-4610-9891-2349f1c368dc)



