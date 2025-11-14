Home Assistant can make use of [packages](https://www.home-assistant.io/docs/configuration/packages/) which allows to easily add devices and keep all sensors in the same file. I have used this to add the various Ecowitt devices and it makes it easy to just add a file when you buy a new device.

To do this one can use the add-on File-Editor which is included with Home Assistant.
< insert link to how to install File-Editor add-on here >

We need to tell Home Assistant to use packages which is doen by adding a line to the main **configuration.yaml** file and create a folder to store the device related files. We need to restart Home Assistant to make it aware of this folder.

## add 'packages' to configuration.yaml
- open the File-Editor from the left hand toolbar icon
- click on the folder icon at the top-left
- click on the configuration.yaml file to open it in the File Editor
- find the line with "homeassistant:"
- create a blank new line below this by pressing <enter>
- add the following text without exclamation marks: "  packages: !include_dir_named packages"
  note: in front of packages are two (2) spaces !
- if done correctly a green V will appear just above the editor window on the right
- the save icon on the top right will be highlighted in red to indicate unsaved work
- click the save icon

## add the folder to store the seperate files
- click on the folder icon at the top-left
- click on the +-folder sign on the toolbar in the opened window
- type the name "packages" here without the exclamation marks
- click OK
- the new folder will appear in the list

## restart Home Assistant
- we can click on the COGwheel on the top right
- near the bottom of the opened list is the 'Restart Home Assistant" option we need to click


That's it, we now have a place for Home Assistant to keep the Ecowitt Device files and these will be loaded on every start of Home Assistant. We can also reload them by going to the Developer Tools (the hammer button near the bottom of the sidebar) and in the "YAML configuration reloading" section clicking the 'All YAML configuration'. Both options will reload all yaml-files available including the ones in the packages folder.










