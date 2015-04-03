## ROS says that it cannot find the file when you try to `rosrun` a node
* Make sure your script/program is executable by running `sudo chmod +x script_name.py`
* Make sure that you run `source ~/sailbot/devel/setup.bash`

## ROS is not autocompleting node names at the command line
* Run `source ~/sailbot/devel/setup.bash`
* Also try `source /opt/ros/indigo/devel/setup.bash`

## Can't find the Beaglebone IP address to SSH into it
* Try `ssh root@inve`, assuming `inve` is the BBB computer name, which can be verified by looking at the prefix of the Beaglebone Black shell interface when ssh'd (it should look something like `"root@inve:...$"`
* While on the network, run `nmap -A -v 192.168.1.0/24` (See [here](http://nmap.org/book/man.html) for nmap, and see [CIDR notation](http://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing#CIDR_notation) if you're curious about that argument to nmap with a /24 in it)