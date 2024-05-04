# Project overview

  - Add `MongoDB` NoSQL to Spring Boot `simulations`
  - **player** `@Entity` `1:n` **imagePlayer** `@Document` 
  - `MongoDB` dependency
  - `application.properties` configuration: **string connection**
  - MongoRepository and Service
  - H2 local (download install and create a local H2 DB) 
 
# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/027e7d99-ddaa-46bc-9d6d-cec30ac1d1db)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/2809b9dc-e216-458c-bc9c-53dcdb7e1a65)

### Commit with new changes

![image](https://github.com/AlbertProfe/simulations/assets/20115148/84afa42d-7d13-438d-8505-1fe530d6f112)

# H2 DB Local

- [Reference lab](https://albertprofe.dev/springboot/boot-what-create-th-h2.html#h2-db-creation-step-by-step)

1. Download the `H2 database`: Go to the `H2 database` website at [H2 DB](http://www.h2database.com) and download **the latest version of the H2 database for Linux**. You can download either the ZIP or the TAR package.

2. Extract the downloaded file: Open the terminal and navigate to the folder where you downloaded the `H2 database. `Extract the contents of the downloaded file using the following command:

``` {.bash .code-overflow-wrap filename="linux.sh"}
tar -zxvf h2-*.tar.gz
```

3. **Start the H2 database server**: Navigate to the `H2 database` directory and start the `H2 database` server by running the following command:

``` {.bash .code-overflow-wrap filename="linux.sh"}
java -jar h2*.jar
```

``` {.bash .code-overflow-wrap filename="linux.sh"}
cd <download directory>
unzip h2*.zip
cd h2/bin
chmod +x h2.s
```
This will **start** the `H2 database` server and display the **URL** where the `H2 database` can be accessed.

4. Check the `H2 database` console: Open a web browser and enter the URL displayed in the terminal. The H2 database web interface will open in the browser.

5. Create a new database: In the `H2 database` web interface, click on the "Create a new database" button and follow the prompts to create a new database

![image](https://github.com/AlbertProfe/simulations/assets/20115148/1df8c71a-7924-4761-99b6-2619bce29b93)

once the button is clicked the db is created, **remember the data configuration, you will need to configure application.properties**:

![image](https://github.com/AlbertProfe/simulations/assets/20115148/c741bd9b-6789-436b-ab57-db2582d6a4ee)


6. **Connect to the new database**: Once the new database is created, click on the "Connect" button in the `H2 database` web interface and introduce the right parameters.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/68e20b2b-cfea-4d50-85eb-203100e23f80)


``` {.bash .code-overflow-wrap filename="linux.sh"}

Saved Settings: Generic H2 (Server)
Setting Name: Generic H2 (Server)
  
Driver Class: org.h2.Driver
JDBC URL: jdbc:h2:/home/albert/MyProjects/DataBase/db-instances/simulationsdb

User Name: albert
Password: ••••

```

7. Use the `H2 database`: Now you can start using the `H2 database`. You can create tables, insert data, and perform queries using SQL commands. Configure the **application.properties** file.

![image](https://github.com/AlbertProfe/simulations/assets/20115148/8e09c9bc-70ff-4de4-ae50-1f58c945156d)

and after that `spring.jpa.hibernate.ddl-auto=none`

![image](https://github.com/AlbertProfe/simulations/assets/20115148/46a336c3-77f2-4e3a-940b-eb89a2a6b22c)

**because schema db has already created!**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/5640267b-1848-4c92-a722-199f8e63c8ff)

# MongoDB

- [Reference Lab](https://albertprofe.dev/springboot/sblab0-6.html)
- [Spring Boot Data](https://albertprofe.dev/springboot/boot-concepts-data.html)
- [SQL to MongoDB Mapping Chart](https://www.mongodb.com/docs/manual/reference/sql-comparison/)
- [BSON types](https://www.mongodb.com/docs/manual/reference/bson-types/#std-label-bson-types)

## Create DB & Collection

## String Connection

- [String Connection](https://www.mongodb.com/docs/v6.0/reference/connection-string/)
- [String Connection Format](https://www.mongodb.com/docs/manual/reference/connection-string/#srv-connection-format)

**SRV Connection Format**
MongoDB supports a DNS-constructed [seed list](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-seed-list). Using DNS to construct the available servers list allows more flexibility of deployment and the ability to change the servers in rotation without reconfiguring clients.

### Network access

![image](https://github.com/AlbertProfe/simulations/assets/20115148/5b8770a8-d030-489c-afd9-a29d5e50ce55)

### Database Access

![image](https://github.com/AlbertProfe/simulations/assets/20115148/23568987-b793-49a2-b259-b70cd6e24ee5)


![image](https://github.com/AlbertProfe/simulations/assets/20115148/1f1003a2-7e5f-472b-aa01-e7606c2ed32c)


# POM
[pom.xml](https://github.com/AlbertProfe/simulations/blob/4ccf18b38e3ec4ad84db5949add9e340272b480c/pom.xml)

- **dependencies**: mongoDB

```xml
	<dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-data-mongodb</artifactId>
	</dependency>
```

- **application.properties**:
[application.properties](https://github.com/AlbertProfe/simulations/blob/4ccf18b38e3ec4ad84db5949add9e340272b480c/src/main/resources/application.properties)

```js
	
#MongoDB_DATASOURCE
spring.data.mongodb.uri=mongodb+srv://simulationUser:1234@clustertest.138fac.mongodb.net/
spring.data.mongodb.database=simulations
```

![image](https://github.com/AlbertProfe/simulations/assets/20115148/ca5ca6c7-215c-41a2-93a4-1eeacea8e08e)

1. protocol: `mongodb+srv:`
2. user: `simulationUser`
3. password: `1234`
4. cluster: `clustertest`
5. Hash cluster: `138fac`
6. DB: `simulations`


# Model

[![](https://mermaid.ink/img/pako:eNq1VU1v2zAM_SuCTlmWHHZNAwPr0gIF2mKDu8vgC2sxqQBZMmS5gFfkv0_-iEU7ypDDZgMx88RHkXyU_cFzI5BveK6gqnYSDhaKTDN_dQj7rqBByz56rL3WqbNSH5gU51jZeRNcasfggAR5NUYhaAa5k-904VFWbpvKolbgpNEJq0a7Cm6f340UDIQInotgEs6neeg7bY1SPsuE4cmMBR79FqMVCGdR-8ITJgtfZt-sBxEL-0AdFmnfQooNoY-Zpv0nNCrCdvtk9MHsbtmzSX88JgnJi40C3UTQctguttbl8wwFxhZdU07xnalfFfqW_57it43DPtQOHNxEyyKSXTlauUVwKL662XQ5WeCdgrJCSho6RudxlkEQ98oE-hnwJeEsgxKaArU7ZwgE9c1oIbsZZn9Pr8NfLOz3Mn-xEhRz5E-0hIn3v6_iP56an9qffVtJ1ySsPtkSY4GD6yKYgdSQ2LMmDV0irCt7FIK3ZyGmawnWzbrV9rBBsPem1qKb7HnRVK5kom6sbuq9uDgXserbxzBgGf-ScbZcr7219BY5dhuWG-1Anl6u_e9kozk7KDsnX9juMoGI0rt60nIwJzlcuRN9TVJKe_MVL9AWIIX_znUjkHH3hl5ZvvGmwD3UymU800fvCrUzaaNzvtl7YXDF69LLicOncUTRn2pjn4aPZ_tY8RL0L2NOPsc_C6NLpw?type=png)](https://mermaid.live/edit#pako:eNq1VU1v2zAM_SuCTlmWHHZNAwPr0gIF2mKDu8vgC2sxqQBZMmS5gFfkv0_-iEU7ypDDZgMx88RHkXyU_cFzI5BveK6gqnYSDhaKTDN_dQj7rqBByz56rL3WqbNSH5gU51jZeRNcasfggAR5NUYhaAa5k-904VFWbpvKolbgpNEJq0a7Cm6f340UDIQInotgEs6neeg7bY1SPsuE4cmMBR79FqMVCGdR-8ITJgtfZt-sBxEL-0AdFmnfQooNoY-Zpv0nNCrCdvtk9MHsbtmzSX88JgnJi40C3UTQctguttbl8wwFxhZdU07xnalfFfqW_57it43DPtQOHNxEyyKSXTlauUVwKL662XQ5WeCdgrJCSho6RudxlkEQ98oE-hnwJeEsgxKaArU7ZwgE9c1oIbsZZn9Pr8NfLOz3Mn-xEhRz5E-0hIn3v6_iP56an9qffVtJ1ySsPtkSY4GD6yKYgdSQ2LMmDV0irCt7FIK3ZyGmawnWzbrV9rBBsPem1qKb7HnRVK5kom6sbuq9uDgXserbxzBgGf-ScbZcr7219BY5dhuWG-1Anl6u_e9kozk7KDsnX9juMoGI0rt60nIwJzlcuRN9TVJKe_MVL9AWIIX_znUjkHH3hl5ZvvGmwD3UymU800fvCrUzaaNzvtl7YXDF69LLicOncUTRn2pjn4aPZ_tY8RL0L2NOPsc_C6NLpw)

## Entities

-  [Model v1.0.0](https://github.com/AlbertProfe/simulations/tree/4ccf18b38e3ec4ad84db5949add9e340272b480c/src/main/java/com/example/demo/model)
-  [Model v1.0.1]()



### imagePlayer

```java
package com.example.demo.model;
import org.bson.types.Binary;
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
    private String playerId;
    //private String nameImage;
    private String imageName;
    private String type;
    private Double size;
    //private Binary dataImage;
    private Binary imageData;
}
```
### Player

```java

// imports ....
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

    private List<String> imagePlayerIds = new ArrayList<>();

// methods ...

```

## **player** `1:n` **imagePlayer**

![image](https://github.com/AlbertProfe/simulations/assets/20115148/47cad2f5-8f94-4189-8b86-af4d63f8003e)

> [!NOTE]
> To **populate** the db we should modify `RunnerFillingDB`

# Repository

- [Repository](https://github.com/AlbertProfe/simulations/tree/4ccf18b38e3ec4ad84db5949add9e340272b480c/src/main/java/com/example/demo/repository)

```java
package com.example.demo.repository;

import com.example.demo.model.ImagePlayer;
import org.springframework.data.mongodb.repository.MongoRepository;

public interface ImagePlayerRepository  extends MongoRepository<ImagePlayer, String> {

    //WE SHOULD MAKE SOME DERIVATED QUERIES
}
```


# Service

- [Service](https://github.com/AlbertProfe/simulations/tree/4ccf18b38e3ec4ad84db5949add9e340272b480c/src/main/java/com/example/demo/service)

```java
package com.example.demo.service;

import com.example.demo.model.ImagePlayer;
import com.example.demo.repository.ImagePlayerRepository;
import com.github.javafaker.Faker;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.UUID;

@Service
public class ImagePlayerService {

    @Autowired
    ImagePlayerRepository imagePlayerRepository;


    public List<ImagePlayer> findAllImages (){
        return imagePlayerRepository.findAll();
    }

    public Optional<ImagePlayer> findById (String id){
        return imagePlayerRepository.findById(id);
    }

    public ImagePlayer createImagePlayer (ImagePlayer imagePlayer){
        return imagePlayerRepository.save(imagePlayer);
    }

    public void deleteAll (){
        imagePlayerRepository.deleteAll();
    }

    public void deleteById (String id){
        imagePlayerRepository.deleteById(id);
    }

    // to-do: update ImagePlayer

    public List<ImagePlayer> populate (){

        List<ImagePlayer> imagePlayers = new ArrayList<>();

        Faker faker = new Faker();

        for (int i= 0; i < 10; i++){

            ImagePlayer imagePlayer = new ImagePlayer();
            imagePlayer.setId( UUID.randomUUID().toString());
            imagePlayer.setNameImage(faker.funnyName().name());
            imagePlayer.setType("BYTE RAW BASE64");
            imagePlayer.setSize(faker.number().randomDouble(2, 100, 300));

            imagePlayers.add(imagePlayer);
            imagePlayerRepository.save(imagePlayer);


        }

        return imagePlayers;

    }

}

```

# RunningFillingDB

> [!NOTE]
> To **populate** the db we should modify `RunnerFillingDB`

- [RunningFillingDB](https://github.com/AlbertProfe/simulations/blob/4ccf18b38e3ec4ad84db5949add9e340272b480c/src/main/java/com/example/demo/utils/RunnerFillingDB.java)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/950d17f8-9871-43b9-8531-b05734d5dd45)

#  Output

## Create connection and populate mongoDB

### Sprint Boot console

![image](https://github.com/AlbertProfe/simulations/assets/20115148/5402bd2b-0d79-48bb-87e5-510fb5ab9ef9)


### MongoDB console

![image](https://github.com/AlbertProfe/simulations/assets/20115148/85162887-811f-4958-88ec-da13aad719db)

## upload Image from Postman

first at all, we work with local/cloud DB, so with once DBs are populated we don't to populate anymore :

```java
public void run(ApplicationArguments args) throws Exception {

        //populate_H2_DB();
        //testSimulationsMongoDB();
    }

```