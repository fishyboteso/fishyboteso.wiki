### Participate

There are several ways you can help the development of fishy.
* If you find bugs or want to request features then raise an issue or chat with us on [Discord](https://discord.gg/V6e2fpc)
* If you like to add features simply open a PR
* If you play ESO in languages other than english or german, you can help with translating [FishermansFriend](https://github.com/fishyboteso/FishermansFriend)
* If you want you can support us financially via [PayPal](https://www.paypal.me/AdamSaudagar) or [Patreon](https://www.patreon.com/AdamSaudagar)

### Developing for fishy
To develop features or fixes for fishy you can fork and clone these repositories.
In order to test your code locally you should install it with pip. Other versions of fishy may be uninstalled first.
Install the local git repository via pip, in your CLI go to the root of the repository directory and execute:

`pip install -e .`

Fishy is auto-updating, so this installation will be overwritten when the version does not match.
To avoid auto-updating always set the version number to the current version on pypi in [fishy/\_\_init\_\_.py](https://github.com/fishyboteso/fishyboteso/blob/master/fishy/__init__.py#L2), but don't include this change in your commits.

Please use verbose commit messages and explain your PRs as objectively as you can.


Executing a development branch is best done using the test-server aka backend by adding the flag `--test-server`:

`python -m fishy --test-server`