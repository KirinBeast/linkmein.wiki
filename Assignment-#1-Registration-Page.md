### 1. Create an Entity class named `User.java`
Create an entity class named User.java and put in under new package named com.example.linkedmein.entity. This is just a simple user object for now, but later we will further expand.
```
package abc.abc.entity;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "user")
public class User {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String username;
	private String email;
	private String password;
	private String firstname;
	private String lastname;
	private String company;
	private String city;
	private String country;
	public Integer getId() {
		return id;
	}
	public void setId(Integer id) {
		this.id = id;
	}
	public String getUsername() {
		return username;
	}
	public void setUsername(String username) {
		this.username = username;
	}
	public String getEmail() {
		return email;
	}
	public void setEmail(String email) {
		this.email = email;
	}
	public String getPassword() {
		return password;
	}
	public void setPassword(String password) {
		this.password = password;
	}
	public String getFirstname() {
		return firstname;
	}
	public void setFirstname(String firstname) {
		this.firstname = firstname;
	}
	public String getLastname() {
		return lastname;
	}
	public void setLastname(String lastname) {
		this.lastname = lastname;
	}
	public String getCompany() {
		return company;
	}
	public void setCompany(String company) {
		this.company = company;
	}
	public String getCity() {
		return city;
	}
	public void setCity(String city) {
		this.city = city;
	}
	public String getCountry() {
		return country;
	}
	public void setCountry(String country) {
		this.country = country;
	}

	
}
```

### 2. Create a table for `XAMPP`
```
CREATE TABLE `user` (
  `id` int(11) NOT NULL,
  `username` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `password` varchar(64) NOT NULL,
  `firstname` varchar(255) DEFAULT NULL,
  `lastname` varchar(255) DEFAULT NULL,
  `company` varchar(255) DEFAULT NULL,
  `city` varchar(100) DEFAULT NULL,
  `country` varchar(100) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 3. Create a Repository class named `UserRepository.java` under the package
```
package abc.abc.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.stereotype.Repository;

import abc.abc.entity.User;

@Repository
public interface UserRepository extends JpaRepository<User, Integer>{
	@Query("SELECT u FROM User u where u.email = :email")
	public User findUserByEmail(String email);

}
```

### 4. Create a Service class named `UserService`  under the package
```
package abc.abc.service;

import javax.transaction.Transactional;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import abc.abc.entity.User;
import abc.abc.repository.UserRepository;

@Service
@Transactional
public class UserService {
	
	@Autowired
	private UserRepository userRepostory;
	
	public void saveUser(User user) {
		userRepostory.save(user);
	}

}
```

### 5. Create your registration page (`signup.jsp`)
```
 <form class="mb-4" action="/process_signup" method="post" modelattribute="user">
              <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
            
                <h1 class="mb-4">Sign up</h1>
                <div class="form-group mt-2">
                    <label for="username" class="visually-hidden">Username</label>
                    <input type="text" name="username" id="username" class="form-control" placeholder="Username" required autofocus>
                </div>
                <div class="form-group mt-2">
                    <label for="email" class="visually-hidden">Email</label>
                    <input type="email" name="email" id="email" class="form-control" placeholder="Email" required>
                </div>
                <div class="form-group mt-2 mb-5">
                    <label for="password" class="visually-hidden">Password</label>
                    <input type="password" name="password" id="password" class="form-control" placeholder="Password">
                </div>
                <div class="form-group d-grid gap-2">
                    <button class="btn btn-success w-100">Sign Up With Email</button>
                </div>
                <footer class="mt-5 text-muted">&copy; 2022 Copyright:<a>  By Nelson</a>
                </footer>
            </form>
```

### 6. Update your `Controller` class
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

### 7. Run your App
Run your application. Try to perform signup (register) for a new user to create an account. If successful, you should be able to see new user created, and reflected on your database.

https://user-images.githubusercontent.com/106136535/197328510-3779892a-b13e-4765-8be0-52027fb7fe97.mp4

