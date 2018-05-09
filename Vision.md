Component responsibilities:
# Component part
1. Render UI Controller
2. Listen for messages from the server about a new winner
3. Queue short task for the robot
4. Disconnect the previous winner, delete tasks from the queue and connect the new player every time the winner changes
# Proxy part
1. Should pass requests from UI Controller to Sphero Robot
# UI Controller
1. GUI for robot commands
2. Display message about winner change before disconnecting
