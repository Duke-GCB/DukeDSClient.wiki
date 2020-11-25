# Overview

The most reliable way to install DukeDSClient on Windows is using a [python virtual environment](https://docs.python.org/3/tutorial/venv.html).

__Steps__
- Download and Install Python
- Create a Virtual Environment
- Create a Shortcut that activates the Virtual Environment
- Install DDS in the Virtual Environment


# Download and Install Python

## Download Python

![Python Download](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/PythonDownload.png)

Go to https://www.python.org/downloads/ and click the Download Python button.

## Install Python

![Python Installer](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/PythonInstaller.png)

Run the Python Installer using the default options

# Create a Virtual Environment

## Open Windows Command Prompt

![Run Command Prompt](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/RunCommandPrompt.png)

Click search, then type "cmd" into the box, then select "Command Prompt"

## Create a Virtual Environment

![Create Virtual Environment](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/WindowsPythonVirtualEnv.png)

Within the command prompt window type the following command:
```
py -3 -m venv %HOMEPATH%\dds
```

If you receive a __Command Not Found__ error for the above command use this command instead:
```
python3 -m venv %HOMEPATH%\dds
```

# Create a Shortcut to the Virtual Environment

## Create a Desktop Shortcut

![Create Shortcut](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/CreateShortcut.png)

Right-click on your desktop, choose New -> Shortcut

## Enter Shortcut Location

![Enter Location](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/EnterLocation.png)

Setup the shortcut location to activate the virtual environment

```
C:\Windows\System32\cmd.exe /K %HOMEPATH%\dds\Scripts\activate
```

Then Click Next

## Name Shortcut

![Name Shortcut](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/NameShortcut.png)

Enter the following for the shortcut name:

```
DukeDSClient-Terminal
```
Then Click __Finish__

## Open Shortcut Properties

![Shortcut Properties](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/ShortcutProperties.png)

## Set Start In

![Set Start In](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/SetStartIn.png)

# Install DDS

## Install DDS
Double-click your __DukeDSClient-Terminal__ desktop shortcut 

In the command prompt install DukeDSClient using the following command:
```
pip3 install --upgrade DukeDSClient
```
![Install DukeDSClient](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/InstallDDS.png)




