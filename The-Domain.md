###
## Goals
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

To address all these needs, multiple iterations were needed and it is still a work in progress. The following [definitions](#definitions) and the [data model](#data-model) are the current result of this research. Below you will also find more details about specific design choices regarding each aggregate.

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
## Data Model
###

This data model gives an overview of the attributes of the aggregates and how they are connected to each other.
Each rectangle represents an aggregate in the Ticketing System (apart from 'Mail Address' which is a value object). 

<br>

[[/images/data-model.png]]

<br>


***


<br>

Some important choices regarding the implementation of certain domain rules require dedicated explanations to make sense. The following notes point out these choices or reflect on them.

<br>

###
## User
###

- Every user needs to have a unique email address. It is (apart from the UUID, which is not commonly known by users) the uniqe identifier of people using this system. It is also used for the credentials on login and for the email-claim of the JWT (see [[security]]) because of its unique nature.
- Users may only modify their own details but every registered user may read the following information of other users: Name and email. This is important for communication (for example inviting other users to a project) because currently there is no mechanism to 'befriend' other users.

<br>

###
## Project
###

- As shown in the [data model](#data-model) projects do not know about users, memberships, tickets etc. This is for future-proofing because it is likely that projects may end up being referenced in other contexts as well (view the [roadmap](roadmap) to learn more about scopes). Having projects know all users that belong to it, together with their roles, the phases, the tickets etc. would mean that the entity would steadily grow and become harder to maintain. So projects instead get referenced by phases, tickets, memberships.
- Every registered user may create new projects but only project admins may edit or delete their respective projects.
- They are only visible/accessable for users with accepted memberships.

<br>


###
## Membership
###

- Memberships act as the connection between users and projects. Because user and project are both high-level components, they need another entity (membership) to take care of the connection. 
- The state of the membership is either ACCEPTED or UNACCEPTED. An unaccepted membership is essentially an invitation. So when inviting another user to a project (only project admins are allowed to do so) a new membership gets created but its state is set to UNACCEPTED. Currently there is no need to create a new 'invitation' aggregate because a simple enum may take care of this task. In the future this may change.
- Memberships are important for the [authorization](security#implementing-authorization) of users. It was decided that not everybody should be able to delete the project and change it phases etc. So there was a need to differentiate between members. The role of a membership is either MEMBER or ADMIN. Roles may get changed by project admins. To have more roles and therefore more flexibility when it comes to permissions, check out [these tutorials](backend#adding-membership-roles).
- When creating a new project, the posting user will receive an already accepted project admin membership. Otherwise that user would not be able to access and modify a new project. 
- It was decided that every project would need at least one admin. So when the last admin leaves a project without promoting another project member to admin, a different project member (for now a randomly chosen one) gets promoted. This means that the last user of a project will always be an admin. If that admin also leaves a project, the project will get deleted.

<br>

###
## Phase
###

- Phases had multiple iterations because there are many ways to implement them and they have a lot of domain-specific needs.
- Some of the main problems about phases:
    1. They need to have an order which may get changed. At the very least, the phases of a project belong together. So we could use some kind of phase manager that manages how phases belong to each other.
    2. Tickets belong to exactly one phase of a ticket. When deleting a phase, there needs to be a check if the phase is empty (if there are no tickets that reference it). This now gets covered by consuming data about tickets and performing a check against the consumed ticket data. See the [events section](an-event-driven-modulith) for more information.
    3. One idea was to use templates for phases. This way a new project would only need to reference an already existing template without the need to create new instances of each phase. But without [scopes](roadmap) it was not clear who would have access to a template. Should all users be able to see and use all templates of other users? This scenario was unlikely so templates would only ever belong to one user and the benefits of implementing a solution with templates seemed too small. Future iterations might use templates once scopes exist.
- The current approach: Phases are structered in doubly linked lists. So every phase knows its next and previous phase. If for example the next and previous phase are null, the phase knows that it is both the first and last phase of the project (the only one). Organizing the phases in this way covers the need for another component like a phase manager. The caveat is that debugging the behaviour of linked lists can become troublesome.

<br>

###
## Ticket
###

- It was found that most people tend to have slightly different interpretations about the differences between a project and a ticket. Some people wanted to have the feature to transform a ticket to a project later on, others wanted to create nested tickets within tickets. But it quickly became clear that it would be too complex to add all wanted features and total flexibility to tickets. So for now, in the Ticketing System a ticket is meant to be an atomic task that belongs to a single phase within a project. Other features will get added later.
- Some of the other important features that got cut due to complexity: Historization of changes and the possibility to post comments to tickets. See the [[Roadmap]] for information about when these features might get added.
- When creating a new ticket it is automatically assigned to the first phase of a project. This gets accomplished by checking the consumed data of existing phases. See the [events section](an-event-driven-modulith) for more information.
- Tickets have a lot of dependencies on other aggregates (as shown in the [data model](#data-model)). They know their project, the phase that they belong to and the users it is assigned to. It is a bad smell that the ticket entity continues to grow with each feature.

<br>


###
## Notification
###

- Notifications are not a core feature but they are still extremely useful: It is important to know about incoming invitations, assigned tickets etc. 
- Currently notifications are being kept very simple with no complex type system for different types of notifications. It is literally just a string that is addressed at a user. This is subject to change: The need for a type system will arise once notifications about other things get added. For example a future feature could be to 'watch' a ticket and getting notified about all updates and comments, not just about assignments.
- Notifications only get created automatically by consuming [events](an-event-driven-modulith). In the future, direct messaging between users and broadcasted messages within [scopes](roadmap) might get added.
- So notifications (just like most other parts of the Ticketing System) are far from finished.

<br>
