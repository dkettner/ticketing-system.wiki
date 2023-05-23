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
## Definitions
###

| Name                     | Meaning |
|--------------------------|---------|
| User | The digital representation of a person that has signed up for an account on the Ticketing System. |
| Ticket | Tickets are tasks that need to be taken care of. They may have additional information like due dates. |
| Project | A project is an organizational structure to manage tickets that belong together. Tickets are shown on a kanban board. |
| Phase | A phase is a column in the kanban board of the project. Tickets will always belong to a phase and may be moved around to a different phase to indicate the progress or state of the ticket. |
| Invitation | Other users may be invited to join together in projects. After inviting a user, this user will receive an invitation that may be accepted or declined. An invitation is represented by an unaccepted membership. |
| Membership | If a user accepts an invitation, their membership gets set to ACCEPTED and they gain permission to access the project. |
| Role | Within the context of a project, each user with a membership has a role indicating their status and permissions. |
| Project Member | Project member is the role with the least permissions within a project. They may not invite other users or modify the project but they can still create, modify and assign tickets to themselves or others. |
| Project Admin | Project admin is another role with more permissions than a project member. Admins may invite other users, change their role, revoke their membership, modify the phases of the project and also the project details. Admins may even delete a whole project. By default users get accepted project admin memberships for projects that they created. |
| Notification | A notification is an automatically created message to the user about an event that is deemed of interest for them. This includes incoming project invitations and infos about assigend tickets. |

<br>

###
## Data Model (Vertical View)
###

This data model gives an overview of the attributes of the aggregates and how they are connected to each other.
Each rectangle represents an aggregate in the Ticketing System (apart from 'Email Adress' which is a value object). 

A more detailed discussion about implemented business rules and domain related design choices may be found in [[this section]].

<br>

[[/images/data-model.png]]

<br>

###
## Layers (Horizontal View)
###

The layered architecture is inspired by domain driven design principles. By assigning specific tasks to each layer, the code base stays cleaner and is easier to maintain and expand. 

Below you will find the indivdual tasks of each service. 
- **Frontend:** Client-specific representation of the domain. To interact with the backend it sends HTTP requests to the controllers.
- **Controller:** Receives HTTP requests, reads/maps necessary data from the path and body to DTOs and delegates the task with the necessary data to the application service. 

    The return of the application service gets mapped to an HTTP response and the controller answers the client. Depending on the type of request, the body of the response might contain data.
- **Application Service:** Checks if the user is [authorized](security#implementing-authorization) (might trigger an exception with an annotated status code) and maps the received DTO to an actual domain entity (if applicable). But it does not contain any domain logic. Instead it delegates the actual task or query to the domain service. 

    Depending on the type of request it will map the return value (maybe an entity) to a dedicated response DTO which gets returned to the controller.
- **Domain Service:** Handles domain logic. This might involve quering the repository for existing entities or creating/patching/deleting entities. It will also make sure to keep track of invariants and other domain-specific rules which cannot be implemented by single entities. 

    The result of the operation gets returned to the application service. Note that the domain service does not need to concern with permissions, DTOs or HTTP requests. 

    Another important part is the handling of incoming events and the publishment of its own events (for example the ProjectCreatedEvent). Please refer to the dedicated [[event section]] in this wiki to learn more about this.
- **Repository:** Manages entities. It might trigger changes in the database upon a succesful return.

<br>

[[/images/layers.png]]

<br>
