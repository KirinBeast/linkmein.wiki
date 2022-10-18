### 1. Generate project with Spring Initializr [start.spring.io](start.spring.io)
Choose the following dependencies:
* Spring Web
* Spring Boot DevTools
* MySQL Driver
* Spring Data JPA

### 2. Downlaod and Install [https://www.eclipse.org/downloads/](https://www.eclipse.org/downloads/), [https://www.apachefriends.org/](https://www.apachefriends.org/)
* Development IDE (Eclipse/Spring Tools)
* Frontend/backend tech pack (XAMPP)

### 3. Prepare project for Eclipse development environment
Unzip the project. Import as existing Maven project into Eclipse development environment.

### 4. Add persistance configuration on application.properties
Create your database accordingly. For example, the database schema here is `linkmein`. Since im using XAMPP, i will create a database scheme named `linkmein` through phpmyadmin page.

Ensure that your username and password for database are correct.

```
spring.datasource.url=jdbc:mysql://localhost:3306/linkedmein
spring.datasource.username=root
spring.datasource.password=admin123
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true

spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```

### 5. Create homepage, store page, and add new store page
First of all, create a directories (`webapp`, `WEB-INF`, `jsp`) in main directory by following this project directory structure.
```
src > main > webapp > WEB-INF > jsp
```
Then copy all your frontend into the `jsp` (`webapp` > `WEB-INF` > `jsp`) directory. Rename your `.html` pages to `.jsp` pages.

### 6. Add JSTL and Custom Tag Library
JSP pages work with JSTL tag library. Add the following lines after `<!doctype html>` but before opening of `<html>` each of `.jsp` page:
```
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
```

### 7. Configure Servlet Dispatcher on main program
Make sure your main program is prepared for SpringBootServletInitializer. Have a look into the code below and setup yours.
```
package abc.abc;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.builder.SpringApplicationBuilder;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;

@SpringBootApplication
public class AbcApplication extends SpringBootServletInitializer {
	
	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(AbcApplication.class);
	}

	public static void main(String[] args) {
		SpringApplication.run(AbcApplication.class, args);
	}
}
```

### 8. Create Controller package and a Controller Class for Routing setup
Create a package for Controller. Then setup a simple controller.
```
package abc.abc.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

import abc.abc.entity.User;
import abc.abc.service.UserService;


@Controller
public class CommonController {
	
	@Autowired
	private UserService userService;
	
	//get homepage
	@GetMapping("/")
	public String getHomepage() {
		return "index";
	}
	
	//get signin page
	@GetMapping("/signin")
	public String getSigninpage() {
		return "signin";
	}
	
	//get signup page
	@GetMapping("/signup")
	public String getSignuppage() {
		return "signup";
	}
	
	//get thank page
	@GetMapping("/thank")
	public String getThankpage() {
		return "thank";
	}
	
	@PostMapping("/process_signup")
	public String registerNewUser(@ModelAttribute("user") User user) {
		userService.saveUser(user);
		
		System.out.println(user.getUsername());
		System.out.println(user.getEmail());
		System.out.println(user.getPassword());
		
		return "thank";
	}


}
```

### 9. Update Dependencies on` pom.xm`l (Tomcat)
```
<dependency>
    		<groupId>org.apache.tomcat.embed</groupId>
    		<artifactId>tomcat-embed-jasper</artifactId>
    		<version>9.0.44</version>
		</dependency>
		<dependency>
    		<groupId>javax.servlet</groupId>
    		<artifactId>jstl</artifactId>
    		<version>1.2</version>
		</dependency>
```

### 10. Run your Application
Simply right-click on your main program, then `Run As` > `2 Java Application`.