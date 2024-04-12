# Pull-request (2) to add `payment/card` domain

- [card domain pull-request](https://github.com/AlbertProfe/simulations/pull/4) by [Olga Savastova](https://github.com/savasto)
- [payment domain pull-request](https://github.com/AlbertProfe/simulations/pull/3) by [Catherine](https://github.com/Cath2Bcn)

## pull-request Conflicts

`pull-request` **Conflicts** must be resolved: this branch has conflicts that must be resolved.


### Card

[savasto](https://github.com/savasto) wants to merge 2 commits into [AlbertProfe:master](https://github.com/AlbertProfe/simulations/tree/master) from [savasto:master](https://github.com/savasto/simulations/tree/master)

Use the [web editor](https://github.com/AlbertProfe/simulations/pull/4/conflicts) or the  to resolve conflicts.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/e3f35d54-5958-4e51-92eb-ddbac455a97b)

### Payment

[Cath2Bcn](https://github.com/Cath2Bcn) wants to merge 2 commits into [AlbertProfe:master](https://github.com/AlbertProfe/simulations/tree/master) from [Cath2Bcn:master](https://github.com/Cath2Bcn/Simulations/tree/master)


Use the [web editor](https://github.com/AlbertProfe/simulations/pull/3/conflicts) or the  to resolve conflicts.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/7f6944fa-e043-4545-a7e1-2a31108503b1)



# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/74b19626-3998-4998-9a84-a8de0d998cdc)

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

![image](https://github.com/AlbertProfe/simulations/assets/20115148/9aea9731-c1d1-4391-aee3-a444b8a54928)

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

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Payment> payments = new ArrayList<>();

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Card> cards = new ArrayList<>();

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

    public void addPayment(Payment payment) {
        this.getPayments().add(payment);
        //if (simulation.getId() != null) simulation.getId().getSimulations().remove(simulation);
        payment.setPlayer(this);
    }

    public void addCard(Card card) {
        this.getCards().add(card);
        card.setPlayer(this);
    }
}



```

### Payment

```java
package com.example.demo.model;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.util.Date;

@Data
@NoArgsConstructor @AllArgsConstructor
@Entity
public class Payment {

    @Id
    private String id;
    private String date;
    private double cost;
    private String concept;
    private boolean isPaid;

    @JsonIgnore
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name="PLAYER_FK")
    private Player player;

}
```
### Card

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
public class Card {

    @Id
    private String id;
    private int numberOfCard;
    private int maxCredit;
    private int expDate;
    private boolean active;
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

* [PlayerRepository](https://github.com/AlbertProfe/simulations/blob/780867daec7a4bdffc709f991795bc8c7c824529/src/main/java/com/example/demo/repository/PlayerRepository.java)
* [PaymentRepository](https://github.com/AlbertProfe/simulations/blob/780867daec7a4bdffc709f991795bc8c7c824529/src/main/java/com/example/demo/repository/PaymentRepository.java)
* [CardRepository](https://github.com/AlbertProfe/simulations/blob/780867daec7a4bdffc709f991795bc8c7c824529/src/main/java/com/example/demo/repository/CardRepository.java)

```java
package com.example.demo.repository;

import com.example.demo.model.Payment;
import org.springframework.data.repository.CrudRepository;

public interface PaymentRepository extends CrudRepository<Payment, String> {}
```
```java
package com.example.demo.repository;

import com.example.demo.model.Card;
import org.springframework.data.repository.CrudRepository;

public interface CardRepository extends CrudRepository<Card, String> {}
```

## Populate DB with fake data

**Fake data for `subscription` object**

## Command line runner
 
**Runner**

[RunnerFillingDB.java](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/src/main/java/com/example/demo/utils/RunnerFillingDB.java)

## Service to Populate DB

**Player & Payment/Card**

* [PlayerService]()
* [PaymentService]()
* [CardService]()


# Controller

## Rest Controller

* [Player Rest Controller](https://github.com/AlbertProfe/simulations/blob/780867daec7a4bdffc709f991795bc8c7c824529/src/main/java/com/example/demo/service/PlayerService.java)
* [Payment Rest Controller](https://github.com/AlbertProfe/simulations/blob/780867daec7a4bdffc709f991795bc8c7c824529/src/main/java/com/example/demo/service/PaymentService.java)
* [Card Rest Controller](https://github.com/AlbertProfe/simulations/blob/780867daec7a4bdffc709f991795bc8c7c824529/src/main/java/com/example/demo/service/CardService.java)



# Output

## H2 console

`http://localhost:8089/h2-console/`


## Postman API Rest

[postman api docs simulation](https://documenter.getpostman.com/view/7473960/2sA2xnwV4w)

`http://localhost:8089/api/v1/player/players`

`http://localhost:8089/api/v1/payment/payments`

`http://localhost:8089/api/v1/card/cards`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/8c664b4b-1251-41cc-ac6c-89b4708ebe4c)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/8c9648aa-46a5-496d-8590-fd6e201fb1c1)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/6b432d3b-d21b-4fee-8b1e-146a9c0057da)




