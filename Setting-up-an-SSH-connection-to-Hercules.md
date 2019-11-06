Secure Shell (SSH) is a network protocol for making a secure connection to another computer for accessing shell terminals and transferring files. This is much easier and quicker than physically moving data on hard drives, accessing Hercules in-person, or configuring other software that achieves the same goal.

# SSH client connection
An SSH client allows you to connect to your command shell on Hercules over the network so you can run Abaqus or other command-line operations. To do this you must
1. install an SSH client
2. configure the client to connect to Hercules
3. log in via SSH
4. run the desired commands
5. logout of Hercules and close the SSH connection.

## Install an SSH client
If you use Windows, the most widespread and easy to use shell client is PuTTY. Most of the group's documentation assumes you use PuTTY.

Download and install the latest version of PuTTY from the [download PuTTY webpage](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html).

## Configure the SSH client
Open PuTTY by double-clicking the desktop shortcut or the Windows program menu.

| IP Address | Port|
| --- | --- |
| 10.2.28.30 | 22 |

To configure PuTTY simply type Hercules's IP address in the "Host Name (or IP address)" box, ensure the port is set correctly in the "Port" box, and click the "Open" button.

You can save these settings so you don't have to type the IP address each time you open PuTTY by typing a descriptive name in the box labeled "Saved Sessions" and clicking the "Save" button to the right of the list of saved sessions. Then, to initiate an SSH connection to Hercules, just double-click on the name in the list.

## Logging in and out of Hercules
Once the SSH connection is established, you must log in to Hercules with the user name and password created for you on the system.

PuTTY will prompt you to type this information in a terminal window. There is a delay of several seconds after entering your user name before you are prompted to provide your password. The terminal will provide no feedback as you type your password (no stars or dots will appear for the characters you type), but it is working. Just press enter when you are done typing your password and you will have access to a command prompt, just like if you opened a terminal while sitting at Hercules.

To log out of the system and close PuTTY, simply type `exit` or `logout` at the command prompt.

# SSH file transfer
SSH also allows us to easily transfer files to and from Hercules over the network.

## Install WinFSP and SSHFS-Win
For Windows, we recommend using WinFSP with the SSHFS-Win filesystem to create a seamless experience when navigating both local and remote filesystems. Other file transfer programs similar to traditional FTP clients work equally well.

Download the latest stable versions of WinFSP and SSHFS-Win from GitHub.

| WinFSP | SSHFS-Win |
|---|---|
| [WinFSP Releases](https://github.com/billziss-gh/winfsp/releases) | [SSHFS-Win Releases](https://github.com/billziss-gh/sshfs-win/releases) |

Download the .msi installers for each.