# Configuring Selenium for Python 3 in Windows

Windows computers don't have any Python version installed, but Python 2.7 is [set to retire in January 1st, 2020](https://pythonclock.org). So it's better if you go to the [Python website](https://www.python.org/downloads/) and download the installer for Python 3.

## Install Python 3

After downloaded the installer, run it.

On the first screen, make sure you select the box **"Add Python 3.8 to PATH"** and then, click on **"Install Now"**.

Accept the request to make changes in the system and wait until the installer finishes. When it does, click on **"Close"**.

## Check the default Python version:

Open a terminal (CMD, Powershell, Git Bash or similar) and then type:

```bash
python --version
```


## Create a virtual environment using `virtualenv`

Make sure you have `virtualenv` installed:

```bash
pip install virtualenv
```

Go to your project folder and make a new environment:

```bash
virtualenv ./env
source env/Scripts/activate
```

## Install Selenium bindings

```bash
pip install selenium
```