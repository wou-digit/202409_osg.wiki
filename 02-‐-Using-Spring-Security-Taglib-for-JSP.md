### Add dependencies in your `pom.xml`

```xml
<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-taglibs</artifactId>
			<version>5.7.5</version>
		</dependency>
```

### Modify your JSP page by adding the `<sec:authorize></sec:authorize>` tags. In this example, we want to allow only `ADMIN` to view and modify the roles. 

```html
<sec:authorize access="hasRole('ADMIN')">
			<div class="form-group">
				<label>Role:</label>
				<input type="checkbox" id="role1" name="role1" value="user">
				<label for="vehicle1">User</label><br>
				<input type="checkbox" id="role2" name="role2" value="admin">
				<label for="vehicle2">Admin</label><br>
			</div>
			</sec:authorize>
```