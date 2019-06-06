# Abstract Scenario Actions

Briques génériques pour la création de scénarios. Utilisation de la lib ROS *actionlib*. 

| Nom | Input1 | Input2 | Input3 | Input4 | Input5 | Ouput1 | Output2 | 
|---|---|---|---|---|---|---|---|
| [sendNavOrderAction](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#sendNavOrderAction) | action | mode | itP  | timeout | - | state | - |
| [sendNavOrderActionToPt](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#sendNavOrderActionToPt) | action | mode | x | y  | timeout | state  | - | 
| [sendTtsOrderAction](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#sendTtsOrderAction) |  action | txt | mode | lang | timeout | state | - | 
| [sendDialogueOrderAction](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#sendDialogueOrderAction) | signal_to_emit | signal_to_wait | timeout | - | - | state | result | 
| [addInPepperMemory](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#addInPepperMemory) |  memory_location | json_payload | timeout | - | - | state | result |
| [getObjectInFrontRobot](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#getObjectInFrontRobot) | labels | timeout | - | - | - | state | result | 
| [detectMetaPeople](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#detectMetaPeople) | timeout | - | - | - | - | state | result| 
| [detectMetaPeopleFromImg](https://github.com/Robocup-Lyontech/robocup-main/wiki/Scenario-Creation#detectMetaPeopleFromImg) | img_path | timeout | - | - | - | state  | result | 

## sendNavOrderAction

Envoi le robot à un point d'interet

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| action | string | Action à l'arrivée. Valeurs "NT", "NP" |
| mode | string | Strategie de navigation. Valeurs "Simple","Retry","CleanAndRetry","CleanRetryReplay","CRRCloseToGoal"  |
| itP | string | Nom du fichier de point d'interêt à atteindre  |
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalent à actionlib_msgs/GoalStatus |

### Dependances 

package **navigation_manager**

## sendNavOrderActionToPt

Envoi le robot aux coordonnées specifiées x, y

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| action | string | Action à l'arrivée. Valeurs "NT", "NP" |
| mode | string | Strategie de navigation. Valeurs "Simple","Retry","CleanAndRetry","CleanRetryReplay","CRRCloseToGoal" | 
| x | float | Coordonnée x du point à atteindre |
| y | float | Coordonnée y du point à atteindre | 
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 

### Dependances

package **navigation_manager** 

## sendTtsOrderAction

Conversion d'un texte en parole pour Pepper **/!\ Peut-être non-fonctionnel suite MAJ TTS ** 

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| action | string | ??? | 
| txt | string | Texte à dire |
| mode | string | ??? |
| lang | string | Langue | 
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 

### Dependances

package **tts_hri** 

## sendDialogueOrderAction

??? 

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| signal_to_emit | string | ??? |
| signal_to_wait | string | ??? | 
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 
| result | ??? | ??? |

### Dependances

package **dialogue_hri_actions** 

## addInPepperMemory

??? 

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| memory_location | string |  ??? | 
| json_payload | string | ??? | 
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 
| result | ??? | ??? |

### Dependances

package **dialogue_hri_actions** 

## getObjectInFrontRobot

Detecte des objets specifiés devant le robot. 

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| labels | string[] | Liste des objets à detecter |
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 
| result | ??? | ??? |

### Dependances

package **object_management** 

## detectMetaPeople

??? 

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 
| result | ??? | ??? |

### Dependances

package **ros_people_mng_actions** 

## detectMetaPeopleFromImg

??? 

### Inputs 

| Nom | Type | Description / Valeurs possibles  | 
|---|---|---|
| img_path | string | ??? |
| timeout | float | Temps en seconde laissé pour réaliser l'action | 

### Outputs 

| Nom | Type | Description / Valeurs possibles  |
|---|---|---|
| state | int | equivalence actionlib_msgs/GoalStatus | 
| result | ??? | ??? |

### Dependances

package **ros_people_mng_actions**, **cv_bridge** 

librairie **opencv-2**

# Abstract Scenario Bus 

Briques génériques pour la création de scénarios. Utilisation de topics ROS. 

**/!\ Deprecated**

## Fonctions 

pubNavCmd 

pubTtsCmd 

pubTtsCmdAv 

waitResult 

waitResultTimeout 

checkActionStatus 

# Others actions 

## Services


