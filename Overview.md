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

[[/images/data-model.png]]

<br>

###
## Layers (Horizontal View)
###

[[/images/layers.png]]

<br>
