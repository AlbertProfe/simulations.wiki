# Project structure

![image](https://github.com/AlbertProfe/simulations/assets/20115148/662ceea1-9287-4646-85b7-f1e913de750d)

# Postman to test API Rest


# Code

## Command Line Runner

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

## Rest Controller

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
