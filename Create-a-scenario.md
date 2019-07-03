Scenarios are stored in the Google Drive of LyonTech, make sure you have access.

## Workflow 
![workflow](https://github.com/Robocup-Lyontech/robocup-main/blob/master/create_scenario_workflow.svg)


## In LyonTech's Google Drive

In the `/Sydney 2019 Scenarios/scenarios` folder.


1. Duplicate the file `~Template`
2. Set the global configuration (scenario name, stage time) in the `Meta` sheet.
3. Add your steps in the `Steps` sheet.
4. Add speeches for your steps in the `Speech` sheet.
5. If your scenario needs extra data add them in the `Variables` sheet.

## In the Scenario Data Generator repo

Once you created your scenario:

1. Launch the script generator.py: `python ./generator.py`
2. Move the generated JSONs where you want.

See the [repo](https://github.com/Elyspio/robocup_pepper-scenario_data_generator) for more explanation. 

