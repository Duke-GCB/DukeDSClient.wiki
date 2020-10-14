### Getting an Agent Key and a User Key:
DukeDSClient requires a config file containing an __agent_key__ and a __user_key__.
This requires a [Duke NetID](https://oit.duke.edu/email-accounts/netid/).

## Steps To Create your Agent and User Keys
Go to the [Duke Data Service Portal](https://dataservice.duke.edu).
####  1. Click login
####  2. Click top left menu button
![Top Left Menu Button](images/TopLeftMenuButton.png?raw=true "Top Left Menu Button")
####  3. Click 'Software Agents'
![Top Left Menu](images/TopLeftMenu.png?raw=true "Top Left Menu")
####  4. Click 'ADD NEW AGENT' button
![Add Agent Button](images/AddAgentButton.png?raw=true "Add Agent Button")
####  5. Fill in data for a new agent and click 'SUBMIT'.
![Create Agent](images/NewSoftwareAgent.png?raw=true "Create Agent")

Pick a descriptive name for your software agent as it will be associated with the projects you upload.
####  6. Click 'CREDENTIALS' on the software agent you just created.
![Click Agent](images/ClickCredentials.png?raw=true "Click CREDENTIALS")
####  7. Click 'COPY CREDENTIALS TO CLIPBOARD'.
![Key Menu Button](images/CopyCredentials.png?raw=true "Key Menu Button")

You how have your user and agent key in your clipboard.

Create a file at ~/.ddsclient (do not add `.txt` or any other extension) and paste your clipboard contents into it.
It should look similar to this:
```
{
    "agent_key": "<AGENT_KEY>",
    "user_key": "<USER_KEY>",
    "api_token": "<API_TOKEN"
}
```

If you need help creating the `.ddsclient` config file we have the following guides:
- [Creating the ddsclient config file on a Mac](https://github.com/Duke-GCB/DukeDSClient/wiki/Mac-Specific-Setup#create-your-config-file)
- [Creating the ddsclient config file on a Windows Computer](https://github.com/Duke-GCB/DukeDSClient/wiki/Windows-Specific-Setup#create-your-config-file)

## Linux/Mac config file permissions
If you are using Linux or Mac you will need to limit permissions of your config file.
To do so run the following command:
```
chmod 600 ~/.ddsclient
```

## Use ddsclient
You should be able to now use ddsclient: [README.md](../blob/master/README.md#usage)

## Custom url configuration
If you are working with the uatest or dev servers you will need to add the appropriate url to ~/.ddsclient.

```
{
    "url": "https://apidev.dataservice.duke.edu/api/v1",
    "agent_key": "<AGENT_KEY>",
    "user_key": "<USER_KEY>",
    "api_token": "<API_TOKEN"    
}
```            