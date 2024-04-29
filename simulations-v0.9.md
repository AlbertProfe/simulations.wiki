# Project overview

  - `n:m` with `1:n` and `n:1`: join table as `@Entity`
      - `@JoinColumn` as **foreign key** at many-side
      - and `mappedby` at `List` at one-side
  - `n:m` [relationship](https://docs.jboss.org/hibernate/jpa/2.1/api/javax/persistence/ManyToMany.html): `inverse-side` or `owning-side`
     - Every @ManyToMany association has **two sides** and a **join table**:
       - the owning side
       - the **join table** for the relationship created 
         - the **join table** must be specified on the **owning side**. 
       - and the non-owning, or inverse, side.
     - If the association is bidirectional, either side may be designated as the owning side.
     - If the relationship is (not) bidirectional, the **non-owning side must use the `mappedBy` element of the @ManyToMany annotation** to specify the relationship field or property of the owning side. 
  - Annotations:
    - @OneToMany & @ManyToOne 
    - @ManyToMany
    - @JoinTable
    - @JoinColumn
    - @JsonIgnore
  - H2 database & **CommandLineRunner** to fill **all tables** with _fake-data_ (Java Faker)

# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/c19b53e3-967a-45be-b507-db48235807a2)
![image](https://github.com/AlbertProfe/simulations/assets/20115148/a1aeee3d-4cf2-4bab-b853-01b2531210ed)

# POM
[pom.xml](https://github.com/AlbertProfe/simulations/blob/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f/pom.xml)

- **dependencies**: JPA and H2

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

## JPA @ManyToMany: Player, TrafficTrial & University

This lab will provide the two ways to `n:m` relationship, in this example, there are two **many-to-many** relationships:

- `Player` with `TrafficTrial` via `Enrollments` (using a join table Enrolling)
- `TrafficTrial` with `University`

**Player with TrafficTrial via Enrollments**: This represents a scenario where a player can enroll in multiple traffic trials, and a traffic trial can have multiple players. The `Enrolling` class serves as the join table between `Player` and `TrafficTrial`.

**TrafficTrial with University**: This represents a scenario where a traffic trial can be associated with multiple universities, and a university can have multiple traffic trials.


[![](https://mermaid.ink/img/pako:eNqtVMFugzAM_ZUoJ9a1h13RVGnautM2TWp3mbh4xHSRQoJCqISq_vsCpcRQOvVQeuDh-hn7PZM9T41AHvNUQVm-SNhayBPN_NVG2KeCGi3bH2PNtVg7K_WWSXEeK9psEpfaMdgiifwYoxA0g9TJHf3jTZbucS3zSoGTRi9Z2eMypN3vjBQMhAiZUYCEczcuvdLWKOW7XDI8wanCfV7Uo0Doqh6oROT1V8qUWgSH4smNlHIyx5WCokRK6iyg2vr30w5Co1c2cJznxTcx6qCAOkftzhkCQT0bLWTrB_u_vTa-sZBlMt1YCYo58jA5wiD79lPcfANC1S_t99iW0tVLVvV4qm7IjAIkHFJ6pFEnEmFdKVEo_gE5TtlagHUjsRoJawT7aiot2sUez0zdWg7MnZqbZkcX12Jq-ubW7VfCHxLOZouFRzOPyFcXs9RoB_J0TlxgBDPHhEFP19OIHcdUT5p1cFCSEpsfn_McbQ5S-JO3dTLh7he9QTz2UGAGlXIJT_TBp0LlzLrWKY8zry_OeVV4V7A7rPso-m_T2PfuOG9uc16A_jbmlHP4A2VV3z0?type=png)](https://mermaid.live/edit#pako:eNqtVMFugzAM_ZUoJ9a1h13RVGnautM2TWp3mbh4xHSRQoJCqISq_vsCpcRQOvVQeuDh-hn7PZM9T41AHvNUQVm-SNhayBPN_NVG2KeCGi3bH2PNtVg7K_WWSXEeK9psEpfaMdgiifwYoxA0g9TJHf3jTZbucS3zSoGTRi9Z2eMypN3vjBQMhAiZUYCEczcuvdLWKOW7XDI8wanCfV7Uo0Doqh6oROT1V8qUWgSH4smNlHIyx5WCokRK6iyg2vr30w5Co1c2cJznxTcx6qCAOkftzhkCQT0bLWTrB_u_vTa-sZBlMt1YCYo58jA5wiD79lPcfANC1S_t99iW0tVLVvV4qm7IjAIkHFJ6pFEnEmFdKVEo_gE5TtlagHUjsRoJawT7aiot2sUez0zdWg7MnZqbZkcX12Jq-ubW7VfCHxLOZouFRzOPyFcXs9RoB_J0TlxgBDPHhEFP19OIHcdUT5p1cFCSEpsfn_McbQ5S-JO3dTLh7he9QTz2UGAGlXIJT_TBp0LlzLrWKY8zry_OeVV4V7A7rPso-m_T2PfuOG9uc16A_jbmlHP4A2VV3z0)

## Entities

-  [Model](https://github.com/AlbertProfe/simulations/tree/9791b4105e0325d2ab7d4020f96d37c01f173ea1/src/main/java/com/example/demo/model)


# Repository

- [Repository](https://github.com/AlbertProfe/simulations/tree/9791b4105e0325d2ab7d4020f96d37c01f173ea1/src/main/java/com/example/demo/repository)

# Service

![image](https://github.com/AlbertProfe/simulations/assets/20115148/63cc42b0-95a9-4279-9fdd-1b0472ede2ae)


> [!NOTE]
> To **populate** the db we should modify `RunnerFillingDB`

- [Service](https://github.com/AlbertProfe/simulations/tree/9791b4105e0325d2ab7d4020f96d37c01f173ea1/src/main/java/com/example/demo/service)

```java
@Component
public class RunnerFillingDB implements ApplicationRunner {
    @Autowired
    PlayerService playerService;
    @Autowired
    TrafficTrialService trafficTrialService;
    @Autowired
    EnrollmentService enrollmentService;
    @Override
    public void run(ApplicationArguments args) throws Exception {

        trafficTrialService.populate();
        playerService.populate();
        enrollmentService.populate();
    }
}

```

## TrafficTrialService

This Spring Boot service class, `TrafficTrialService`, is responsible for populating a H2 database table with fake data related to traffic trials. Let's break down the logic:

1. **Autowired Repositories and Services**: The class injects `TrafficTrialRepository`, `UniversityRepository`, and `UniversityService` using Spring's `@Autowired` annotation. These repositories and service will be used to interact with the database and create fake data for the `TrafficTrial` and `University` entities.

2. **createFakeTrafficTrials() Method**: This method generates fake traffic trial data using the `Faker` library. It creates a list of `TrafficTrial` objects with random values for attributes such as `id`, `initDate`, `endingDate`, `budget`, `mainInvestigator`, `qty`, `status`, and `description`.

3. **populate() Method**: This method is responsible for populating the database with fake data. It calls `createFakeTrafficTrials()` to get a list of fake traffic trials and `createFakeUniversitys()` from the `UniversityService` to get a list of fake universities.

4. **Saving Data**: It iterates over each `TrafficTrial` object and saves it to the `TrafficTrialRepository`. Then, it iterates over each `University` object, saves it to the `UniversityRepository`, associates it with the corresponding `TrafficTrial`, and saves the updated `TrafficTrial` object again.

5. **Return**: Finally, it returns the list of fake traffic trials.

This service class encapsulates the logic for generating and populating fake data into the database. It's useful for testing purposes or for initializing a database with sample data.


```java
package com.example.demo.service;

import com.example.demo.repository.UniversityRepository;
import com.example.demo.service.UniversityService;
import com.example.demo.model.TrafficTrial;
import com.example.demo.model.University;
import com.example.demo.repository.TrafficTrialRepository;
import com.github.javafaker.Faker;
import jakarta.persistence.AttributeOverride;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.*;

@Service
public class TrafficTrialService {

    @Autowired
    TrafficTrialRepository trafficTrialRepository;
    @Autowired
    UniversityRepository universityRepository;
    @Autowired
    UniversityService universityService;

    public List<TrafficTrial> createFakeTrafficTrials() {

        // locale in english
        Faker faker = new Faker(new Locale("en-GB"));
        Date date = new Date();
        List<TrafficTrial> trafficTrials = new ArrayList<>();
        // ref variable creation UUID
        String uniqueID;

        for (int i = 0; i <5 ; i++ ){
            uniqueID = UUID.randomUUID().toString();
            TrafficTrial trafficTrial= new TrafficTrial();
            trafficTrial.setId(uniqueID);
            trafficTrial.setInitDate(date.toString());
            trafficTrial.setEndingDate(date.toString());
            trafficTrial.setBudget(faker.number().randomDouble(2,10000,50000));
            trafficTrial.setMainInvestigator(faker.name().fullName().toString());
            trafficTrial.setQty(14);
            trafficTrial.setStatus("IN-PROGRESS");
            trafficTrial.setDescription("description");

            trafficTrials.add(trafficTrial);
        }

        return trafficTrials;
    }

    public List<TrafficTrial> populate() {

        List<TrafficTrial> trafficTrials = createFakeTrafficTrials();
        List<University> universitys = universityService.createFakeUniversitys();

        for (TrafficTrial tt: trafficTrials){
            trafficTrialRepository.save(tt);
            for (University uni: universitys){
                universityRepository.save(uni);
                tt.addUniversity(uni);
                trafficTrialRepository.save(tt);
            }
        }
        return trafficTrials;
    }
}

```

## EnrollmentService

This Spring Boot service class, `EnrollmentService`, is responsible for creating and populating fake enrollments related to players and traffic trials in a H2 database table. Let's delve into its logic:

1. **Autowired Repositories**: The class injects `EnrollmentRepository`, `PlayerRepository`, and `TrafficTrialRepository` using Spring's `@Autowired` annotation. These repositories will be used to interact with the database.

2. **createFakeEnrollments() Method**: This method generates fake enrollment data using the `Faker` library. It retrieves all players and traffic trials from their respective repositories. Then, for each player, it iterates over all traffic trials and creates an enrollment for each combination of player and traffic trial. It assigns random values for attributes such as `id`, `joinDate`, `salary`, `status`, and sets `active` to `true`.

3. **populate() Method**: This method calls `createFakeEnrollments()` to get a list of fake enrollments and saves each enrollment to the `EnrollmentRepository`.

4. **Return**: Finally, it returns the list of fake enrollments.

This service class encapsulates the logic for generating and populating fake enrollment data into the database, linking players to traffic trials. It's useful for testing or initializing a database with sample data.


```java
package com.example.demo.service;

import com.example.demo.model.Enrollment;
import com.example.demo.model.Player;
import com.example.demo.model.TrafficTrial;
import com.example.demo.repository.EnrollmentRepository;
import com.example.demo.repository.PlayerRepository;
import com.example.demo.repository.TrafficTrialRepository;
import com.github.javafaker.Faker;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.*;

@Service
public class EnrollmentService {

    @Autowired
    EnrollmentRepository enrollmentRepository;
    @Autowired
    PlayerRepository playerRepository;
    @Autowired
    TrafficTrialRepository trafficTrialRepository;

    public List<Enrollment> createFakeEnrollments() {

        // locale in english
        Faker faker = new Faker(new Locale("en-GB"));
        Date date = new Date();

        List<Enrollment> enrollments = new ArrayList<>();
        Iterable<Player> players = playerRepository.findAll();
        Iterable<TrafficTrial> trafficTrials = trafficTrialRepository.findAll();

        // ref variable creation UUID
        String uniqueID;

        for (Player player : players){

            for (TrafficTrial trafficTrial : trafficTrials){

                uniqueID = UUID.randomUUID().toString();
                Enrollment enrollment = new Enrollment();

                enrollment.setId(uniqueID);
                enrollment.setJoinDate(date.toString());
                enrollment.setSalary(faker.number().randomDouble(2, 1000, 3000));
                enrollment.setStatus("IN-PROGRESS");
                enrollment.setActive(true);

                enrollment.setPlayer(player);
                enrollment.setTrafficTrial(trafficTrial);

                enrollments.add(enrollment);
            }
        }


        return enrollments;
    }

    public List<Enrollment> populate() {

        List<Enrollment> enrollments = createFakeEnrollments();

        for (Enrollment enrollment : enrollments){
            enrollmentRepository.save(enrollment);
        }
        return enrollments;
    }
}

```

## UniversityService

This `UniversityService` class is responsible for generating fake data related to universities and populating a database table with this data.

1. **Autowired Repository**: The class injects `UniversityRepository` using Spring's `@Autowired` annotation. This repository will be used to interact with the database.

2. **createFakeUniversitys() Method**: This method generates fake university data using the `Faker` library. It creates a list of `University` objects with random values for attributes such as `id`, `name`, `faculty`, `establishmentYear`, and initializes an empty list for associated `TrafficTrial` objects.

3. **populate() Method**: This method is responsible for populating the database with fake university data. It calls `createFakeUniversitys()` to get a list of fake universities and saves each university to the database using the `UniversityRepository`.

4. **Return**: Finally, it returns the list of fake universities.

This service class encapsulates the logic for generating and populating fake university data into the database. It's useful for testing purposes or for initializing a database with sample data.


```java
package com.example.demo.service;

import com.example.demo.model.University;
import com.example.demo.repository.UniversityRepository;
import com.github.javafaker.Faker;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import java.util.*;

@Service
public class UniversityService {
    @Autowired
    UniversityRepository universityRepository;

    public List<University> createFakeUniversitys() {

        // locale in english
        Faker faker = new Faker(new Locale("en-GB"));
        Date date = new Date();
        List<University> universitys = new ArrayList<>();

        // ref variable creation UUID
        String uniqueID;

        for (int i = 0; i <6 ; i++ ){

            uniqueID = UUID.randomUUID().toString();
            University university= new University(
                    uniqueID,
                    faker.university().name().toString(),
                    "Traffic and Urbanism",
                    faker.number().numberBetween(1850,1959),
                    new ArrayList<>()
            );
            universitys.add(university);
        }
        return universitys;
    }

    public List<University> populate() {

        List<University> universitys = createFakeUniversitys();
        int qtyUniversitys = universitys.size();

        for (int i = 0; i < qtyUniversitys ; i++ ){
            universityRepository.save(universitys.get(i));
        }
        return universitys;
    }
}

```

#  Output

Checking the data at H2 console:


## Player `1:n` Simulation, Card, Subscription, Payments, Social

`http://localhost:8089/h2-console/`

`SELECT * FROM PLAYER`

`SELECT * FROM CARD`

`SELECT * FROM SIMULATION`

`SELECT * FROM PAYMENT`

`SELECT * FROM SOCIAL`

`SELECT * FROM SUBSCRIPTION`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/362a78d0-7300-46ca-983c-a280b969b0b1)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/93db5033-744d-4f0e-80a8-c25f56cbad0f)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/077560a8-324d-4617-a72f-ed040fcf3234)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/d206f4a4-8a85-4b88-b6b4-cc3d731ddcda)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/6d9c1e10-7dbd-4da4-9093-a95d342087f9)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/a49e1e93-e0fe-4f86-aa5d-c6b9a1a0dafb)

## TrafficTrial `n:m` University

`http://localhost:8089/h2-console/`

`SELECT * FROM TRAFFIC_UNIVERSITY`

`SELECT * FROM TRAFFIC_TRIAL`

`SELECT * FROM TRAFFIC_TRIAL_UNIVERSITY_FKS`


![image](https://github.com/AlbertProfe/simulations/assets/20115148/eab9c400-060a-4616-a9a7-f1d6802c0e0f)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/4f68362b-eff5-4c7f-9f14-4ceb081cff9a)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/09560269-3801-4903-9867-166e18d99493)

## Enrollments `n:1` Player & TrafficTrial

`http://localhost:8089/h2-console/`

`SELECT * FROM ENROLLMENT` 

![image](https://github.com/AlbertProfe/simulations/assets/20115148/a5cad727-e067-459b-ab6f-c67b442ee801)







