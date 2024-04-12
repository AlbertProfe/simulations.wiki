# Pull to update local from remote `subscription/payment/card` domain

![image](https://github.com/AlbertProfe/simulations/assets/20115148/160426ef-2238-4320-b17f-fe10d4b6ea40)

## tracking connections in Git

> By default, branches in Git have nothing to do with each other. However, when you tell a local branch to "track" a remote branch, you create a connection between these two branches. Your local branch now has a "counterpart" on the remote server.

```terminal
$ git checkout --track origin/dev
Branch dev set up to track remote branch dev from origin.
Switched to a new branch 'dev'

```

## git fetch

> The git `fetch` command downloads commits, files, and refs from a remote repository into your local repo. 

Fetching is what you do when you want to see what everybody else has been working on. It lets you see how the central history has progressed, but it doesn’t force you to actually merge the changes into your repository. Git isolates fetched content from existing local content; **it has absolutely no effect on your local development work.** 

## git pull

**git pull** is actually an alias to 2 commands: `git fetch` + `git merge`

```terminal
# Update your local repo with the latest code:
git fetch --all --prune

# Merge the changes (you already did a pull)`
git merge origin master

```

# Project structure

to-do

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

* [PlayerRepository]()
* [PaymentRepository]()
* [CardRepository]()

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

* [Player Rest Controller]()
* [Payment Rest Controller]()
* [Card Rest Controller]()



# Output

## H2 console

`http://localhost:8089/h2-console/`


## Postman API Rest

[postman api docs simulation](https://documenter.getpostman.com/view/7473960/2sA2xnwV4w)

`http://localhost:8089/api/v1/player/players`

`http://localhost:8089/api/v1/payment/payments`

to-do image



