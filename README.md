# Exp_2_Simple-Spring-Boot-MVC-Application

## AIM:
To develop a Simple Spring Boot MVC (Model-View-Controller) Application that uses a Controller to handle HTTP requests, a Model to pass data, and a View (Thymeleaf) to render dynamic HTML pages.

## ALGORITHM:
1. Create a New Spring Boot Project:</br>
Use Spring Initializr</br>
2. Add dependencies:</br>
* Spring Web</br>
* Thymeleaf</br>
3. Set Up Project Structure:</br>
* Create the main class annotated with @SpringBootApplication</br>
* Create a Controller class using @Controller</br>
* Add HTML templates under src/main/resources/templates</br>
4. Create a Controller:</br>
* Define a method to handle HTTP GET requests using @GetMapping</br>
* Return a view name (HTML page name) from the controller</br>
* Pass data to the view using Model object</br>
5. Create a Model (Optional):</br>
Define a simple POJO class if you need to pass structured data to the view</br>
6. Create View Pages (HTML using Thymeleaf):</br>
* Create an HTML file inside the templates folder</br>
* Use Thymeleaf syntax (e.g., ${name}) to render dynamic content</br>
7. Run the Application:</br>
Run the Spring Boot application from your IDE or command line</br>
8. Access the Application:</br>
Open a browser and navigate to http://localhost:8080/</br>


## PROGRAM:

spring-mvc-demo/</br>
├── src/</br>
│   └── main/</br>
│       ├── java/</br>
│       │   └── com.example.mvc/</br>
│       │       ├── MvcApplication.java</br>
│       │       └── HomeController.java</br>
│       └── resources/</br>
│           ├── templates/</br>
│           │   └── index.html</br>
│           └── application.properties</br>
├── pom.xml</br>


### pom.xml :

```
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>spring-mvc-demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <name>Spring MVC Demo</name>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.2</version>
    </parent>

    <dependencies>
        <!-- Spring Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Thymeleaf for View Rendering -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>
    </dependencies>
</project>
```

### MvcApplication.java (Main Class):

```
package com.example.experiment2;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MvcApplication {
    public static void main(String[] args) {
        SpringApplication.run(Experiment2.class, args);
    }
}
```

### HomeController.java (Controller):

```
package com.example.mvc;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {

    @GetMapping("/")
    public String homePage(Model model) {
        model.addAttribute("message", "Welcome to Spring Boot MVC! This is the first Spring MVC Project");
        return "index";  // refers to index.html in templates folder
    }
}
```


### index.html (View – inside src/main/resources/templates/):

```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>Spring MVC</title>
</head>
<body>
    <h1 th:text="${message}">Default Message</h1>
</body>
</html>
```

### application.properties:
server.port=8081

### Output:

<img width="1916" height="1022" alt="Screenshot 2026-11-19 135849" src="https://github.com/user-attachments/assets/272b9fdc-0ac0-42b9-b76a-532a9bf417ee" />

### Result:
Thus, The program to develop a Simple Spring Boot MVC (Model-View-Controller) Application that uses a Controller to handle HTTP requests, a Model to pass data, and a View (Thymeleaf) to render dynamic HTML pages is executed successfully.


