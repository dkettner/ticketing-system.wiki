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

To address all these needs, multiple iterations were needed and the result is the following data model. 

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
