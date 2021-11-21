1. Try running the bot as admin.
- Either right click the Shortcut and select "Run as administrator"
- Or right click the windows logo in your task bar and select Windows PowerShell (Admin) and execute `python -m fishy`

***
2. When you see a long errormessage after installing fishy ending with following error message:  
`  File "C:\Users\<username>\AppData\Local\Programs\Python\Python37\lib\ctypes\__init__.py", line 356, in __init__`  
`    self._handle = _dlopen(self._name, mode)`  
`OSError: [WinError 126] The specified module could not be found`  
You might have to install the Microsoft Visual C runtime DLL for pyzbar.  
You can get this from https://www.microsoft.com/en-US/download/details.aspx?id=40784

***

3. Lost your fishy shortcut?
- Either run fishy from powershell (see 2) and after the bot started go into "File > Create Shortcut" to create another shortcut.
- Or create a new shortcut (right click -> new -> Shortcut), then enter `python -m fishy` as location and on next page `fishy` as name.

***

4. If the F9-hotkey to start fishy engine does not work, you probably started fishy before ESO. Start ESO first or
restart fishy by following Debug > Restart from the top menu.
If f9 is pressed with fishy reading the hotkey, it will always ring a bell. No audio bell -> f9 is not working.

![restart](https://user-images.githubusercontent.com/1882648/104854878-81ab5880-5909-11eb-8444-75515ef68e60.png)

***

5. Sometimes, when looking directly at a fishing hole, the fishy engine won't start fishing and print an error.
Instead look somewhere else before starting fishy engine.

***

6. You have been logged into discord notifications **and** fishy will not start fishing, repeatedly prints "Hole depleted", "Fishing interrupted" and/or gives an error popup to have a look at #read-me-first? Try to logout, restart fishy and login again.

***

7. Fishy suddenly became slow for no obvious reason and reinstalling does not work? Backup and Delete the config file (by default in `C:\Users\<User>\Documents\fishy_config.json`) Losing the config file might lead to loosing the fishes count in the leaderboards. Make sure you have linked your discord id with fishy by logging in fishy via discord.

***

8. Fishy froze and you closed the window but it seems to still draw performance? Maybe there is a rogue subprocess still alive. Kill all python processes from taskmanager. This is a known issue but takes us more time to fix properly.

***

9. If fishy is not working sometimes, or some states do not work, or fishy is stopping after the first fish, reset the FishyQR Add-On to defaults.

![defaultCol](https://user-images.githubusercontent.com/1882648/116576484-e403f400-a90f-11eb-9b1b-6e5057a9fe50.png)

***

10. You want to install something with pip but it says `SyntaxError: invalid Syntax`? You are in python console.
Instead open the Command Line by typing: `ctrl+r` and entering `cmd` or `powershell` and run your command there.

![powershell](https://user-images.githubusercontent.com/1882648/104855055-c4b9fb80-590a-11eb-8f84-49593df3026b.png)

***

11. Fishy is playing a beeping noise on certain user interaction. If you find this too loud you can reduce fishy volume from your windows mixer.
Right click the Volume icon and Open Volume Mixer:

![winvol1](https://user-images.githubusercontent.com/1882648/117443147-ff868480-af37-11eb-8ed4-96e38761730e.png)
![winvol2](https://user-images.githubusercontent.com/1882648/117443170-090fec80-af38-11eb-8410-985bf02d8c84.png)

***

12. If you change your action and loot keys in ESO, you will have to change them in fishy, too.  
![keybinds](https://user-images.githubusercontent.com/1882648/121241790-1bb17480-c89c-11eb-97ce-ee506101c629.png)

***

## If it is still not working:

* Take a screenshot, while looking at a fishing hole and come to our [discord channel](https://discord.gg/RHAMJY97) for help.

* Capture the pixel values from the game for 10s and share the info:  
![grafik](https://user-images.githubusercontent.com/1882648/121242972-74cdd800-c89d-11eb-9232-666e9355e2c5.png)  
_(Start the game, Start fishy, Start the engine (f9), select Check pixelval, tab into the game and fish by hand)_

* Start fishy from command line with `python -u -m fishy` and see if any errors come up and share them with us.