# Project Overview

In this lab we are going to:

- Focus on project with H2 JPA and Postman
- Test it with API Rest
- Work on @Entity



# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/662ceea1-9287-4646-85b7-f1e913de750d)

# Postman to test API Rest

Postman is an [API platform](https://www.postman.com/api-platform/) for building and using APIs. Postman simplifies each step of the API lifecycle and streamlines collaboration so you can create better APIs—faster.

[What is Postman?](https://www.postman.com/product/what-is-postman/)


# Code

## Command Line Runner

**CommandLineRunner** is an interface that has **`run()` method**. It is used **to execute some code just after the Spring Boot application has started**.

The `main` application should implement this `interface` and override its `run` method. In this run method, we write code like initializing our database with some value or any other logic which should be executed **just after the app starts**.

```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class RunnerFillingDB implements ApplicationRunner {
    @Autowired
    SimulationService simulationService;
    @Override
    public void run(ApplicationArguments args) throws Exception {

        simulationService.populate();


    }
}
```

## Rest Controller (delete)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/0736f727-f04c-4881-a616-d7579b52990f)


```java
    package com.example.demo;

    import org.springframework.beans.factory.annotation.Autowired;
    import org.springframework.web.bind.annotation.*;
    import java.util.Optional;
 
    @RestController
    @RequestMapping("/api/v1/simulation/")
    public class SimulationRestController {
    
    @Autowired
    SimulationRepository simulationRepository;


    @DeleteMapping
    public String deleteSimulation(@RequestParam String id) {

        //System.out.println("id:" + id);
        Optional<Simulation> simulationFound = simulationRepository.findById(id);

        //System.out.println("simulationFound:" + simulationFound);

        if (simulationFound.isPresent()){
            simulationRepository.deleteById(id);
            String response = "simulation deleted: " + id;
            return response;
        } else return "id not found";

    }
}

```

# Output




![image](https://github.com/AlbertProfe/simulations/assets/20115148/8f6e55a1-c42b-4ea5-b6d2-b5319d2dc99c)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/e8b79552-8049-4c02-9cb7-c32de93e402e)

![image](https://github.com/AlbertProfe/simulations/assets/20115148/be93f44e-9e8c-4281-aa6b-555d4bd73a92)
