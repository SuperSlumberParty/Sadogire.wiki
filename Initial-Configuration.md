Sadogire configuration is done in the Config.py file, which is located in the "Variables" folder. There you should copy Config.py.example and only then make edits.

The file contains the following variables:
SECRET - Your Sadogire secret encryption key, which will be used to encrypt and decrypt messages to and from Starhook instances. (Default - TwinklingStar)
TOKEN - Your discord bot token, which you can find [here](https://discord.com/developers/applications)
OWNERID - Your discord account, which can be found by activating developer mode, right clicking on yourself and picking the "Copy ID" option.
LOGCHANNEL - Your discord channel ID, where Sadogire will send logging messages (Starting, errors, commands, etc.)
INPORT - ZMQ port bind, should be greater than 0 but less than 65535. (Default - 4446)
OWNERLEVEL - Permissions level that is assigned to the account, which is listed in the OWNERID variable
FILENAME - File name for saved lists, which can be found at the 'data' folder, which is created at startup.

You are **required to set the TOKEN variable** in order to have Sadogire to run at bare minimum.