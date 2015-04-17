"Wait" - do nothing <br>
"SailToPoint" - sail to a specified gps lat lon. <br>
"MaintainHeading" - sail at a given heading for 100km (hard coded in for some reason) basically indefinite in our         scale. <br>
"MaintainPointOfSail"- keep a constant bearing with respect to the wind. (if wind dir changes, we change heading.) <br>
"RoundAndReturn" - make a diamond shaped path of legs around the goal point and back to the start point. (I am dubious about the current implementation at the moment. <br>
"StationKeeping" - NOT IMPLEMENTED - stay in a box created by 4 gps points.<br>

Note: any other comp_mode will default to "Wait"