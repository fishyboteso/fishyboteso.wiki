### Participate
There are several ways you can help the development of fishy:
* If you find bugs or want to request features then raise an issue or chat with us on [Discord](https://discord.gg/V6e2fpc)
* If you play ESO in languages other than english or german, you can help with translating [FishermansFriend](https://github.com/fishyboteso/FishermansFriend)
* If you want you can support us financially via [PayPal](https://www.paypal.me/AdamSaudagar) or [Patreon](https://www.patreon.com/AdamSaudagar)

***

### Developing for fishy

To develop features or fixes for fishy you can fork and clone these repositories.
In order to test your code locally you can:

### Option 1:
Run `pip install -r requirements.txt` to install dependencies

and then run `python fishy/__main__.py --test-server` to run the bot

OR

### Option 2:
Install it with pip. Other versions of fishy may be uninstalled first.
Install the local git repository via pip, in your CLI go to the root of the repository directory and execute:

`pip install -e .`

Fishy is auto-updating, so this installation will be overwritten when the version does not match.
To avoid auto-updating always set the version number to the current version on pypi in [fishy/\_\_init\_\_.py](https://github.com/fishyboteso/fishyboteso/blob/master/fishy/__init__.py#L2), but don't include this change in your commits.

Please use verbose commit messages and explain your PRs as objectively as you can.


Executing a development branch is best done using the test-server aka backend by adding the flag `--test-server`:

`python -m fishy --test-server`

OR

### Option 3:
If you are using pycharms, you can run `__main__.py` script with `--text-server` argument

***

### Developing Add-Ons
There is not much to say about that except that you can clone Add-Ons directly to the ESO Addon folder and you can see the changes live.

Also use [ReloadUiButton](https://www.esoui.com/downloads/info1474-ReloadUiButton.html) to quickle make changes happen, [LibDebugLogger](https://www.esoui.com/downloads/info2275-LibDebugLogger.html) for "printf debugging" and [DebugLogViewer](https://www.esoui.com/downloads/info2389-DebugLogViewer.html) to log these debug messages nicely.