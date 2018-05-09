# Interfaces specification
The component part needs to communicate with the main server in order to be notified of changes in the current winner. 
### Initialization
In the beginning, the server should pass proxy address and robot type to the component, so the component could show proper instructions in the GUI. 
### Game
The server sends a message with the winner's ID every time the winner changes.
### End
The server sends information that game is over and connection with the robot can be closed.

![interfaces_diagram](https://raw.githubusercontent.com/lstrzalk/spheroBrokerServer/master/interfaces_specification.png)