# Running the simulator



## Prerequisites
* Have ros up and running. (If you can run `roscore` with no problems, you should be good to go.)
* Make sure you have pulled the code from [the sailbot repository](https://github.com/yaleinve/sailbot) and [the sailbot-dash repository](https://github.com/yaleinve/sailbot-dash) 

## Environment
There are a few things you need to do before you actually run something in ros.

First, we need to make the project. From the root of your `sailbot` repository, run `catkin_make`. (It may take a few seconds.) For background information: aside from Python, ros also manages C++ and Lisp code. You only need to do this when you make significant changes to the project.

If you have never run `catkin_make` before, you should have seen folders `sailbot/devel` and `sailbot/build` appear. (If you have, they should already exist.) Run `source devel/setup.sh`. This will load the sailbot packages so you can actually use them.

## Launching
ROS has a command to run files in specific packages, `rosrun`. (Depending on what you're doing, ros can use files outside of packages too, but it's easier to use packages.) If you're testing specific code, use `rosrun <package> <filename>` to run it.

In order to run a large number of programs from packages, it's convenient to use the `roslaunch` tool, which lets you encapsulate things like this. Our launch files are kept in the `sailbot` package, so you can run `roslaunch sailbot sim_launch` to run the simulator, for example. 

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