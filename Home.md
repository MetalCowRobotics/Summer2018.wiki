Welcome to the Summer2018 wiki!

Folders lowercase camel case
Classes and interfaces 
* uppercase camel case
* rule of thumb no longer than a couple printed pages
* should be cohesive, do only one thing

Methods 
* lowercase camel case
* rule of thumb no longer than 12-20 lines
* method names should be meaningful

constants all uppercase with underscores

variables 
* lowercase camel case
* declared local
* should be meaningful

final – cannot be extended
static – can be accessed without creating an instance and class level method versus a instance method
singleton – can be only one, create is disabled and you do a getInstance()

Robot 
* the heart
* should be a small class...delegate to other classes
* state machine

RobotMap 
* describe the robot to the code, used to connect to hardware
* used to initialize parameters

commands
* run the autonomous
* can be parallel and sequential

systems
* a division of the robot that can do something
* knows its hardware or uses other systems (mainly the MasterControls)
* maintains its state, the are singletons

Dashboard – manages display to the driver dashboard and retrieving inputs from the drive team

logger – trying not to add/delete or comment sysout.printlns

utilities – do no vary from year to year, their functionality is timeless
	command interface and parallel and sequential processors
	PDController
	UtilityMethods
		copySign
		between
		round

convention
* default motors should drive forward/up with positive
* sensors should increment positive forward/up
* enums versus strings

fix wiring first all motors should be wired to turn a standard direction
then flip motors in code when needed

When coding need to think about test ability and tuning 
* dashboard 
* logger


