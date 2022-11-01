## Update your `User.java` class
```
	public String getResetPasswordToken() {
		return resetPasswordToken;
	}
	public void setResetPasswordToken(String resetPasswordToken) {
		this.resetPasswordToken = resetPasswordToken;
	}
```

## Update your `UserService.java` class
```
public User getUserByEmail(String email) {
		return userRepository.findUserByEmail(email);
	}
	
	// if user exists, generate reset password token
	public void generateResetPasswordToken(String email, String siteURL) 
			throws UnsupportedEncodingException, MessagingException {
		String token = RandomString.make(6); // generate 6 characters of token
		User user = userRepository.findUserByEmail(email);
		user.setResetPasswordToken(token);
		userRepository.save(user);
		
		sendVerificationForgotPassword(user, siteURL);
	}
	
	public void sendVerificationForgotPassword(User user, String siteURL)
			throws UnsupportedEncodingException, MessagingException {
		
		String toAddress = user.getEmail();
	    String fromAddress = "linkedmein.project@gmail.com";
	    String senderName = "LinkedMeIn Team";
	    String subject = "Please verify your forgot password token";
	    String content = "Dear [[name]],<br>"
	            + "Please click the link below to verify your reset password token:<br>"
	            + "<h3><a href=\"[[URL]]\" target=\"_self\">VERIFY</a></h3>"
	            + "Thank you,<br>"
	            + "LinkedMeIn Team.";
	    
	    MimeMessage message = mailSender.createMimeMessage();
	    MimeMessageHelper helper = new MimeMessageHelper(message);
	    
	    helper.setFrom(fromAddress, senderName);
	    helper.setTo(toAddress);
	    helper.setSubject(subject);
	    
	    content = content.replace("[[name]]", user.getUsername());
	    String verifyURL = siteURL + "/verify-reset-password?code=" + user.getResetPasswordToken();
	     
	    content = content.replace("[[URL]]", verifyURL);
	     
	    helper.setText(content, true);
	     
	    mailSender.send(message);
	}
	
	// if user is verified, reset token, allows user to update password
	public User getUserByResetPasswordToken(String code) {
		return userRepository.findUserByResetPasswordToken(code);
	}
	
	
	public void resetPasswordToken(String code) {
		User user = userRepository.findUserByResetPasswordToken(code);
		user.setResetPasswordToken(null);
		userRepository.save(user);
	}
	
	// user update new password
	public void updatePassword(String email, String password) {
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(password);
		
		User user = userRepository.findUserByEmail(email);
		user.setPassword(encodedPassword);
		
		userRepository.save(user);
	}
```

## Update your `Controller.java` class
```
	@GetMapping("/forgot-password")
	public String forgotPasswordPage() {
		// show forgot password page, ask user to 
		// enter verified registered email
		return "forgot-password";
	}
	
	@PostMapping("/forgot-password")
	public String processForgotPassword(Model model, HttpServletRequest request) 
			throws UnsupportedEncodingException, MessagingException {
		
		String email = request.getParameter("email");
		
		if(userService.getUserByEmail(email) != null) {
			
			userService.generateResetPasswordToken(email, getSiteURL(request));
			model.addAttribute("error_success", "We have sent you a reset password link to your email. Please check.");
		} else {
			model.addAttribute("error_warning", "Opss!! user not found!");
		}
		
		return "forgot-password";
	}
	
	@GetMapping("/verify-reset-password")
	public String verifyResetPasswordToken(@Param("code") String code) {
		User user = userService.getUserByResetPasswordToken(code);
		// if user exists, means verified user
	    if (user != null) {
	    	userService.resetPasswordToken(code);
	    	String url = "redirect:reset-password?email=" + user.getEmail();
	        return url;
	    } else {
	        return "redirect:verify-fail";
	    }
	}
	
	@GetMapping("/verify-fail")
	public String verifyFailPage() {
		return "verify_fail";
	}
	
	@GetMapping("/reset-password")
	public String resetPasswordPage(Model model,
			@Param("email") String email) {
		model.addAttribute("email", email);
		return "reset-password";
	}
	
	@PostMapping("/reset-password")
	public String processResetPassword(Model model, HttpServletRequest request) {
		
		String password = request.getParameter("password");
		String cpassword = request.getParameter("cpassword");
		String email = request.getParameter("email");
		
		if(password.equals(cpassword)) { // true, reset password
			System.out.println("email = " + email); // debugging purposes
			userService.updatePassword(email, cpassword);
			
			return "redirect:signin";
			
		} else { // false
			model.addAttribute("error_warning", 
					"hey!! password not match!! Try again.");
			return "reset-password";
		}
		
		
	}
```

## Update your `UserRepository.java` class
```
	@Query("SELECT u FROM User u WHERE u.resetPasswordToken = ?1")
	public User findUserByResetPasswordToken(String token);
```

## Update your `SecurityConfig.java` class
```
        .antMatchers(HttpMethod.GET, "/verify").permitAll()
        .antMatchers(HttpMethod.GET, "/verify-fail").permitAll()
        .antMatchers(HttpMethod.GET, "/forgot-password").permitAll()
        .antMatchers(HttpMethod.POST, "/forgot-password").permitAll()
        .antMatchers(HttpMethod.GET, "/verify-reset-password").permitAll()
        .antMatchers(HttpMethod.GET, "/reset-password").permitAll()
        .antMatchers(HttpMethod.POST, "/reset-password").permitAll()
```

## Create a `forgot-password.jpg` page
```
<!doctype html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <title>Linkmein</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-gH2yIJqKdNHPEq0n4Mqa/HGKIhSkIHeL5AyhkYV8i59U5AR6csBvApHHNl/vI1Bx" crossorigin="anonymous">
    <link rel="stylesheet" href="assets/css/main.css" />
		<link rel="stylesheet" href="assets/css/bootstrap.min.css" />
		<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.5/dist/umd/popper.min.js" integrity="sha384-Xe+8cL9oJa6tN/veChSP7q+mnSPaj5Bcu9mPX5F5xIGE0DVittaqT5lorf0EI7Vk" crossorigin="anonymous"></script>
		<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.min.js" integrity="sha384-ODmDIVzN+pFdexxHEHFBQH3/9/vQ9uori45z4JjnFsRydbmQbmL5t1tQ0culUzyK" crossorigin="anonymous"></script>
  </head>
  <body>
  
    <form class="mt-5" action="/forgot-password" method="post">
    <input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
    
        <div class="card" style="width: 20rem; margin: auto;">
            <div class="card-body text-center">
                <span class="navbar-brand mt-1 h1">Link<span class="text-primary">Me</span>In</span>
                <h4 class="mb-4">Forgot Password</h4>
                <p>Please enter your registered email.<p>
                <div class="form-group mt-2 mb-4">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" name="email" id="email" class="form-control" placeholder="Email" required autofocus>
                </div>
                
                <div class="form-group d-grid gap-2">
                    <button type="submit" class="btn btn-primary w-100"> Send</button>
                    
                    <c:if test="${error_success != null}">
                    <div class="alert alert-success" role="alert">
  						${error_success}
					</div>
					</c:if>
					<c:if test="${error_warning != null}">
                    <div class="alert alert-warning" role="alert">
  						${error_warning}
					</div>
					</c:if>
                </div>
     
                <footer class="mt-5 text-muted">&copy; 2022 Copyright:<a>  By Nelson</a>
                </footer>
            </div>
        </div>
    </form>

    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-A3rJD856KowSb7dwlZdYEkO39Gagi7vIsF0jrRAoQmDKKtQBHUuLZ9AsSv4jD4Xa" crossorigin="anonymous"></script>
  </body>
</html>
```

## Create a `reset-password.jpg` class
```
<!doctype html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <title>Linkmein</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="assets/css/main.css" />
		<link rel="stylesheet" href="assets/css/bootstrap.min.css" />
		<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.5/dist/umd/popper.min.js" integrity="sha384-Xe+8cL9oJa6tN/veChSP7q+mnSPaj5Bcu9mPX5F5xIGE0DVittaqT5lorf0EI7Vk" crossorigin="anonymous"></script>
		<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.min.js" integrity="sha384-ODmDIVzN+pFdexxHEHFBQH3/9/vQ9uori45z4JjnFsRydbmQbmL5t1tQ0culUzyK" crossorigin="anonymous"></script>
  </head>
  <body>
  
    <form class="mt-5" action="/reset-password" method="post">
    <input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
    
        <div class="card" style="width: 20rem; margin: auto;">
            <div class="card-body text-center">
                <span class="navbar-brand mt-1 h1">Link<span class="text-primary">Me</span>In</span>
                <h4 class="mb-4">Reset Password</h4>
                <p modelattribute="email">Your email (${email}) is verified. Please enter your new password.<p>
                <input type="hidden" name="email" value="${email}">
                <div class="form-group mt-2 mb-2">
                    <label for="password" class="visually-hidden">password</label>
                    <input type="password" name="password" id="password" class="form-control" placeholder="password" required autofocus>
                </div>
                <div class="form-group mb-4">
                    <label for="cpassword" class="visually-hidden">confirmed password</label>
                    <input type="password" name="cpassword" id="cpassword" class="form-control" placeholder="confirm password" required autofocus>
                </div>
                
                <div class="form-group d-grid gap-2">
                    <button type="submit" class="btn btn-primary w-100"> Send</button>
                    
                    <c:if test="${error_warning != null}">
                    <div class="alert alert-warning" role="alert">
  						${error_warning}
					</div>
					</c:if>
                </div>
     
                <footer class="mt-5 text-muted">&copy; 2022 Copyright:<a>  By Nelson</a>
                </footer>
            </div>
        </div>
    </form>

  </body>
</html>
```

## Run your app
Here is a video link ，with a short video to demo.
![hihi](https://user-images.githubusercontent.com/106136535/199257167-99a8789e-31f6-4537-95ce-68ffd81f2b58.gif)
