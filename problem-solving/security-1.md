## spring security Authentication purpose an use
What is Spring Security Authentication?

Authentication is the process of verifying who the user is.

When a user sends a request to your Spring Boot application, Spring Security checks the user's credentials (username/password, JWT token, OAuth token, etc.) and determines whether the user is a valid, authenticated user.

Authentication answers:

"Who are you?"

Authentication vs Authorization
Concept	Question Answered	Example
Authentication	Who are you?	Verify username/password
Authorization	What are you allowed to do?	Check if user has ADMIN role

Example:

Username: arvind
Password: secret123

Spring Security validates credentials.
User becomes authenticated.
Spring Security stores user information in the Security Context.
Authorization rules are checked.
Purpose of Authentication
1. Identify the User
@GetMapping("/profile")
public UserProfile getProfile(
        @AuthenticationPrincipal UserDetails user) {
    
    String username = user.getUsername();
    ...
}


Spring Security knows which user made the request.

2. Secure APIs

Without authentication:

Anyone can call:
/transferMoney
/deleteUser
/updateSalary


With authentication:

Only authenticated users can access these APIs.

3. Audit and Logging

Know who performed an action.

Authentication auth =
    SecurityContextHolder.getContext().getAuthentication();

String user = auth.getName();

logger.info("Request submitted by {}", user);


Output:

Request submitted by arvind

4. Authorization Decisions

Authentication provides user identity and roles.

ROLE_ADMIN
ROLE_USER
ROLE_MANAGER


Then Spring Security can enforce:

@PreAuthorize("hasRole('ADMIN')")
public void deleteEmployee() {
}


Only authenticated users with ADMIN role can execute it.

Common Authentication Mechanisms
1. Username + Password
User -> username/password
Spring Security -> validate
Database -> verify


Most common for web applications.

2. JWT Authentication

Popular for Angular + Spring Boot applications.

Angular Login
      |
      v
Spring Boot
      |
      v
JWT Token Generated
      |
      v
Angular stores token
      |
      v
Token sent in every API call


Header:

Authorization: Bearer eyJhbGci...


Spring Security authenticates the user from the JWT.

3. OAuth2 / OpenID Connect

Examples:

Microsoft Entra ID (Azure AD)
Google
Okta
Keycloak

User logs in through Identity Provider (IdP).

Authentication Object

After successful authentication:

Authentication authentication =
        SecurityContextHolder
            .getContext()
            .getAuthentication();


Contains:

authentication.getName();         // username

authentication.getAuthorities();  // roles

authentication.isAuthenticated(); // true

@AuthenticationPrincipal

A cleaner way to access the authenticated user.

@GetMapping("/me")
public UserInfo getCurrentUser(
    @AuthenticationPrincipal UserDetails user) {

    return service.getUser(user.getUsername());
}


Instead of:

Authentication auth =
    SecurityContextHolder
        .getContext()
        .getAuthentication();

Angular + Spring Boot Example

Angular sends JWT:

GET /api/orders

Authorization: Bearer abc123xyz


Spring Security:

Reads token
Validates signature
Extracts user information
Creates Authentication object
Stores it in SecurityContext

Controller:

@GetMapping("/orders")
public List<Order> getOrders(
        Authentication authentication) {

    String userId = authentication.getName();

    return orderService.getOrders(userId);
}


No need for Angular to send userId separately because Spring Security already knows who the user is from the authenticated token.

In Your Context

Since you've recently asked about sending userId from Angular to Spring Boot, the recommended enterprise approach is:

Angular Login
    ↓
JWT / Entra ID Token
    ↓
Spring Security Authentication
    ↓
Get user information from Authentication
    ↓
Do NOT trust a userId passed in the request body


Instead of:

{
   "userId": "12345"
}


use:

Authentication auth


or

@AuthenticationPrincipal


to obtain the authenticated user securely. This prevents a client from impersonating another user by changing the userId value in the request.

## AuthenticationPrincipal is part of srping security?
@AuthenticationPrincipal and HttpServletRequest are often getting information from the same underlying authentication, but they do it at different abstraction levels.

How Spring Security stores the user

After successful authentication:

Authentication Filter
       ↓
Authentication Object
       ↓
SecurityContext
       ↓
HttpServletRequest UserPrincipal


Spring Security integrates with the Servlet API and exposes the authenticated user through HttpServletRequest.

Using HttpServletRequest
@GetMapping("/user")
public String getUser(HttpServletRequest request) {

    Principal principal = request.getUserPrincipal();

    return principal.getName();
}


or

String username = request.getRemoteUser();

Advantages
Standard Servlet API
Works in any Servlet container
No dependency on Spring Security annotations
Limitations

You typically only get a generic Principal:

Principal principal = request.getUserPrincipal();


To access more details, you usually need to cast:

Authentication auth =
    (Authentication) request.getUserPrincipal();

UserDetails user =
    (UserDetails) auth.getPrincipal();

Using @AuthenticationPrincipal
@GetMapping("/user")
public String getUser(
        @AuthenticationPrincipal UserDetails user) {

    return user.getUsername();
}


Spring Security automatically does:

Authentication auth =
    SecurityContextHolder.getContext()
                         .getAuthentication();

Object principal = auth.getPrincipal();


and injects it directly into the method parameter.

Side-by-Side Comparison
HttpServletRequest
@GetMapping("/me")
public String me(HttpServletRequest request) {

    Authentication auth =
        (Authentication) request.getUserPrincipal();

    CustomUser user =
        (CustomUser) auth.getPrincipal();

    return user.getEmployeeId();
}

@AuthenticationPrincipal
@GetMapping("/me")
public String me(
    @AuthenticationPrincipal CustomUser user) {

    return user.getEmployeeId();
}


Same result, less code.

JWT Example

Suppose Spring Security creates:

JwtAuthenticationToken

HttpServletRequest
@GetMapping("/me")
public String me(HttpServletRequest request) {

    JwtAuthenticationToken token =
        (JwtAuthenticationToken)
            request.getUserPrincipal();

    return token.getName();
}

@AuthenticationPrincipal
@GetMapping("/me")
public String me(
        @AuthenticationPrincipal Jwt jwt) {

    return jwt.getSubject();
}


Much cleaner.

If You're Coming from Jakarta EE

In traditional Servlet/Jakarta EE applications, you'd commonly use:

request.getUserPrincipal()


or

request.isUserInRole("ADMIN")


In Spring Security, the equivalent modern approaches are:

Authentication authentication

@AuthenticationPrincipal

SecurityContextHolder

Which should you use?

For a Spring Boot application:

@AuthenticationPrincipal → Best when you need user details in a controller.
Authentication parameter → Best when you need username, roles, authorities.
SecurityContextHolder → Best inside service classes where controller parameters are unavailable.
HttpServletRequest → Useful when writing framework-agnostic servlet code or migrating existing Jakarta EE applications.

For example:

@GetMapping("/orders")
public List<Order> getOrders(
        Authentication auth) {

    String userId = auth.getName();

    return orderService.getOrders(userId);
}


This is the approach you'll see most often in Spring Boot enterprise applications because it gives direct access to Spring Security's Authentication object without coupling business logic to the Servlet API.

