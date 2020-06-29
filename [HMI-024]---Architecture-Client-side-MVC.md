## Multiple Software [Architectural Patterns](https://en.wikipedia.org/wiki/Architectural_pattern)

Possible options of software architectural patterns [software architectural patterns](https://towardsdatascience.com/10-common-software-architectural-patterns-in-a-nutshell-a0b47a1e9013):

1. Layered pattern
2. Client-server pattern
3. Master-slave pattern
4. Pipe-filter pattern
5. Broker pattern
6. Peer-to-peer pattern
7. Event-bus pattern

**8. Model-view-controller pattern**
9. Blackboard pattern
10. Interpreter pattern

## Selected Architectural for Project: Model - View - Controller pattern

Goal: Make the website very 'reactive' to the user interface, so that everything happens quickly.

![MVC diagram](https://github.com/camillesanchez/history-movie-index2/blob/master/photos/wiki/MVC%20pattern.jpg)

* Application consists of a data model, presentation information, and control information
* Requires that each of these be separated into different objects
* More on each section:
  * **Model** - pure data (though does not have the logic to present the data)
  * **View** - presents the model's data & know how to access it (though does not understand it, or what the user can do with 
    it)
  * **Controller** - between the view and the model, watches the events triggered by view or the user, and executes the 
    reaction to the event.

![Project MVC Diagram](https://github.com/camillesanchez/history-movie-index2/blob/master/photos/wiki/project%20MVC%20diagram.png)

## CONCLUSION: I will be using the Model - View - Controller Architecture for my application.