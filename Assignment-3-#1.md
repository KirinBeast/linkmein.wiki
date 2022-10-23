# Retrieve User Profile Information in List (Bootstrap Table)

## Modify your dashboard page (JSP)
lets modify our dashboard page and work with simple Bootstrap table. Here we have our simple table:
```
    <div class="card mt-5" style="width: 70rem; margin: auto;">
      <style>
        table {
          font-family: arial, sans-serif;
          border-collapse: collapse;
          width: 100%;
        }
        
        td, th {
          border: 1px solid #dddddd;
          text-align: left;
          padding: 8px;
        }
        
        tr:nth-child(even) {
          background-color: #dddddd;
        }
      </style>
        
      <table class="table card-body text-center">
        <thead>
          <tr>
            <th scope="col">#</th>
            <th scope="col">Username</th>
            <th scope="col">Email</th>
            <th scope="col">Password</th>
          </tr>
        </thead>
        <tbody>
          <c:if test="${not empty users}">
          <c:forEach var="user" items="${users}">
          <tr>
            <th scope="row">${user.id}</th>
            <td>${user.username}</td>
            <td>${user.email}</td>
            <td>${user.password}</td>
          </tr>
          </c:forEach>
          </c:if>
        </tbody>
      </table>
    </div>
```

## Update your UserService class to Retrieve User Profile Information
Create a new method named `retrieveAllUserProfile()` to return user's information in your `UserService` class.
```
@Service
@Transactional
public class UserService {
	
	@Autowired
	private UserRepository userRepository;
	
	public void saveUser(User user) {
		userRepository.save(user);
	}
	
	public void registerNewUser(User user) {
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(user.getPassword());
		user.setPassword(encodedPassword);
		
		userRepository.save(user);
	}
	
        // return all user's information, but hey, we may want to retrieve all except password right?! think about it!
	public List<User> retrieveAllUserProfile() {
		return userRepository.findAll();
	}

}
```

## Update your Controller to retrieve User Information
Write a method to use `userService class` function (`retrieveAllUserProfile()`) to return user's information.
```
@GetMapping("/dashboard")
	public String getDashboardpage(Model model) {
		List<User> users = userService.retrieveAllUserProfile();
		model.addAttribute("users", users);
		
		return "dashboard";
	}
```
## Run your App
Here is a video link ，with a short video to demo.

https://user-images.githubusercontent.com/106136535/197375855-084f3237-2212-4042-9fc1-34bb16afca09.mp4

