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
  - H2 database & **CommandLineRunner** to fill some tables with _fake-data_ (Java Faker)

# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/c19b53e3-967a-45be-b507-db48235807a2)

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

## JPA @ManyToMany

- [Java Persistance](https://en.wikibooks.org/wiki/Java_Persistence)

In Java Persistence API (JPA), **the core of many-to-many relationships revolves around the concept of mapping entities to database tables in a relational database**.

In a [manytomany](https://www.baeldung.com/jpa-many-to-many) relationship, entities from one class can be associated with multiple entities from another class, and vice versa. JPA provides **mechanisms** to represent and manage these relationships effectively.

The core of JPA many-to-many relationships involves defining associations between entities using annotations like `@ManyToMany`. These annotations establish the relationships between entities and allow JPA to generate the necessary database tables and **foreign key** constraints automatically. Additionally, JPA provides ways to manage the association table, allowing for cascading operations, fetching strategies, and specifying join columns.

> [!NOTE]
> In addition to managing many-to-many relationships, Java Persistence API (JPA) serves as an Object-Relational Mapping (ORM) framework, abstracting the complexities of database interactions. It maps Java objects to database tables, providing a seamless way to store, retrieve, and manipulate data using familiar object-oriented programming paradigms.

- Idea: there will be a @ManyToMany relationship between `Player` and `University`

[![](https://mermaid.ink/img/pako:eNqNU01rwzAM_SvGp65rD7uGURhsO21jUHYZuWix2gr8EWylEEr_-9zETdy0hzqHPKQn-eklOsjKKZSFrDSE8Eqw9WBKK-LpIuJbQ4teHPrY6SzX7MluBanrWN2xszhZFrDFLPLnnEawAiqmfZ74oMDPazKNBiZnVyIMOIy0x70jJUCpkTkbYVbzMG39Y-N9PhC3K9GcMeGt3iN1NkIxwtT7mBuVibjTrMojMKoXnvjFZPBNQx0wL0ofInc43p8IvYRM650SBh_aLzB4nVdYg2eDdqqxRfDvrrGqm3hqda91lcTecrhnzC6GunQ1pUr5VEoxXy4jmkeU2VyIylkGOv8eQ8X8oiJzJa84PXIhDXoDpOIGdJaVkncYnZBFhAo30GguZWmPkQoNu3VrK1lsQAdcyKaO42NamiGKitj5z7RWp9dC1mB_nTtzjv93xBnL?type=png)](https://mermaid.live/edit#pako:eNqNU01rwzAM_SvGp65rD7uGURhsO21jUHYZuWix2gr8EWylEEr_-9zETdy0hzqHPKQn-eklOsjKKZSFrDSE8Eqw9WBKK-LpIuJbQ4teHPrY6SzX7MluBanrWN2xszhZFrDFLPLnnEawAiqmfZ74oMDPazKNBiZnVyIMOIy0x70jJUCpkTkbYVbzMG39Y-N9PhC3K9GcMeGt3iN1NkIxwtT7mBuVibjTrMojMKoXnvjFZPBNQx0wL0ofInc43p8IvYRM650SBh_aLzB4nVdYg2eDdqqxRfDvrrGqm3hqda91lcTecrhnzC6GunQ1pUr5VEoxXy4jmkeU2VyIylkGOv8eQ8X8oiJzJa84PXIhDXoDpOIGdJaVkncYnZBFhAo30GguZWmPkQoNu3VrK1lsQAdcyKaO42NamiGKitj5z7RWp9dC1mB_nTtzjv93xBnL)

## JPA @ManyToMany: Player, TrafficTrial & University

This lab will provide the two ways to `n:m` relationship, in this example, there are two **many-to-many** relationships:

- `Player` with `TrafficTrial` via `Enrollments` (using a join table Enrolling)
- `TrafficTrial` with `University`

**Player with TrafficTrial via Enrollments**: This represents a scenario where a player can enroll in multiple traffic trials, and a traffic trial can have multiple players. The `Enrolling` class serves as the join table between `Player` and `TrafficTrial`.

**TrafficTrial with University**: This represents a scenario where a traffic trial can be associated with multiple universities, and a university can have multiple traffic trials.


[![](https://mermaid.ink/img/pako:eNqtVMFugzAM_ZUoJ9a1h13RVGnautM2TWp3mbh4xHSRQoJCqISq_vsCpcRQOvVQeuDh-hn7PZM9T41AHvNUQVm-SNhayBPN_NVG2KeCGi3bH2PNtVg7K_WWSXEeK9psEpfaMdgiifwYoxA0g9TJHf3jTZbucS3zSoGTRi9Z2eMypN3vjBQMhAiZUYCEczcuvdLWKOW7XDI8wanCfV7Uo0Doqh6oROT1V8qUWgSH4smNlHIyx5WCokRK6iyg2vr30w5Co1c2cJznxTcx6qCAOkftzhkCQT0bLWTrB_u_vTa-sZBlMt1YCYo58jA5wiD79lPcfANC1S_t99iW0tVLVvV4qm7IjAIkHFJ6pFEnEmFdKVEo_gE5TtlagHUjsRoJawT7aiot2sUez0zdWg7MnZqbZkcX12Jq-ubW7VfCHxLOZouFRzOPyFcXs9RoB_J0TlxgBDPHhEFP19OIHcdUT5p1cFCSEpsfn_McbQ5S-JO3dTLh7he9QTz2UGAGlXIJT_TBp0LlzLrWKY8zry_OeVV4V7A7rPso-m_T2PfuOG9uc16A_jbmlHP4A2VV3z0?type=png)](https://mermaid.live/edit#pako:eNqtVMFugzAM_ZUoJ9a1h13RVGnautM2TWp3mbh4xHSRQoJCqISq_vsCpcRQOvVQeuDh-hn7PZM9T41AHvNUQVm-SNhayBPN_NVG2KeCGi3bH2PNtVg7K_WWSXEeK9psEpfaMdgiifwYoxA0g9TJHf3jTZbucS3zSoGTRi9Z2eMypN3vjBQMhAiZUYCEczcuvdLWKOW7XDI8wanCfV7Uo0Doqh6oROT1V8qUWgSH4smNlHIyx5WCokRK6iyg2vr30w5Co1c2cJznxTcx6qCAOkftzhkCQT0bLWTrB_u_vTa-sZBlMt1YCYo58jA5wiD79lPcfANC1S_t99iW0tVLVvV4qm7IjAIkHFJ6pFEnEmFdKVEo_gE5TtlagHUjsRoJawT7aiot2sUez0zdWg7MnZqbZkcX12Jq-ubW7VfCHxLOZouFRzOPyFcXs9RoB_J0TlxgBDPHhEFP19OIHcdUT5p1cFCSEpsfn_McbQ5S-JO3dTLh7he9QTz2UGAGlXIJT_TBp0LlzLrWKY8zry_OeVV4V7A7rPso-m_T2PfuOG9uc16A_jbmlHP4A2VV3z0)

## Entities


### `n:m`: `Player` **@OneToMany** `Enrollment` **@ManyToOne** `TrafficTrial`

-  [Model](https://github.com/AlbertProfe/simulations/tree/136b737a5e8ec99e952c50048fd166ee5bbbad0e/src/main/java/com/example/demo/model)

**Player**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/e030ab12-d879-4a5c-8b41-885fb41be7b4)


**Enrollment**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/3f3d896a-72b1-4549-bbbf-0e72eaa98038)

**TrafficTrial**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/06ba1ecb-55a6-48a9-a910-179981c12242)

### `n:m`: `TrafficTrial` **@ManyToMany** `University`

-  [Model](https://github.com/AlbertProfe/simulations/tree/8d3471323d96ee38cde73ad1339afc9b6a2be574/src/main/java/com/example/demo/model)

**TrafficTrial**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/dd245218-9258-43cf-95ed-0084bcbef337)

**University**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/e262d538-8a5b-41df-b418-5569d068956a)

# Repository

- [Repository](https://github.com/AlbertProfe/simulations/tree/136b737a5e8ec99e952c50048fd166ee5bbbad0e/src/main/java/com/example/demo/repository)

# JUnit

- [JUnit 5](https://junit.org/junit5/docs/snapshot/user-guide/)
- [Writing Tests](https://junit.org/junit5/docs/snapshot/user-guide/#writing-tests)

> [!NOTE]
> For Maven, check out the [junit5-jupiter-starter-maven](https://github.com/junit-team/junit5-samples/tree/HEAD/junit5-jupiter-starter-maven) project.

[JUnit ](http://junit.org/junit5/)is **one of the most popular unit-testing frameworks in the Java ecosystem**.

The JUnit 5 version contains a number of nice innovations, with the goal of supporting new features in Java 8 and above, as well as enabling `many different styles of testing.`

## Test `createOneEnrollment()`

```java
	@Test
	void createOneEnrollment() {

		String id1 = UUID.randomUUID().toString();
		Player p1 = new Player();
		p1.setId(id1);

		String id2 = UUID.randomUUID().toString();
		Player p2 = new Player();
		p2.setId(id2);

		String id3 = UUID.randomUUID().toString();
		Player p3 = new Player();
		p3.setId(id3);

		String id4 = UUID.randomUUID().toString();
		Player p4 = new Player();
		p4.setId(id4);

		playerRepository.save(p1);
		playerRepository.save(p2);
		playerRepository.save(p3);
		playerRepository.save(p4);

		assertEquals(id1,
				playerRepository.findById(id1).get().getId());
		assertEquals(id2,
				playerRepository.findById(id2).get().getId());
		assertEquals(id3,
				playerRepository.findById(id3).get().getId());
		assertEquals(id4,
				playerRepository.findById(id4).get().getId());

		String tt_id1 = UUID.randomUUID().toString();
		TrafficTrial tt1 = new TrafficTrial();
		tt1.setId(tt_id1);

		trafficTrialRepository.save(tt1);

		String e_id1 = UUID.randomUUID().toString();
		Enrollment e1 = new Enrollment();
		e1.setId(e_id1);

		tt1.addEnrollment(e1);
		p1.addEnrollment(e1);

		e1.setPlayer(p1);
		e1.setTrafficTrial(tt1);

		enrollmentRepository.save(e1);

		assertEquals(e_id1,
				enrollmentRepository.findById(e_id1).get().getId());

		System.out.println("e1-id: " + enrollmentRepository.findById(e_id1).get().getId());
		System.out.println("p1-id: " + enrollmentRepository.findById(e_id1).get().getPlayer().getId());
		System.out.println("tt1-id: " + enrollmentRepository.findById(e_id1).get().getTrafficTrial().getId());

	}
```
## Test `createOneTrial_University()`

```java
@Test
	void createOneTrial_University() {

		String u_id1 = UUID.randomUUID().toString();
		University u1 = new University();
		u1.setId(u_id1);

		universityRepository.save(u1);

		String tt_id1 = UUID.randomUUID().toString();
		TrafficTrial tt1 = new TrafficTrial();
		tt1.setId(tt_id1);

		trafficTrialRepository.save(tt1);

		u1.addTrafficTrial(tt1);

		universityRepository.save(u1);

		System.out.println("u1-id: " + universityRepository.findById(u_id1).get().getId());
		System.out.println("tt1-id: " + trafficTrialRepository.findById(tt_id1).get().getId());

	}
```


#  Output

**createOneEnrollment**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/e2e07169-9015-43b4-8232-3fdd8522b967)

**createOneTrial_University**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/6fa0d888-ce04-453e-8257-54085e29a150)
