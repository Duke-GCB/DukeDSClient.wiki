# Overview

The most reliable way to install DukeDSClient on Windows is using a [python virtual environment](https://docs.python.org/3/tutorial/venv.html).

__Steps__
- Download and Install Python
- Create a Virtual Environment
- Create a Shortcut to the Virtual Environment
- Install DukeDSClient in the Virtual Environment


## Download and Install Python

### Download Python

![Python Download](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/PythonDownload.png)

Go to https://www.python.org/downloads/ and click the Download Python button.

### Install Python

![Python Installer](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/PythonInstaller.png)

Run the Python Installer using the default options.

## Create a Virtual Environment

### Open Windows Command Prompt

![Run Command Prompt](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/RunCommandPrompt.png)

- Click search in the taskbar
- Type "cmd" into the box
- Select the "Command Prompt" App

### Create a Virtual Environment

Within the command prompt window type the following command to create a virtual environment named __dds__:
```
py -3 -m venv %HOMEPATH%\dds
```

If you receive a __Command Not Found__ error for the above command use this command instead:
```
python3 -m venv %HOMEPATH%\dds
```
Close the terminal

## Create a Shortcut to the Virtual Environment

The shortcut will activate the virtual environment and setup unicode support for the command prompt.

- Right-click on your desktop, choose New -> Shortcut
- Enter `C:\Windows\System32\cmd.exe /K %HOMEPATH%\dds\Scripts\activate && CHCP 65001 && set PYTHONIOENCODING=UTF-8` for the shortcut location
- Click Next
- Enter `DukeDSClient-Terminal` for the shortcut name
- Click __Finish__
- Right-Click the __DukeDSClient-Terminal__ shortcut
- Click __Properties__
- Enter `%HOMEPATH%` in the __Start In__ field

## Install DukeDSClient in the Virtual Environment

Double-click your __DukeDSClient-Terminal__ desktop shortcut.

In the Command Prompt window install DukeDSClient using the following command:
```
pip3 install --upgrade DukeDSClient
```




