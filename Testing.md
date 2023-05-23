###
## Testing Philosophy
###

Due to the complexity of event-driven software testing is not straightforward and a strategy is needed. 

To test the interaction of multiple software components (which will mostly be the case when testing events) integration tests are needed. Adding unit tests would have been the most thorough approach but it would also have taken a lot more time. Eventually unit tests will also get added but for now there will only be integration tests.

We will use the [modular design](an-event-driven-modulith#the-pros) of the Ticketing System to think of each aggregate as an isolated box which may get input from outside. So it is not a blackbox (which would mean that we do not care what actually happens inside) but rather an island and we do not exactly know (or care) what is outside. 

From this perspective there are only two possible types of inputs: Incoming HTTP requests or events of other aggregates. 

There are also only two possible outputs: The HTTP response and/or outgoing events (events that the aggregate itself publishes for the outer world in response to the input).

<br>

Now we will get to the actual testing strategy. Each test has the same structure:
1. Mocking the input (HTTP request or event).
2. Checking if the output is as expected. This means checking both types of possible outputs: The HTTP response (if applicable) and also the outgoing events (did the aggregate publish the correct events with the expected content).
3. Checking if the input triggered the expcted changes in the database because we actually do care about what happened on the island.

<br>

###
## Examples
###

The following two examples will illustrate how above mentioned strategy got implemented. 

### 1. Example: Incoming HTTP request.

<br>

### 2. Example: Incoming Event.

<br>
 
