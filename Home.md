Welcome to the simulations wiki!

# Abstract


The integration of Spring Boot backend with React frontend and H2 database via JPA repository forms a cohesive and efficient web application framework.

```mermaid
flowchart LR
 subgraph Front-end SPA WEB
    ReactWeb <-- axios --> APIREST
end
subgraph Back-end Java EE
APIREST <-- {enpoint} --> API-REST
    API-REST <-- @RestController --> SpringBootServer

    SpringBootServer <-- JPA --> Database((H2 Database))
end
    style ReactWeb stroke:#333,stroke-width:1px;
    style APIREST fill:#61dbfb,stroke:#333,stroke-width:1px;
    style API-REST fill:#61dbfb,stroke:#333,stroke-width:1px;
    style SpringBootServer stroke:#333,stroke-width:1px;
    style Database fill:#ffffff,stroke:#000000,stroke-width:1px;
```

# Code iterations


| Project Version | Commit |  Code Version | Commit |
| -- | -- | -- | -- |
| [project v0.1](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.1) | create Spring Boot project, @Controller, @RestController and a *fake array* of `simulation` objects at @Service |   [GitHub code v0.1](https://github.com/AlbertProfe/simulations/tree/aa6160619d70a162ffc846c9c97d1cf3fac70ec8)   |  [aa6160](https://github.com/AlbertProfe/simulations/commit/aa6160619d70a162ffc846c9c97d1cf3fac70ec8) |
| [project v0.2](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.2) | @Controller with `populate `method & **H2 db memo** | [GitHub code v0.2](https://github.com/AlbertProfe/simulations/tree/9a2f6cd55a250bac4170a746bfef365080d01140)    | [9a2f6cd](https://github.com/AlbertProfe/simulations/commit/9a2f6cd55a250bac4170a746bfef365080d01140)  |
| [project v0.3](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.3)   | CRUD operations API Rest (**read/delete**) & Postman | [GitHub code v0.3](https://github.com/AlbertProfe/simulations/tree/726baf0dcbb1a8f1a28a88e6f3d56ab9f882c3bf)  | [726baf](https://github.com/AlbertProfe/simulations/commit/726baf0dcbb1a8f1a28a88e6f3d56ab9f882c3bf) |
| [project v0.4](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.4)  | All CRUD operations API Rest `simulation` with `@OneToMany` bidirectional `player`-`user` & **Domains-packages**  |    |  |
|  | `simulation` has a `String` `player`, **it is not an object**. So,`player` **is not assigned** to `simulation` on DB  | [GitHub code v0.4.0](https://github.com/AlbertProfe/simulations/tree/18db309ef916d00adb0fae97e9c1c4aff51d6d2e)   | [18db309](https://github.com/AlbertProfe/simulations/commit/18db309ef916d00adb0fae97e9c1c4aff51d6d2e) |
|  | `player` **assigned** properly to `simulation` on DB  |  [GitHub code v0.4.0](https://github.com/AlbertProfe/simulations/tree/1ef8b6d93ac1bcac88fa0f001fb9390aa30b632c) | [1ef8b6d](https://github.com/AlbertProfe/simulations/commit/1ef8b6d93ac1bcac88fa0f001fb9390aa30b632c) |
|  | classs `player`: `simulations` list @OneToMany(mappedBy = "**player**", cascade = CascadeType.ALL)   |  [GitHub code v0.4.1](https://github.com/AlbertProfe/simulations/tree/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f) | [db3334f](https://github.com/AlbertProfe/simulations/commit/db3334ffe0c7fd0d2c61da9ead5f7b7e46e0fc1f) |
| [project v0.5](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.5)   | adding **pull-request** `subscription` domain| [GitHub code v0.5](https://github.com/AlbertProfe/simulations/tree/ad9ed6550d69746d4039a66c3f918123dfbbd93a)  | [ad9ed65](https://github.com/AlbertProfe/simulations/commit/ad9ed6550d69746d4039a66c3f918123dfbbd93a) |
| [project v0.6](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.6)   | adding **pull-request** `payment/card` domain and solve **merge-conflicts** | [GitHub code v0.6](https://github.com/AlbertProfe/simulations/tree/780867daec7a4bdffc709f991795bc8c7c824529)  | [780867d](https://github.com/AlbertProfe/simulations/commit/780867daec7a4bdffc709f991795bc8c7c824529) |
| [project v0.7](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.7)   | adding **pull-request** `social` domain and solve **merge-conflicts** | [GitHub code v0.7](https://github.com/AlbertProfe/simulations/tree/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9)  | [f1812d4e](https://github.com/AlbertProfe/simulations/commit/f1812d4effd914e49eea29a2bb64a8e3b3e38ff9) |
| [project v0.8](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.8)   | `n:m`: `Player`, `University`, `Enrollment`,  `TrafficTrial` with **JUnit** |   |  |
|   | `n:m`: `Player` <1:n> `Enrollment` <n:1> `TrafficTrial`, basic **Unitary Test** `createOneEnrollment`  | [GitHub code v0.8.1](https://github.com/AlbertProfe/simulations/tree/136b737a5e8ec99e952c50048fd166ee5bbbad0e)  | [136b73](https://github.com/AlbertProfe/simulations/commit/136b737a5e8ec99e952c50048fd166ee5bbbad0e) |
|   | `n:m`:  `TrafficTrial` <n:m> `University`, basic **Unitary Test** `createOneTrial_University`  | [GitHub code v0.8.2](https://github.com/AlbertProfe/simulations/tree/8d3471323d96ee38cde73ad1339afc9b6a2be574)  | [8d3471](https://github.com/AlbertProfe/simulations/commit/8d3471323d96ee38cde73ad1339afc9b6a2be574) |
| [project v0.9](https://github.com/AlbertProfe/simulations/wiki/simulations-v0.9)   | Populate whole DB-H2 tables: `Enrollment`, `TrafficTrial`, `University` | [GitHub code v0.9](https://github.com/AlbertProfe/simulations/tree/9791b4105e0325d2ab7d4020f96d37c01f173ea1)  | [9791b41](https://github.com/AlbertProfe/simulations/commit/9791b4105e0325d2ab7d4020f96d37c01f173ea1) |
| [project v1.0](https://github.com/AlbertProfe/simulations/wiki/simulations-v1.0)   | Add `mongoDB`, `player` `1:n` `imagePlayer`    |   |
|    | Add `mongoDB` dependency, configure `application.properties`, `imagePlayer` & test it with **ApplicationRunner**  | [GitHub code v1.0.0](https://github.com/AlbertProfe/simulations/tree/4ccf18b38e3ec4ad84db5949add9e340272b480c)  | [4ccf18](https://github.com/AlbertProfe/simulations/commit/4ccf18b38e3ec4ad84db5949add9e340272b480c) |
|    |  `player` **@Entity** `1:n` `imagePlayer` **@Document**: `uploadImage`, `getImage` & **H2-DB local** (download, install, create, connect) | [GitHub code v1.0.1](https://github.com/AlbertProfe/simulations/tree/21e01f839e186259dd799e884757c8698cd82f3e)  | [21e01f](https://github.com/AlbertProfe/simulations/commit/21e01f839e186259dd799e884757c8698cd82f3e) |
|    |  `player` **@Entity** `1:n` `imagePlayer` **@Document**: `getImageData` & **polish/refactor** code | [GitHub code v1.0.2]()  | [???]() |
|   [project v1.1](https://github.com/AlbertProfe/simulations/wiki/simulations-v1.1) |  queries `JPQL`  | [GitHub code v1.1]()  | [???]() |

# How to exectute

First at all, clone: 

```terminal
git clone AlbertProfe/simulations
```

Then, install all dependencies, you do not need to do anything, Maven will do it for you. but just in case:

```terminal
mvn run:demo
```
To test the app just work with **H2 on memory**, so, in `application.properites` 

```terminal
#H2 DATASOURCE local
#spring.datasource.url=jdbc:h2:/home/albert/MyProjects/DataBase/db-instances/simulationsdb
#spring.datasource.username=albert
#spring.datasource.password=1234

#H2 DATASOURCE memory
spring.datasource.url=jdbc:h2:mem:0f74afd0-eefb-4b37-af9f-64249cb2ffa2
spring.datasource.username=sa
spring.datasource.password=
```
and define your own **MongoDB** `string connection`:

```terminal
#MongoDB-DATASOURCE
# IT IS FAKE DATA
spring.data.mongodb.uri=mongodb+srv://simulationUser:12345678@clustertest.xxxxxx.mongodb.net/
spring.data.mongodb.database=simulations
```

# Summary

> [!NOTE]
> This project is a Spring Boot application created using Maven, with dependencies including:
> - Lombok, Java Faker, JUnit
> - Web, API Rest
> - H2, JPA, MongoDB
> - and Thymeleaf.
>
> It features a basic project structure and utilizes Spring Boot 3.2.3 and Thymeleaf 3.1.2 for API REST functionalities. 

The project includes:

-  a `simulation` class,
- application configuration files like `application.properties`, 
- **controllers/services** for handling simulations,
- templates are provided for web rendering and
- screenshots demonstrate both web and **API REST endpoints.**

This **Spring Boot application** serves as the server backend for a **React web application**. It establishes a communication channel between the frontend and backend, allowing the React web application to interact with the database and perform various operations. The backend utilizes **JPA (Java Persistence API)** repository for seamless interaction with the **H2 database**.


> This architecture creates a robust and scalable web application ecosystem, where changes in the frontend can be seamlessly accommodated by the backend, thanks to the **decoupled** nature of the frontend and backend components.

Additionally, using JPA repository simplifies database operations, abstracting away low-level details and providing a more intuitive interface for interacting with the database.


# API Rest

[API Rest documentation](https://documenter.getpostman.com/view/7473960/2sA2xnwV4w)

A [REST](https://blog.bytebytego.com/p/why-is-restful-api-so-popular) API (also known as RESTful API) is an application programming interface (API or web API) that conforms to the constraints of REST architectural style and allows for interaction with RESTful web services. REST stands for representational state transfer and was created by computer scientist Roy Fielding.

![326690222-24e2fda5-781e-4db8-b7ad-e554021ca921](https://github.com/AlbertProfe/simulations/assets/20115148/81c8aead-0080-46a4-a6bb-6f95ffa0bb18)



# H2 database

- [H2 db](https://www.h2database.com/html/main.html)
- [H2 commands dialect](https://www.h2database.com/html/commands.html)
- [H2 tutorial](https://www.h2database.com/html/tutorial.html)

H2, the Java SQL database. The main features of H2 are:

- Very fast, open source, **JDBC API**
- Embedded and server modes; **in-memory databases**
- **Browser based** Console application
- **Small footprint**: around 2.5 MB jar file size

**H2 Database** is an open-source relational database management system (RDBMS) written in Java. It is designed to be fast, lightweight, and embeddable, making it suitable for development, testing, and small to medium-sized applications. H2 Database supports standard SQL syntax and provides features such as transactions, triggers, stored procedures, and more.

One of the notable features of H2 Database is its ability to run in embedded mode, where it can be embedded within Java applications, allowing developers to create self-contained applications with an embedded database. Additionally, H2 Database supports in-memory databases, which are stored entirely in RAM, providing extremely fast read and write operations, albeit with data being volatile and not persisted beyond the lifetime of the application.

**H2 Database is popular among developers for its simplicity, performance, and ease of integration, making it a preferred choice for projects requiring an embedded or lightweight database solution.**

# MongoDB

**Deploy MongoDB**: Create a cluster in the MongoDB Atlas UI or the Atlas CLI quickly and easily. To learn more, see [Create a Cluster](https://www.mongodb.com/docs/atlas/tutorial/create-new-cluster/) in the MongoDB Atlas documentation and [Get Started with Atlas](https://www.mongodb.com/docs/atlas/cli/stable/atlas-cli-getting-started/) in the Atlas CLI documentation. 

> For self-hosted deployments, see [Replication](https://www.mongodb.com/docs/manual/replication/#std-label-replication) in the MongoDB manual to create a replica set.


**Connect to your deployment**: Access deployments in the MongoDB [Atlas](https://www.mongodb.com/docs/manual/introduction/) UI or connect with [drivers](https://www.mongodb.com/docs/drivers/) or the [MongoDB Shell (mongosh)](https://www.mongodb.com/docs/mongodb-shell/) in the MongoDB manual.

> To learn more, see [Find Your Connection String](https://www.mongodb.com/docs/manual/reference/connection-string/#std-label-find-connection-string) in the MongoDB manual.


**Insert, query, update, or delete documents**: Perform CRUD operations in the MongoDB Atlas UI or by using the MongoDB Query API - with or without transactions.

> To learn more, see [Create, View, Update, and Delete Documents](https://www.mongodb.com/docs/atlas/atlas-ui/documents/) in the MongoDB Atlas documentation and [MongoDB CRUD Operations](https://www.mongodb.com/docs/manual/crud/#std-label-crud) in the MongoDB manual.

**Model your data**: Design your data schema to support frequent access patterns. You can update or enforce your schema at any point.

> To learn more, see [Data Modeling Introduction](https://www.mongodb.com/docs/manual/data-modeling/#std-label-manual-data-modeling-intro) in the MongoDB manual.

## Document Database

> [!note]
> A record in MongoDB is a document, which is a data structure composed of field and value pairs. MongoDB documents are similar to JSON objects. The values of fields may include other documents, arrays, and arrays of documents.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/48583f4f-ec51-40b0-ac21-e7834c52ba05)

The advantages of using documents are:

- Documents correspond to native data types in many programming languages.
- Embedded documents and arrays reduce need for expensive joins.
- Dynamic schema supports fluent polymorphism.