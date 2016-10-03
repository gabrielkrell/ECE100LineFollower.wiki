##Physicality of the robot
The robot needs to be physically sturdy to handle the physical damages it might incur from navigating through the intended terrain. The team members are invited to use this as one of the many supposed constraints/issues they'd face.

## Algorithm refining
The team has to account for the different angles in the testing site's white tape. The algorithm has to successfully tackle every single one of the turns on the test site. That way, the team can be sure that they'd have a good test run. Different loops in the code must successfully interact with each other to produce the intended result. The speed, the turn degree, the sensing of the robot leaving the white tape, and the physical integrity of the robot (stuff coming off and we losing the competition because of a frikkin' loose connection!).

## Code constraints
Interactive C kind of sucks.  There's no dynamic variable allocation, no enumerations, and no polymorphism, so code is ugly and hard to read.  However, we're allowed to use multitasking in this lab (they said we couldn't in the last one), so this might make it a little easier to abstract away some distracting things.

## Hardware constraints
The hardware is bad - problems with the board, problems with the connections, problems with the battery pack, problems with connecting, etc. etc.  We'll need to structure our solution in a way that we can work around this stuff, by requiring less time (to allow for troubleshooting connection stuff), by designing for our imperfect robot, and doing whatever else we can.

## Options / Configuration
We've got a lot of parameters to change.  Here are some:
 - The speed of our robot, changed through gear ratios and software control
 - The sensitivity of our sensors, changed in software by our light positioning+intensity and interpretation code
 - Sensor placement
 - Robot hardware - where are our wheels?  How do we hold the handyboard in?  stuff like that