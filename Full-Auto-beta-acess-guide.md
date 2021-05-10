## Full auto beta is here!!!

First, make sure that semi fisher is working perfectly for you, full auto uses semi fisher for the actual fishing part.

If you have logged in via discord in Fishy client, you would be able to select Full Auto in the engine selection option. 

### Note:
- Full auto works best in the first-person mode. So better change the perspective if you are using 3rd person mode.
- It's better if you keep the game in windows mode and keep the fishy GUI visible so that you can view the messages it prints in the console.

Once you have selected that, press start to start the engine. before the engine starts it will install required addons, after which it'll shut down again saying FishyQR not found. After that you can, run '/reloadui' command in the game to reload the addons.

After u see the FishyQR addon, start the bot engine, there  you will be greeted with the following options:

1. Calibration
2. Test
3. Recording
4. Player

### 1. Calibration:

Before you can do anything, you need to calibrate the bot. for that just go to some open area, then press UP key the bot will move around and calculate some configuration which it'll use to operate. If you run into a wall or an NPC you have to calibrate again, find an open space with no obstruction in front of you.

### 2. Test (optional)

Now that calibration is done, you can go into the Test option, to make sure everything is working perfectly, press DOWN to enter test options, in it you can mark a position using the LEFT key and tell the bot to move there using the DOWN key. The bot should move from your current position to the target.

### 3. Recording

For the full auto to move from one hole to the next on its own, you will need to record the path yourself. (But don't worry those data files are shareable, so if your friend has recorded a path already, you can use it too)

To start recording, start the bot engine, then press the RIGHT key, then start moving, and when you look over a fishing hole press the LMB key to record the fishing hole. You only have to record the path one way, the bot will automatically loop when you play the path. Once you are done with recording hit the LEFT key again to stop the recording. A popup will open asking you where to save the recording, just give it a directory and press enter. It'll generate a &lt;yourpath&gt;.fishy which you'll use to replay the path.

### 4. Player

Now, you just have to go into config (gear icon next to start button) select the &lt;yourpath&gt;.fishy file. Start the engine, go near to where you started recording the path, and then hit the RIGHT key. The bot will automatically start moving around looking for holes, and fishing if it finds one. If you want to stop the bot hit the RIGHT key again, let it finish the action the bot is doing, then press f9 to stop the engine.

### Recording Forum

You can download and use a pre-recorded path from [this forum](https://github.com/fishyboteso/fishyboteso/issues/68), if you record a new path, create a post on that forum to share with others.

### DO NOT PANIC

When using player, if you try to use your computer without following the above steps, it'll feel like your mouse is moving on its own. If that happens, just press CTRL+SHIFT+ESC to open task manager, and end the python/fishy processes. That way fishy will be forced to close and it'll stop operating ur mouse/keyboard.
