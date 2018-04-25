Component responsibilities:
# Component part
1. Render UI Controller
2. Generate token every time winner change
3. Send message to proxy server with new token
# Proxy part
1. Should pass request from UI Controller to Sphero Robot
2. Should authenticate request if user has permission to manage robot
3. Should queue tokens and then pop it after user will use it
# UI Controller
1. GUI for robot commands
2. Should count down the time of access to robot
