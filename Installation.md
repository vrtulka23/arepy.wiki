The installation of the Arepy is very simple.
This module can be used for analysis of the Arepo files and snapshots. It is primarily written in Python (v3.7+) and could be directly used as a Python module. One can directly include it into the `$PYTHONPATH` variable through `.bashrc`:
```
export PYTHONPATH=$PYTHONPATH:$HOME/path/to/module/
```
It also uses Bash scripts so it can be directly operated from the terminal without any GUI.
Then, one needs to run the the installation shell script saved in the main directory:
```
sh install.sh
```
This will create a `.arepy` directory in the `$HOME` location of the current user. This directory includes the following files:

| file      | description                                          |
|-----------|------------------------------------------------------|
| run.sh    | shell script that is being used to control the Arepy |
| settings  | main settings of the environment and directories     |
| submitlog | log of the submitted jobs                            | 