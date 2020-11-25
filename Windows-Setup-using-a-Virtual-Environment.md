# Download and Install Python

### Download Python
Go to https://www.python.org/downloads/ and click the Download Python button.

![Python Download](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/PythonDownload.png)

### Install Python
Run the Python Installer using the default options

![Python Installer](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/PythonInstaller.png)

# Create a Virtual Environment

### Open Windows Command Prompt
Click search, then type "cmd" into the box, then select "Command Prompt"

![Run Command Prompt](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/RunCommandPrompt.png)

### Create a Virtual Environment
Within the command prompt window type the following command:
```
py -3 -m venv %HOMEPATH%\dds
```

![Create Virtual Environment](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/WindowsPythonVirtualEnv.png)

If you receive a "Command Not Found" error for the above command use this command instead:
```
python3 -m venv %HOMEPATH%\dds
```

# Create a Shortcut to the Virtual Environment

### Create a Desktop Shortcut

![Create Shortcut](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/CreateShortcut.png)

### Enter Location
Setup the shortcut to activate the virtual environment

```
C:\Windows\System32\cmd.exe /K %HOMEPATH%\dds\Scripts\activate
```

![Enter Location](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/EnterLocation.png)

### Name Shortcut

![Name Shortcut](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/NameShortcut.png)

### Open Shortcut Properties

![Shortcut Properties](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/ShortcutProperties.png)

### Set Start In

![Set Start In](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/SetStartIn.png)

# Install DDS

## Install DDS
Double-click your shortcut 
```
pip3 install --upgrade DukeDSClient
```
![Install DukeDSClient](https://github.com/Duke-GCB/DukeDSClient/raw/add-images-for-wiki/docs/images/windows/InstallDDS.png)




