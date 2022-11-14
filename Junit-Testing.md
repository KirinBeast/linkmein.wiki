## 1) Tset create new user
```
	@Test
	public void testCreateNewUser() {
		User user = new User();
		user.setUsername("admin");
		user.setEmail("admin@gmail.com");
		user.setPassword("password");
		
		User savedUser = entityManager.persistAndFlush(user); // retrive object using em
		
		assertThat(savedUser.getEmail()).isEqualTo(user.getEmail());
	}
```
![image](https://user-images.githubusercontent.com/106136535/201539446-10b25f82-85e0-40ec-84c7-df824419ec25.png)
![image](https://user-images.githubusercontent.com/106136535/201539755-283a7085-4bd4-441b-a583-3993aca55d6e.png)


## 2) Test find user Email
```
	@Test
	public void testFindUserByEmail() {
		String email = "anna@sireon.com";
		User user = userRepo.findUserByEmail(email);
		
		assertThat(user.getEmail()).isEqualTo(email);
	}
```
![image](https://user-images.githubusercontent.com/106136535/201537281-36ce6cf4-312e-494a-bdde-b441b10efa8c.png)

## 3) Test how many user have register
```
	@Test
	public void testNumberRegisteredUsers() {
		long count = userRepo.count();
		System.err.println("size: " + count);
		assertThat(count).isEqualTo(userRepo.findAll().size());
	}
```
![image](https://user-images.githubusercontent.com/106136535/201539786-27b0d29e-53ed-4433-b602-194a36a690a7.png)

## 4) Test find user Name
```
	@Test
	public void testFindUserByUsername() {
		String username = "alena";
		User user = userRepo.findUserByUsername(username);
		
		assertThat(user.getUsername()).isEqualTo(username);
	}
```
![image](https://user-images.githubusercontent.com/106136535/201538448-9ded2ca5-d206-464b-ad29-16f0628dfa69.png)

## 5) Test delete user id
```
	@Test
	public void testDeleteUserById() {
		User user = userRepo.findUserByUsername("admin");		
		userRepo.deleteById(user.getId()); // delete the user by id
		
		User deletedUser = userRepo.findUserByUsername("admin"); // test retrieve it back
		
		assertThat(deletedUser).isEqualTo(null);
	}
```
![image](https://user-images.githubusercontent.com/106136535/201539602-0536eba8-7458-4e60-9157-136324296d74.png)
![image](https://user-images.githubusercontent.com/106136535/201539648-57d093af-03b4-4844-a5ca-661ccbf6d777.png)

