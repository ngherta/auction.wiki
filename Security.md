## How it works

The general concept behind a token-based authentication system is simple. Allow users to enter their username and password in order to obtain a token which allows them to fetch a specific resource - without using their username and password. Once their token has been obtained, the user can offer the token - which offers access to a specific resource for a time period - to the remote site.

### User Roles
* ROLE_USER - Customer role.
* ROLE_ADMIN - Administrator role which manages the website. 


## User Registration, User Login and Authorization process.

The diagram shows flow of how we implement User Registration, User Login and Authorization process.

<img src="img/spring-boot-jwt-authentication-spring-security-flow.png">

## Spring Boot Server Architecture with Spring Security

You can have an overview of our Spring Boot Server with the diagram below:


<img src="img/spring-boot-jwt-authentication-spring-security-architecture.png">

## Refresh token.

<img src="img/spring-boot-refresh-token-jwt-example-flow.png">

## Frontend 

The Frontend module is the one requesting resources from the Backend. It is the Frontend's responsibility to store the tokens and add them to the http request. For LOT, the tokens are stored in local storage. The login component sends a request to `auth/token`, which returns a token that is placed in local storage. It is worth mentioning that requests are sent with the token appended as a request param and is not placed in the Authorization header. Thus, a typical request looks like this:
`http://host:port:/...?access_token=...`
If an access token is not provided in the request, the Backend considers the user to be anonymous.
Components that have restrictions based on authentication or roles make use of guards. LOT has 2 guards: AuthGuard and RoleGuard. AuthGuard allows the user to access a route only if the user is authenticated. RoleGuard allows the user to access the route only if the user has the required role.

Anonymous users can view auctions, but cannot place bids, create new auctions, chat with another users.
Users can view auctions, profiles, write comments and also place bids. They can edit auctions if they are assigned to it.
Admin can use all functionality.

