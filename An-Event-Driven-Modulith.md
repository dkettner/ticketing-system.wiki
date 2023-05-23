###
## The Problem
###

During development it became clear that some aggregates had dependencies on other aggreagtes in the form of either checks or by triggering changes in other aggregates.

A few examples of checks:
- Before deleting a phase the phase domain service needs to know if there are still tickets that reference that phase. So it would have to ask the ticket domain service before performing a task that the phase domain service should have full control over.
- When creating a ticket, it needs to get assigned to the first phase of its project. So the ticket domain service would need to ask the phase domain service.
- Also during ticket creation the ticket domain service needs to know if the project it got posted to actually exists.

Triggering changes in other aggregates:
- When creating a new account (which means the creation of a new user entity) a number of things are supposed to happen: Creating a default project for the user, creating the related membership and a number of phases for that project.
- Deleting a user also deletes all their memberships and removes them as assignees from tickets. It gets even worse if they already are the last project admin because that would also trigger deletion of these projects, their phases and tickets.

And all these things would need to happen during the transaction of one HTTP request. This was a serious problem and more than just a bad smell.

These dependencies became even more obvious once [authorization](security#implementing-authorization) got added because the aggreates were not able to perform their own security checks without calling the user domain service (to get the matching UUID of the user for the email specified in the email-claim of the JWT).

<br>

###
## The Solution ... ?
###