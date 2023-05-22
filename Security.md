###
## Encryption
###

Currently there is no encrypted transmission of data. There is a [TLS Branch](https://github.com/dkettner/ticketing-system/tree/feat/tls_encryption) but it will still take some time. Please read about the related problems in the [[FAQ]]. TLDR: Getting valid CA-certificates for privatly hosted systems is difficult.

<br>

###
## Why Spring Security?
###

While there is no way to ensure total security (especially on the web), relying on industry standards and best practices should be the first step to securing software.
Still, implementing all these by oneself would probably result in messy code with lots of bugs (-> security risks). To avoid having to deal with multiple iterations of not so secure code I chose to rely on a framework to do the heavy lifting for me.

The Spring Security framework does exactly that by establishing a customizable [security filter chain](https://docs.spring.io/spring-security/site/docs/3.0.x/reference/security-filter-chain.html).

<br>

###
## Securing A RESTful API
###

Due to the nature of RESTful services (they should be stateless) a client cannot just provide its credentials and "keep the connection alive" with a kind of session. Each HTTP request is essentially independent.

To conquer this problem and to avoid having to send the credentials again with every request, the following process has become a common practice:
1. Users provide their credentials (mail address and password).
2. The service authenticates the user and sends back a unique token that respresents the user's identity.
3. The user sends the token with each request and the service can check if the token is legit and also what the owner of this token is allowed to do (authorization).

About the token: Most commonly it will be a JWT. It is a special kind of token which gets created with a private key and can be verified with a public key. This ensures that a JWT cannot be forged. A JWT also contains 'claims'. For example the unique email address of the user might be a claim. After verifiying the authenticity of the JWT, the service provide all permissions to the user with the specified mail address.  


Also, using the OAuth2 protocol is the de facto best practise. Among other benefits, it allows to use external services like Google or Github to handle authentication and the creation of tokens. 

<br>

###
## The Chosen Approach
###

Because of the above mentioned reasons, the Ticketing System uses the Spring Security Framework and JWTs:
Users send HTTP requests to 'POST /authentications' and will receive JWTs. 

There are multiple ways to add JWTs to HTTP requests with the most secure option being a secure cookie that gets set by the backend and cannot be read by the browser. This cookie gets added automatically with each request to the backend. However, this option is currently not viable because modern browsers only accept secure cookies from verified sources. This means that without TLS encryption it is not possible. 

Instead the Ticketing System uses a different but still widely used approach: Setting a bearer token ("Bearer " + JWT) in the authorization header of the HTTP request. The obvious disadvantage is that the bearer token can be read from the headers if the request gets intercepted.

Also, the Ticketing System does not use OAuth2 because another security measure is that the system is meant to be hosted on a private machine in a local network (reducing most security risks). So no public hosting and no dependency on external services is allowed. 

Future iterations will aim to be secure enough to get hosted publicly. These will use all the security measures which cannot be used right now: TLS encryption, secure cookies instead of bearer tokens and OAuth2.

<br>
