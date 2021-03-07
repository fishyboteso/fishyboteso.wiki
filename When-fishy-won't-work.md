1. The Provision Chalutier Add-On has a gap to the game window border.
The Add-On is used to determine the fishing states.
It needs to be exactly at the top-left-pixel of the game window, so that fishy can read the color of the bar above the icon.
Else fishy can not know the fishing state and won't work. Move it a little closer to the border.

![notcorrect](https://user-images.githubusercontent.com/1882648/104854786-047fe380-5909-11eb-83a5-34fc4d8b3381.jpg)
![correct](https://user-images.githubusercontent.com/1882648/104854813-25e0cf80-5909-11eb-9cb6-1394f2cbc3c7.jpg)

***

2. If the F9-hotkey to start fishy engine does not work, you probably started fishy before ESO. Start ESO first or
restart fishy by following Debug > Restart from the top menu.
If f9 is pressed with fishy reading the hotkey, it will always ring a bell. No audio bell -> f9 is not working.

![restart](https://user-images.githubusercontent.com/1882648/104854878-81ab5880-5909-11eb-8444-75515ef68e60.png)

***

3. Sometimes, when looking directly at a fishing hole, the fishy engine won't start fishing and give an error popup.
Instead look somewhere else before starting fishy engine.

***

4. Fishy is most robust in windowed (fullscreen) mode. Setup both your game and fishy to it if you get an error popup.
![fullscreen](https://user-images.githubusercontent.com/1882648/105420532-cfdd9600-5c40-11eb-976b-9eb20cd849d6.png)
![fishy_config](https://user-images.githubusercontent.com/1882648/105420803-4c707480-5c41-11eb-8bf2-194356492f44.png)

***

5. You have been logged into discord notifications **and** fishy will not start fishing, repeatedly prints "Hole depleted", "Fishing interrupted" and/or gives an error popup to have a look at #read-me-first? Try to logout, restart fishy and login again.

***

6. Fishy suddenly became slow for no obvious reason and reinstalling does not work? Delete the config file (by default in `C:\Users\<User>\Documents\fishy_config.json`).

***

7. Fishy froze and you closed the window but it seems to still draw performance? Maybe there is a rogue subprocess still alive. Kill all python processes from taskmanager. This is a known issue, but takes us more time to fix properly.

***

8. There is a white blob above the fishy icon? LibMainMenu - used by addons like Harvest Map or pChat - has a bug (see picture), I hope they fix that soon. Until then you can reload your user interface by writing: `/reloadui` to the game chat. In most cases it disappears; sometimes you have to reload more than once.

![grafik](https://user-images.githubusercontent.com/1882648/105896614-531f3300-6017-11eb-92f7-e85de2fbd7f6.png)

***

9. You want to install something with pip but it says `SyntaxError: invalid Syntax`? You are in python console.
Instead open the Command Line by typing: `ctrl+r` and entering `cmd` or `powershell` and run your command there.

![powershell](https://user-images.githubusercontent.com/1882648/104855055-c4b9fb80-590a-11eb-8f84-49593df3026b.png)
