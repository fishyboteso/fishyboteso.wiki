## How to install test branch?
- Backup your fishy config file from `Documents` folder
- Uninstall current version of fishy by running this command `pip uninstall fishy`
- Install [Git](https://git-scm.com/downloads)
- Goto [here](https://github.com/fishyboteso/fishyboteso/branches) and click on the branch you want to test (if you don't know which one, ask the dev)
![image](https://user-images.githubusercontent.com/10076396/162525865-f474cc98-3fc3-4464-9b6b-2014041abed6.png)
- Click on 1 then copy the link 2 as shown in the picture above
- Run the command `pip install git+<copied-link>` and replace `<copied-link>` with the link you copied
- (OPTIONAL) To connect to test server use the following command `python -m fishy --test-server`

## How to go back to release version?
- Run `pip uninstall fishy` to remove test branch
- If you have used the test server, replace the fishy config with the one you have backed up
- `pip install fishy` to go back to the release version of fishy

## Note
- Test server is a bit slow on first launch, so fishy might take some more time to load, and might even crash sometimes. To avoid this wake the test server by visiting [this link](https://fishyeso-test.herokuapp.com/) before launching fishy
- Config is overridden when test server is connected after using release branch, so better back up the config file first.