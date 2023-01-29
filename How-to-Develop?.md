To develop features or fixes for fishy you can fork and clone these repositories.
In order to test your code locally you can:

## Setup Guide

### Option 1 (RECOMMENDED):
If you are using **pycharms**, you can run `__main__.py` script with `--text-server` argument

OR

### Option 2:
Run `pip install -r requirements.txt` to install dependencies

and then run `python fishy/__main__.py --test-server` to run the bot

OR

### Option 3:
Install it with pip. Other versions of fishy may be uninstalled first.
Install the local git repository via pip, in your CLI go to the root of the repository directory and execute:

`pip install -e .`

Fishy is auto-updating, so this installation will be overwritten when the version does not match.
To avoid auto-updating always set the version number to the current version on pypi in [fishy/\_\_init\_\_.py](https://github.com/fishyboteso/fishyboteso/blob/master/fishy/__init__.py#L2), but don't include this change in your commits.

Please use verbose commit messages and explain your PRs as objectively as you can.


Executing a development branch is best done using the test-server aka backend by adding the flag `--test-server`:

`python -m fishy --test-server`

---

## Resources

### Diagrams

- [Architecture Diagram](https://miro.com/app/board/uXjVPv_4x1k=/?share_link_id=74332802118)
