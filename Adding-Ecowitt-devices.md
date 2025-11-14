For each Ecowitt device you want to use with MQTT we need to add a file to the packages folder created earlier. This can be done in two ways;

> [!TIP]
> Start with the Gateway file (either gw2000.yaml or gw3000.yaml)
> but read the section on the Gateway device file first (you need to make a change to it!)

## using the File Editor
- open the specific device file (gw2000.yaml) into a PC text editor like Notepad, Notepad++ or ...
- open the Home Assistant File Editor from the left hand toolbar
- go into the folder 'packages'
- select the folder icon and click on the 'new file' icon
- type the exact name of the device file you are adding including the extension (gw2000.yaml)
- click OK
- open the newly created file by clicking on it
- a completely blank file should open
- go back to the PC text editor and put the cursor somewhere inside the window
- type CTRL-A  (hold control key and tap the A), this selects all content
- type CTRL-C  (hold control key and tap the C), this copies all content
- now go back to the Home Assistant File Editor
- put the cursor on line 1
- type CTRL-V  (hold control key and tap the V), this pastes all content
- as you will see the green V icon will appear near the top and the red SAVE icon as well
- click the SAVE icon


## using the Samba add-on
If the Samba add-on is installed it will allow you to access the Home Assistant folder from your PC. By opening that drive and going into the packages folder we can just copy the desired device file over.

