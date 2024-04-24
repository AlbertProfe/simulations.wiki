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
## remote repo

repo by [enchufin](https://github.com/enchufin/simulations) with the `social` domain done and ready to add upstream.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/80a4876e-74d1-4c7d-921e-fa33d200a72e)

remote repo, [albertprofe](https://github.com/albertprofe/simulations), is adding commits day after day. Thus remote repo, [enchufin](https://github.com/enchufin/simulations). is a lot of commits **behind**.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/7ca3a8df-332e-41ed-b4b3-c3a60b6e0091)

> [!IMPORTANT]  
> So, in this case, [enchufin](https://github.com/enchufin/simulations) is going to:
>
> 1. **update/sync his local repo** with the upstream updates (`git checkout & pull`)
> 2. solving the conflicts with merge **local IntellJIdea tool** on a new branch (`AlbertProfe-master`)
> 3. create remote repo branch (`AlbertProfe-master`)
> 4. `push` to **remote enchufin repo** branch (`AlbertProfe-master`)
> 5. and after that [enchufin](https://github.com/enchufin/simulations) will make a pull-request to [albertprofe](https://github.com/albertprofe/simulations) with `social` domain with no conflicts.
>
> And **albertprofe** will:
>
> 6. accept the `pull-request` with no conflicts
> 7. update his local repo
>


## Download **albertprofe** project to **enchufin** and solve conflicts

First at all, [enchufin](https://github.com/enchufin/simulations) will download the project to local:

![image](https://github.com/AlbertProfe/simulations/assets/20115148/b210cb20-1e60-4127-b40a-bd1b2e92a801)

![warning zoom](https://github.com/AlbertProfe/simulations/assets/20115148/5f9ffaa5-94e7-496e-aeab-d1c835bbe814)


First at all: [checkout](https://www.atlassian.com/git/tutorials/using-branches/git-checkout)

```terminal
git checkout -b ＜new-branch＞ ＜existing-branch＞
```

By default `git checkout -b` will base the new-branch off the current **HEAD**. An optional additional branch parameter can be passed to git checkout. In the above example, ＜existing-branch＞ is passed which then bases new-branch off of existing-branch instead of the current **HEAD**.

And then, `git pull`

```terminal
git pull https://github.com/AlbertProfe/simulations.git master
```

Then with **IntellJIdea** [tool](https://www.jetbrains.com/help/idea/resolve-conflicts.html) [enchufin](https://github.com/enchufin/simulations) will resolve Git conflicts and then merge-commit.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/ef1b5de3-3551-4fd3-a3d6-e267bd9f7be4)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/4d87d453-7ce4-4efe-88bd-dbd81bb825ef)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/7e47d888-a511-44f1-bdad-d3cd7e00bb0b)

## enchufin pull-request

After that, [enchufin](https://github.com/enchufin/simulations) will `make a pull-request`:

![image](https://github.com/AlbertProfe/simulations/assets/20115148/25e740a8-6201-4288-a313-cdb128647b1a)


**The pull-request in this case will have no conflict!** (on github cloud) 

![image](https://github.com/AlbertProfe/simulations/assets/20115148/0133ff50-8dd4-4463-81df-d22b82bcdd41)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/56845c7f-5c23-4ffd-81c6-772a40001630)

[AlbertProfe](https://github.com/AlbertProfe) merged commit [f1812d4](https://github.com/AlbertProfe/simulations/commit/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9) into AlbertProfe:master [now](https://github.com/AlbertProfe/simulations/pull/8#event-12569814065)

## update albertprofe local

Last step, update local project albertprofe:

![image](https://github.com/AlbertProfe/simulations/assets/20115148/ed2759a2-9a6b-4c13-9ebe-8a3c29cfa598)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/f622e0df-053a-4609-9192-7a898d038105)



# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/60cbe736-eca6-41e1-b487-30ab1746b212)

# POM

[pom.xml](https://github.com/AlbertProfe/simulations/blob/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/pom.xml)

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

[Model](https://github.com/AlbertProfe/simulations/tree/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/src/main/java/com/example/demo/model)

Annotations:

* `@OneToMany`: Establishes one-to-many relationship. Example: `Player` can have multiple `Simulation`. Used in JPA/Hibernate. Annotation: @OneToMany(mappedBy = "Player").`mappedBy`: Indicates the field on the inverse side of a **bidirectional** relationship. Specifies the field in the owning side that maps the relationship. Example: In a bidirectional OneToMany, mappedBy points to the field in the ManyToOne side.
* `@ManyToOne`: Specifies many-to-one relationship. Multiple instances are associated with one instance of another entity. Example: Many `simulation` belong to one `player`.
* `@JoinColumn`: Customizes join column. Example: Specifies foreign key column in @ManyToOne or @OneToOne relationships. Annotation: @JoinColumn(name = "PLAYER_FK").
* `@JsonIgnore`: Excludes field from serialization/deserialization. Example: Hides sensitive or irrelevant data in JSON responses. Annotation: @JsonIgnore.

### Player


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

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Subscription> subscriptions = new ArrayList<>();

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Payment> payments = new ArrayList<>();

     @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Card> cards = new ArrayList<>();

    @OneToMany(mappedBy = "player", cascade = CascadeType.ALL)
    private List<Social> socials = new ArrayList<>();

    public void addSimulation(Simulation simulation) {
        this.getSimulations().add(simulation);
        //if (simulation.getId() != null) simulation.getId().getSimulations().remove(simulation);
        simulation.setPlayer(this);
    }
    public void addSocial(Social social) {
        this.getSocials().add(social);
        social.setPlayer(this);
    }


    public void addCard(Card card) {
        this.getCards().add(card);
        card.setPlayer(this);
    }

    public void addPayment(Payment payment) {
        this.getPayments().add(payment);
        //if (simulation.getId() != null) simulation.getId().getSimulations().remove(simulation);
        payment.setPlayer(this);
    }

    public void addSubscription(Subscription subscription) {
        this.getSubscriptions().add(subscription);
        //if (subscription.getId() != null) subscription.getId().getSubscriptions().remove(subscription);
        subscription.setPlayer(this);

    }
}
```

### Social

```java
package com.example.demo.model;

import com.fasterxml.jackson.annotation.JsonIgnore;
import jakarta.persistence.*;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.ArrayList;
import java.util.List;

@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Social {
    @Id
    private String id;
    private String name;
    private boolean isActive;
    private int numberDays;
    private String socialUrl;
    private String icon;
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

* [Repository](https://github.com/AlbertProfe/simulations/tree/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/src/main/java/com/example/demo/repository)



```java
package com.example.demo.repository;

import com.example.demo.model.Social;
import org.springframework.data.repository.CrudRepository;

public interface SocialRepository extends CrudRepository<Social, String> {}
```


## Populate DB with fake data

**Fake data for `social` object**

## Command line runner
 
**Runner**

[RunnerFillingDB.java](https://github.com/AlbertProfe/simulations/blob/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/src/main/java/com/example/demo/utils/RunnerFillingDB.java)

## Service to Populate DB

**Player & Social**

* [Service](https://github.com/AlbertProfe/simulations/tree/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/src/main/java/com/example/demo/service)


# Controller

## Rest Controller

* [Player Rest Controller](https://github.com/AlbertProfe/simulations/blob/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/src/main/java/com/example/demo/controller/PlayerRestController.java)
* [Social Rest Controller](https://github.com/AlbertProfe/simulations/blob/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9/src/main/java/com/example/demo/controller/SocialRestController.java)



# Output

## H2 console

`http://localhost:8089/h2-console/`


## Postman API Rest

[postman api docs simulation](https://documenter.getpostman.com/view/7473960/2sA2xnwV4w)

`http://localhost:8089/api/v1/player/players`

`http://localhost:8089/api/v1/social/socials`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/1dac9c84-a225-40af-b0c9-7a94887c43a2)



