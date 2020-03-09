## Fri. 2019/03/22

### Pepper mechanical data

- Drive parameters for Pepper (max values for acc. vel. and jerk) : http://doc.aldebaran.com/2-5/naoqi/motion/control-walk.html#move-config
- Pepper Kinematics data: http://doc.aldebaran.com/2-5/family/pepper_technical/kinematics_pep.html
- Robot frames : http://doc.aldebaran.com/2-5/family/pepper_technical/masses_pep.html
- Joints specs : http://doc.aldebaran.com/2-5/family/pepper_technical/joints_pep.html
- Links specs : http://doc.aldebaran.com/2-5/family/pepper_technical/links_pep.html
- List of all actuators and sensors : http://doc.aldebaran.com/2-5/family/pepper_technical/pepper_dcm/actuator_sensor_names.html

### Pepper and Gazebo

- Video of Pepper working in Gazebo 2 (Ubuntu 14.04, ROS Indigo) by Uchile Robotics on Dec 21, 2018 : https://www.youtube.com/watch?v=xTh1Fmn8ZBk
    + Associated pepper_robot package : https://github.com/uchile-robotics-forks/pepper_robot
    + Associated pepper_virtual package : https://github.com/uchile-robotics-forks/pepper_robot

A quick look into the original pepper_robot repository (https://github.com/ros-naoqi/pepper_robot/network) confirmed that its no longer maintained (no update for 1 year+), but the following are active (by order of most recent commit):
    + https://github.com/awesomebytes/pepper_robot/
    + https://github.com/uchile-robotics-forks/pepper_robot/
    + https://github.com/iai-pepper/pepper_robot/

Same for the pepper_virtual package:
    + https://github.com/sleong1/pepper_virtual/
    + https://github.com/awesomebytes/pepper_virtual/

Actually, the AwesomeBytes guy, Sam Pfeiffer, PhD at UTS Magic Lab in Australia, did some other nice work on Pepper/ROS:
    + A Docker Image for Pepper, built over Gentoo, unclear how to install/use : https://github.com/awesomebytes/pepper_os

A guy made his own repo for a Pepper simulation, combining several packages (and destroying the git history completely): https://github.com/michtesar/pepper_sim

- Another, more recent video of Pepper working in Gazebo: https://www.youtube.com/watch?v=SyGo9tUymMI

Discussions on the problems encountered with Pepper in simulation:
- Fix gravity bug by using Gazebo 9, but problem controlling the robot with MoveIt: https://github.com/ros-naoqi/pepper_virtual/issues/14
    + How to setup Gazebo 9 in ROS Kinetic : https://medium.com/@abhiksingla10/setting-up-ros-kinetic-and-gazebo-8-or-9-70f2231af21a
- Labbook of Bas Terwijn, concludes that the current state of the provided Gazebo sims is of no use: https://staff.fnwi.uva.nl/b.terwijn/pepper-lab-book/
- Explanation of falling problem because of DiffDrive: http://answers.gazebosim.org/question/18254/pepper-model-falls-at-startup/

### AWESOME HIGH-LEVEL LIBRARY TO CONTROL PEPPER WITH PYTHON

Link to code: https://github.com/michtesar/pepper_robot
Link to doc: http://people.ciirc.cvut.cz/tesarm11/pepper_docs/pepper_doc.html

### Pepper API Test on CiTi Pepper

#### Accessing Pepper over SSH

Link: http://doc.aldebaran.com/2-4/dev/tools/opennao.html

Basically, just ssh nao and use set password :

```bash
ssh nao@<INTERNAL_NAO_IP_ADRESS>
```

### Deactivating all autonomous life behaviors

```python
# Initialize connection to NAOqi API, IS MANDATORY !
import qi
import argparse
import sys

parser = argparse.ArgumentParser()
parser.add_argument("--ip", type=str, default="127.0.0.1", help="Robot IP address. On robot or Local Naoqi: use '127.0.0.1'.")
parser.add_argument("--port", type=int, default=9559, help="Naoqi port number")
args = parser.parse_args()

session = qi.Session()

try:
    session.connect("tcp://" + args.ip + ":" + str(args.port))
except RuntimeError:
    print ("Can't connect to Naoqi at ip \"" + args.ip + "\" on port " + str(args.port) +".\n" + "Please check your script arguments. Run with -h option for help.")
    sys.exit(1)

# Motion Service Test
import math

motion_service  = session.service("ALMotion")

# Command to move to a position relative to the current robot's position:
motion_service.moveTo(0.3, 0.0, 0.0)

# Sometimes stops unexpectedly even though collision detection is disabled because autonomous behaviour ?
# See https://stackoverflow.com/questions/49693847/pepper-robot-behavior-stops-while-moving
# And https://community.ald.softbankrobotics.com/ja/node/549

# Disable external collision protection and check if done
# Doc here: http://doc.aldebaran.com/2-4/naoqi/motion/reflexes-external-collision-api.html
motion_service.setExternalCollisionProtectionEnabled("All", False)
# The following should all return "False"
motion_service.getExternalCollisionProtectionEnabled("All")
motion_service.getExternalCollisionProtectionEnabled("Arms")
motion_service.getExternalCollisionProtectionEnabled("Move")
motion_service.getExternalCollisionProtectionEnabled("LArm")
motion_service.getExternalCollisionProtectionEnabled("RArm")

# Reduce security distances and check if done (defaults are 0.1 and 0.4 respectively for tangential and orthogonal)
motion_service.setTangentialSecurityDistance(0.01)
motion_service.getTangentialSecurityDistance()

motion_service.setOrthogonalSecurityDistance(0.01)
motion_service.getOrthogonalSecurityDistance()

# Make sure that the reflex of Diagnosis Effect is enable
# (see http://doc.aldebaran.com/2-5/naoqi/diagnosis/aldiagnosis-api.html)
motion_service.setDiagnosisEffectEnabled(True)
# TODO WE SHOULD EXPLORE REACTING TO THE DIAGNOSIS, OR AT LEAST HAVE IT SYSTEMATICALLY PRINTED OUT WHENEVER IT IS TRIGGERED !

# Let's try to disable autonomous life
# See
autolife_service = session.service("ALAutonomousLife")
autolife_service.getState() # Should return 'solitary' by default
autolife_service.setState('disabled') # This will bring the robot to a rest pose
autolife_service.getState() # Should return 'disabled'

# We need to make it stand again
posture_service = session.service("ALRobotPosture")
posture_service.goToPosture("Stand", 0.3)

# Let's try to manipulate BasicAwareness
# See http://doc.aldebaran.com/2-5/naoqi/interaction/autonomousabilities/albasicawareness.html#albasicawareness
basic_awareness_service = session.service("ALBasicAwareness")
basic_awareness_service.setEngagementMode("Unengaged")
basic_awareness_service.getEngagementMode() # Should return "Unengaged"

# Try to pause basic Awareness
basic_awareness_service.pauseAwareness()
basic_awareness_service.isRunning() # Should return "False"

basic_awareness_service.getTrackingMode() # Should return 'Head' by default

# Try to disable BasicAwareness
basic_awareness_service.setEnabled(False)
basic_awareness_service.isEnabled() # Should return "False"

# Try to disable reaction to specific stimuli
# For sound it actually worked
basic_awareness_service.setStimulusDetectionEnabled("Sound", False)
basic_awareness_service.isStimulusDetectionEnabled("Sound") # Should return "False"

# For People, didn't work, don't know why
basic_awareness_service.setStimulusDetectionEnabled("People", False)
basic_awareness_service.isStimulusDetectionEnabled("People") # Should return "False", even though it does, is not applied

# Deactive everything else
basic_awareness_service.setStimulusDetectionEnabled("Touch", False)
basic_awareness_service.setStimulusDetectionEnabled("TabletTouch", False)
basic_awareness_service.setStimulusDetectionEnabled("Movement", False)
basic_awareness_service.setStimulusDetectionEnabled("NavigationMotion", False)

# Check state of all autonomous abilities, including BasicAwareness
autolife_service.getAutonomousAbilitiesStatus()
# Returns something like : [{'running': False, 'enabled': False, 'name': 'AutonomousBlinking'}, {'running': False, 'enabled': False, 'name': 'BackgroundMovement'}, {'running': True, 'enabled': True, 'name': 'BasicAwareness'}, {'running': False, 'enabled': False, 'name': 'ListeningMovement'}, {'running': False, 'enabled': True, 'name': 'SpeakingMovement'}]
# Try to disable BasicAwareness ability
autolife_service.setAutonomousAbilityEnabled("BasicAwareness", False)

# Try to go further and even disable People stimuli generation, didn't work
# See http://doc.aldebaran.com/2-5/naoqi/peopleperception/alpeopleperception-api.html#ALPeoplePerception::setMovementDetectionEnabled__bCR
people_perception_service = session.service("ALPeoplePerception")
people_perception_service.setMaximumDetectionRange(0.01)
people_perception_service.setMovementDetectionEnabled(False)

# Try changing basic awareness tracking mode to see if its actually this that is bugging us (spoiler: it is)
basic_awareness_service.setTrackingMode("BodyRotation")
basic_awareness_service.setTrackingMode("Head")
```

### Pepper Create General Manager Scenario

Pour créer un nouveau scénario :

- Copier/coller le GPRSV2CPE1Scenario.py et gprs.launch correspondant et les renommer avec le nom de scénario
- Changer le nom de la classe principale dans GPRSV2CPE1Scenario.py
- Dans GeneralManager.py, ajouter :
  + ```from scenario.<SCENARIO_FILENAME> import <SCENARIO_CLASSNAME>```
  + ```self._scenarioMap["<SCENARIO_CLASSNAME>"]=<SCENARIO_CLASSNAME>(currentConfig)"```
- In common_gm.yaml add:
  + ```current_scenario: '<SCENARIO_CLASSNAME>'```
  + And comment other "current_scenario" lines.

### Pepper Change Object Recognition Neural Network

- In data folder that is at the root of the workspace, copy the content of the appropriate folder into the darknet_data subfolder (after having removed its content).

- In robocup_darknet_gateway/darknet_gateway_node/data, save previous trad.csv file as trad.csv.old and create a new one with the list of names of the neural network with their "trads" in natural language