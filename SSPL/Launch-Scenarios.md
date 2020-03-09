# POUR SCÉNARIO RECEPTIONIST

## 1 - Dans un terminal :
```bash
ping <PEPPER_IP>
```

## 2 - Dans un autre terminal :
```bash
roscore
```

## 3 - Dans un autre terminal :
```bash
roslaunch pepper_bringup pepper_full.launch nao_ip:=<PEPPER_IP> roscore_ip:=localhost network_interface:=<NETWORK_INTERFACE>
```

## 4 - Dans un autre terminal :
```bash
cd <PATH_TO_SCENARIO_GENERATOR>
./generator.py
roslaunch general_mng Receptionist_2019.launch nao_ip:=<PEPPER_IP> jsons_data_folder:=<ABS_PATH_TO_YOUR_WORKSPACE>/src/robocup-main/robocup_pepper-scenario_data_generator/jsons pictures_folder:=<ABS_PATH_TO_YOUR_WORKSPACE>/data/pictures
```

## 5 - Dans un autre terminal :
```bash
rviz -d <CHEMIN VERS TON FICHIER RVIZ PEPPER>
```

## 6 - Dans un autre terminal :
```bash
cd <PATH_TO_ROBOCUP_PEPPER_HRI_PYTHON>
./deploy.py --ip <PEPPER_IP>
cd <PATH_TO_ROBOCUP_PEPPER_HRI_JS>
./deploy.sh <PEPPER_IP>
ssh nao@<PEPPER_IP>
```

### 7 - Dans la session ssh :
```bash
cd ~/.local/share/PackageManager/apps/R2019/python
./local_manager.py
```

# POUR SCÉNARIO GARBAGE

## Même étapes qu'avant mais pour la partie 4 :
```bash
cd <PATH_TO_SCENARIO_GENERATOR>
./generator.py
roslaunch general_mng Garbage_2019.launch nao_ip:=<PEPPER_IP> jsons_data_folder:=<ABS_PATH_TO_YOUR_WORKSPACE>/src/robocup-main/robocup_pepper-scenario_data_generator/jsons
```

# POUR FAIRE LE MAPPING DES POINTS D'INTÉRÊT :

## Dans un terminal :
```bash
cd <ABS_PATH_TO_YOUR_WORKSPACE>/src/robocup-main/robocup_pepper-navigation_mng/pepper_nav_custom/maps/robocup-2019/
rosrun map_server map_server robocup_2019_2_mod1.yaml
```

## Dans un autre terminal :
```bash
rosrun map_manager MapTools.py
```

## Dans un autre terminal :
```bash
rosrun map_manager MapManager.py
```

## Dans un autre terminal :
```bash
rosservice call /activate_InterestPointTF "isActivated: true"
```

## Dans un autre terminal :
```bash
rviz -d <ABS_PATH_TO_YOUR_WORKSPACE>/pepper.rviz
```