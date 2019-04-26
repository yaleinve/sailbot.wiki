0) Make sure you've pulled everything you need to from both sailbot and sailbot-dash.

1) Get ROS ready to go. You need to do this in specifically this order, it seems.
> 1.1) `roscore`. If you don't have ROS set up right, this could fail in a number of remarkably unenlightening ways, so make sure that your copy of ROS is installed correctly.
> 1.3) `catkin_make.` Another one that goes wrong a lot. Make sure you have `source /opt/ros/<ros-distro>/setup.bash` in your .bashrc, or run it manually.
> 1.2) `source devel/setup.bash`.

2) Run the dash:
> 2.1) `rosrun rosbridge_server rosbridge_websocket` to let ROS talk to the web app.
> 2.2) `npm start` from the sailbot-dash directory to start the web app, which you can connect to at localhost:3000.


3) Get what you want started on the back end. This could mean a few different things:
> You can run the simulator with (?)
> You can replay a rosbag with (?)