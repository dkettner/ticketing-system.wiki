###
## Separation Of Concerns
###

The Ticketing System is split into three components: A database, a backend with a RESTful API and a frontend.

There are a number of reasons for separating the frontend from the backend like this.
- As long as the service contract (REST API) does not change, the frontend may change the way it is presenting data to the user.
- Vice versa the backend also does not need to concern with how the frontend is desigend.
- The frontend may even be exchanged for a new one at any time without touching the code of the backend.
- There may be multiple frontends for different plattforms but the domain logic is handled by only one backend.
- Also note that currently the main focus of this project is the backend. The provided frontend is a proof-of-concept and is in no way optimized, secure or professionally designed. So the frontend is essentially meant to be replaced.
- Alternatives for integrating the UI in the backend code (like JSPs or Thymeleaf) would mean that the system could only be used with this one poorly written UI. Changing the UI would require changing the backend.

<br>

###
## Tech Stack
###

**Database:**  [Postgres](https://www.postgresql.org/)
- Arbitrary choice.
- Easily exchangebale for other relational databases like [MariaDB](https://mariadb.org/) or [Oracle](https://www.oracle.com/) because the backend uses an ORM framework for tables, queries etc.

**Backend:**  [Spring Boot](https://spring.io/projects/spring-boot) (with embedded [Tomcat](https://tomcat.apache.org/) web server)
- Spring Core provides useful technologies like dependency injection, events, logging, SpEL, ...
- Spring Data JPA simplifies the communication with the database by using ORM.
- Spring Web MVC for building a RESTful service by handling incoming requests in a comfortable way.
- Spring Security to handle authentication and authorization of incoming requests.
- Having an embedded and pre-configured Tomcat makes it an obvious choice.

**Frontend:**  [Vue](https://vuejs.org/) +  [Naive UI](https://www.naiveui.com/en-US/os-theme) (component library) + [Nginx](https://www.nginx.com/resources/glossary/nginx/) (web server)
- Three frameworks were considered: React, Angular and Vue.
- Vue comes with built-in solutions for important features like state management (Pinia), routing (Vue Router) and building (Vuex). React does not.
- Vue is easier to start with than Angular (although this is highly subjective).
- Vue does not have a dedicated component library like Angular (Material UI). Instead the frontend uses a third-party library called Naive UI. It provides clean looking components which were especially designed to work with Vue.
- Nginx is lightweight.

**Deployment**:  [Docker](https://www.docker.com/) + [Docker Compose](https://docs.docker.com/compose/)
- Easier installation: No need to build images, install the correct version of the jvm, installing a database server and configuring the backend to use the correct credentials etc. Just run the docker compose file and the already build images will get pulled from Docker Hub. Pre-configured and ready to go.
- Ensuring compatibility with all platforms that are able to run docker containers. It does not matter if it is Linux, MacOS or Windows.

<br>

###
## Data Model
###

[[/images/data-model.png]]
