###
## Thoughts, Goals, Genereal Information
###

The initial goal of this project was to build an open-source ticketing system that may be hosted locally for personal use without external dependencys. The focus would be on developing a backend with a RESTful API. Still, in order to actually use this system it would need to have a proof-of-concept frontend. Read more about the reasons for separating the backend and the frontend [here](overview#separation-of-concerns).

Also, the ticketing system would need to have at least the most basic features required for proper use.
To find out more about these domain-specific needs, unstructured interviews with domain experts where held. These were people who actually use ticketing systems privately or for their jobs.

The following features were mentioned by most domain experts:
- Creating/Deleting an account.
- Creating tickets for tasks that need to be taken care of.
- Adding due dates and additional information to tickets.
- Grouping related tickets together.
- Indicating the state of the tickets on a kanban board.
- Working together with other people in a project.
- Getting notifications if you got invited to a project.
- Different roles with permissions within a project.
- Assigning Tickets to other users with a project.
- Getting notifications if you got assigned to a ticket.
- A dedicated Tickets View to keep track of all tickets, regardless of their project.

To address all these needs, multiple iterations were needed and the result is the following data model. To have a shared understanding about the used expressions like 'ticket' and 'project' you might also want to check the [definitions](#definitions) below.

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
## User
###

<br>

###
## Project
###

<br>


###
## Membership
###

<br>


###
## Ticket
###

<br>


###
## Notification
###

<br>
