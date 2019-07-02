# Préparation du pepper 

Allumer le pepper, et attendre qu'il passe en mode "Vivant". 
Vérifier que le pepper à ses sécurités de desactivées. 
Se connecter au reseau partagé avec le pepper et ouvrir l'application Choregraphe.
Cliquer sur le bouton en haut à droite "Turn autonomous life off" et attendre qu'il se mette en pose repos. 
Cliquer sur le bouton en haut à droite "Wake up" et attendre qu'il fasse ses petites vérifications autour de lui. 

Recupérer l'adresse IP du pepper en appuyant une fois sur le bouton ventral. Celle-ci sera notée $PEPPER_IP. 

# Connection avec le pepper 

Ouvrir un terminal et lancer   

    roscore &
    rviz

Le roscore permet de ne pas tuer tous les noeuds si le premier launch file plante pour une raison obscure.
Ouvrir un second terminal et récupérer sa propre adresse IP sur l'interface wifi 
    
    iwconfig

L'adresse ip du PC hôte sera notée $ROSCORE_IP. Le nom de l'interface wifi sera noté $WIFI_INTERFACE.
Lancer la passerelle ROS-NAOQI

    roslaunch pepper_bringup pepper_full.launch nao_ip:=$PEPPER_IP roscore_ip:=$ROSCORE_IP network_interface:=$WIFI_INTERFACE

Ouvrir un troisième terminal et lancer 
    
    rostopic hz /pepper_robot/odom

Vérifier si la fréquence est aux alentour de 20Hz. 
Si ce n'est pas le cas, c'est qu'il y a un problème de communication. 
Si c'est le cas, arrêter la commande, puis lancer

    ping $PEPPER_IP

Cela va permettre de suivre l'état de la communication wifi avec le pepper. 

Ouvrir un quatrième terminal et lancer

    roslaunch pepper_pose_for_nav pepper_pose_fix.launch nao_ip:=$PEPPER_IP

Cette commande permet de démarrer le noeud pose for nav (fixe la tête, fixe les distance de securité pour les  collisions au minimum, stoppe le "live mode")

Ouvrir un cinquième terminal et lancer

    roslaunch pepper_description pepper_publisher.launch

Cette commande permet de mettre à jour la description des différents frames (notamment pour le laser Hokuyo).  

# Installation du laser Hokuyo

Le laser s'installe comme ceci 

![](https://github.com/Robocup-Lyontech/robocup-main/wiki/Images/IMG_20180608_170800.jpg)

Brancher le câble USB au PC hôte. Ouvrir un sixième terminal et lancer 
   
    sudo chmod 777 /dev/ttyACM0

Cette commande permet d'avoir les accès "all" en lecture et écriture sur le bus relié au Hokuyo. Lancer ensuite 

    roslaunch pepper_nav_custom pepper_gmapping_hokyuo.launch

Le nuage de points généré par le laser Hokuyo est disponible sous Rviz avec le topic /scan.

La carte est visualisable sur RViz avec le topic /map. 

# Piloter le pepper et générer la carte

Ouvrir un septième terminal et lancer 

    roslaunch pepper_teleop keyboard_teleop.launch

Cela va permettre de téléopérer le pepper avec les touches clavier (i: avancer, j: tourner à gauche, l: tourner à droite, ...). 

Se balader dans l'environnement pour réaliser la carte.

:warning: Il peut y avoir beaucoup de latence, et les sécurités sont désactivées, donc il faut faire très attention aux obstacles lors du pilotage de celui-ci. 

# Sauvegarde de la carte 

Un fois que la carte est complète, couper les nœuds de téléopération. La commande suivante permet de sauvegarder la carte sous ~/<current_ros_workspace>/filename.pgm et ~/<current_ros_workspace>/filename.yaml

   rosrun map_server map_saver -f filename

# Chargement et Modification de la carte

Une fois que la carte a été sauvegardé on peut la modifier avec un outil graphique (ex: Gimp) pour supprimer les artefacts. Code couleur Noir: Obstacle, Gris: Inconnu, Blanc: Libre.

Pour charger la carte il suffit de lancer 

    rosrun map_server map_server filename.yaml

# Ajouts de points d'intérêts

Avec une carte chargée et affichée sous RViz, il est possible d'enregistrer des points d'intérêt qui seront par la suite utilisés par la navigation du Pepper pour ses missions. Lancer le nœud suivant 

    rosrun map_manager MapTools.py

Sur Rviz ajouter des points avec le bouton en haut "2D Navgoal". Les points seront enregistrés sous ~/<current_ros_workspace>/data/world_mng/interest_points. Ils peuvent être modifiés à la main pour être renommés, ajouter l'angle de tête et autres...

Il est possible de visualiser les points d'intérêts sous RViz sous forme de TF avec le nœud MapManager.py 

    rosrun map_manager MapManager.py
    rosservice call /activate_InterestPointTF "isActivated: true"

# Tips
* Laser not planar
```
Laser has to be mounted planar! Z-coordinate has to be ...
```

Only move the robot, the message disappears.


* hokuyo permission denied
```
Exception thrown while opening Hokuyo.
Failed to open port: /dev/ttyACM0. Permission denied (errno = 13)...
```

Set permission on /dev/ttyACM0

```
sudo chmod 777 /dev/ttyACM0
```

* If the hokuyo does not work due to bad frame Id:

check pepper_gmapping_hokyuo.launch and especially the hokuyo frame id: 
```
<node name="hokuyo" pkg="hokuyo_node" type="hokuyo_node" respawn="false" output="screen">
    <param name="calibrate_time" type="bool" value="false"/>
    <param name="frameid" value="HokuyoLaser_frame"/>
    <param name="port" type="string" value="/dev/ttyACM0"/>
    <param name="intensity" type="bool" value="false"/>
  </node>
```


 
   