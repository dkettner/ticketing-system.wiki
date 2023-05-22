###
## Why Spring Security?
###

While there is no way to ensure total security (especially on the web), relying on industry standards and best practices should be the first step to securing software.
Still, implementing all these by oneself would probably result in messy code with lots of bugs (-> security risks). To avoid having to deal with multiple iterations of not so secure code I chose to rely on a framework to do the heavy lifting for me.

The Spring Security framework does exactly that by establishing a customizable [security filter chain](https://docs.spring.io/spring-security/site/docs/3.0.x/reference/security-filter-chain.html).

Currently, another security measure is that the system is meant to be hosted on a private machine in a local network. So no public hosting and no dependency on external services is allowed. Future iterations will aim to be secure enough to get hosted publicly. These will use OAuth2 in combination with Spring Security. Using OAuth2 would be the de facto best practice but it is not possible without using external services.

<br>

###
## Securing A RESTful API
###

Due to the nature of RESTful services (they should be stateless) a client cannot just provide its credentials and "keep the connection alive" with a kind of session. Each HTTP request is essentially independent.

To conquer this problem and to avoid having to send the credentials again with every request, the following process has become a common practice:
1. Users provide their credentials (mail address and password).
2. The service authenticates the user and sends back a unique token that respresents the user's identity.
3. The user sends the token with each request and the service can check if the token is legit and also what the owner of this token is allowed to do (authorization).

About the token: Most commonly it will be a JWT. It is a special kind of token which gets created with a private key and can be verified with a public key. This ensures that a JWT cannot be forged. A JWT also contains a number of 'claims'. 

The Ticketing System also uses this approach.

<br>

###
## Authentication
###

Registered users first need to authenticate themselves by providing the correct mail address and password that they chose during Sign Up.

<br>

###
## Authorization
###

authorization

<br>

###
## Encryption
###

Currently there is no encrypted transmission of data. There is a [TLS Branch](https://github.com/dkettner/ticketing-system/tree/feat/tls_encryption) but it will still take some time. Please read about the related problems in the [[FAQ]].

<br>
