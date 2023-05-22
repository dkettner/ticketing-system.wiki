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

