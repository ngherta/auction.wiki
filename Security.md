##How it works

The general concept behind a token-based authentication system is simple. Allow users to enter their username and password in order to obtain a token which allows them to fetch a specific resource - without using their username and password. Once their token has been obtained, the user can offer the token - which offers access to a specific resource for a time period - to the remote site.

### User Roles
* ROLE_USER - Customer role.
* ROLE_ADMIN - Administrator role which manages the website. See more about admin features


## User Registration, User Login and Authorization process.

The diagram shows flow of how we implement User Registration, User Login and Authorization process.

<img src="img/spring-boot-jwt-authentication-spring-security-flow.png">

## Spring Boot Server Architecture with Spring Security

You can have an overview of our Spring Boot Server with the diagram below:


<img src="img/spring-boot-jwt-authentication-spring-security-architecture.png">

## Refresh token.

<img src="img/spring-boot-refresh-token-jwt-example-flow.png">

