1. The Provision Chalutier Add-On has a gap to the game window border.
The Add-On that is used to determine the fishing states needs to be exactly in the top left of the game window.
Fishy is reading the color of the bar above the icon. This bar must be at the top, left pixel of the game window or
fishy will not know the fishing state and can't work. Move it a little closer to the border.

![notcorrect](https://user-images.githubusercontent.com/1882648/104854786-047fe380-5909-11eb-83a5-34fc4d8b3381.jpg)
![correct](https://user-images.githubusercontent.com/1882648/104854813-25e0cf80-5909-11eb-9cb6-1394f2cbc3c7.jpg)

***

2. If the hotkey F9 to start fishy does not work you probably started fishy before ESO. Start Eso first and
restart fishy by following Debug > Restart from the top menu.

![restart](https://user-images.githubusercontent.com/1882648/104854878-81ab5880-5909-11eb-8444-75515ef68e60.png)

***

3. Sometimes it won't start fishing and give an error popup, when looking directly at a fishing hole and starting fishy engine.
Instead look somewhere else first and start fishing again.

***

4. You want to install something with pip but it says `SyntaxError: invalid Syntax`? You are in python console.
Open the Command Line by typing: `ctrl+r` and entering `cmd` or `powershell` and run your command there.

![powershell](https://user-images.githubusercontent.com/1882648/104855055-c4b9fb80-590a-11eb-8f84-49593df3026b.png)

***

5. Fishy suddenly became slow for no obvious reason and reinstalling does not work? Delete the config file (by default in `C:\Users\<User>\Documents\fishy_config.json`).

***

6. Fishy froze and you closed the window but it seems to still draw performance? Maybe there is a rogue subprocess still alive. Kill all python processes from taskmanager. This is a known issue, but takes us more time to fix properly.
