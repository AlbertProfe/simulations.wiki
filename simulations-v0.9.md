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
  - [JUnit Jupiter](https://junit.org/junit5/) to test
  - H2 database & **CommandLineRunner** to fill all tables with _fake-data_ (Java Faker)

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

            //int trafficTrialQtyByPlayer = faker.number().numberBetween(1,5);
            //for (int i = 0; i < trafficTrialQtyByPlayer; i++) {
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

![image](https://github.com/AlbertProfe/simulations/assets/20115148/362a78d0-7300-46ca-983c-a280b969b0b1)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/93db5033-744d-4f0e-80a8-c25f56cbad0f)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/077560a8-324d-4617-a72f-ed040fcf3234)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/d206f4a4-8a85-4b88-b6b4-cc3d731ddcda)


![image](https://github.com/AlbertProfe/simulations/assets/20115148/6d9c1e10-7dbd-4da4-9093-a95d342087f9)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/a49e1e93-e0fe-4f86-aa5d-c6b9a1a0dafb)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/eab9c400-060a-4616-a9a7-f1d6802c0e0f)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/4f68362b-eff5-4c7f-9f14-4ceb081cff9a)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/09560269-3801-4903-9867-166e18d99493)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/a5cad727-e067-459b-ab6f-c67b442ee801)







