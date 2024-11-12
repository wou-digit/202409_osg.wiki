Welcome to the 202409_osg wiki!

## User Module

### User Entity

```java
@Entity
@Table(name = "user")
public class User {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	private String username;
	
	private String email;
	
	private String password;
	
	@ManyToMany
	@JoinTable(
			name = "users_roles",
			joinColumns = @JoinColumn(name = "user_id"),
			inverseJoinColumns = @JoinColumn(name = "role_id")
			)
	private Set<Role> roles = new HashSet<>();

	// Getters and Setters
}
```

### Role Entity

```java
@Entity
@Table(name = "role")
public class Role {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long id;
	
	private String name;

	// Getters and Setters
```

### User Repository

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {

}
```

### Role Repository

```java
@Repository
public interface RoleRepository extends JpaRepository<Role, Long> {

}
```

## Add Spring Security

```xml
<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
			<version>3.3.1</version>
		</dependency>
```

### CustomUserDetails

```java
public class CustomUserDetails implements UserDetails {
	
	private User user;
	
	// Default Constructor
	public CustomUserDetails(User user) {
		this.user = user;
	}

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		Set<Role> roles = user.getRoles();
		List<SimpleGrantedAuthority> authorities = new ArrayList<>();
		
		for(Role role : roles) {
			authorities.add(new SimpleGrantedAuthority(role.getName()));
		}
		
		return authorities;
	}

	@Override
	public String getPassword() {
		return user.getPassword();
	}

	@Override
	public String getUsername() {
		return user.getUsername();
	}
}
```

### UserDetailsServiceImpl

```java
public class UserDetailsServiceImpl implements UserDetailsService {
	
	@Autowired
	private UserRepository userRepository;

	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		User user = userRepository.getUserByUsername(username);
		
		if(user == null) {
			throw new UsernameNotFoundException("User not found.");
		}

		return new CustomUserDetails(user);
	}
}
```

### SecurityConfig

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
	
	@Bean
	public UserDetailsService userDetailsService() {
		return new UserDetailsServiceImpl();
	}
	
	@Bean
	public BCryptPasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
	
	@Bean
	public DaoAuthenticationProvider authenticationProvider() {
		DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
		auth.setUserDetailsService(userDetailsService());
		auth.setPasswordEncoder(passwordEncoder());
		return auth;
	}
	
	@Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		http
			.authorizeHttpRequests(auth -> auth
				.dispatcherTypeMatchers(DispatcherType.FORWARD).permitAll()
				.requestMatchers("/register").permitAll()
				.requestMatchers("register/new").permitAll()
				.requestMatchers("/").permitAll()
				.requestMatchers("/stores/new").hasAnyAuthority("USER", "ADMIN")
				.requestMatchers("/stores/{id}").hasAnyAuthority("USER", "ADMIN")
				.requestMatchers("/stores/{id}/update").hasAnyAuthority("USER", "ADMIN")
				.requestMatchers("/users").hasAuthority("ADMIN")
				.anyRequest().authenticated()
			)
			.formLogin(login -> login
				.loginPage("/signin")
				.loginProcessingUrl("/login")
				.defaultSuccessUrl("/stores")
				.permitAll()
			)
			.logout(logout -> logout
				.invalidateHttpSession(true)
				.logoutSuccessUrl("/")
				.permitAll()
			);
		
		return http.build();
	}
}
```
