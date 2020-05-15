## Creating an Account
Novo-G uses your UF GatorLink username and password for authentication. If you do not have a UF GatorLink account, please contact the SHREC faculty member acting as your sponsor. If you do have an an active GatorLink account, contact your SHREC group leader.

*Note about using this guide:* This guide acts only as a high-level overview and is not designed as a step-by-step guide to using Novo-G. For more specific instructions, visit the topic's respective page. Otherwise, Google is your friend.

## Connecting to Novo-G
To work on Novo-G you will have to connect to it from your local computer via SSH (terminal session).  This must be done either on UF's wifi on campus or using UF's VPN (more info [here](https://it.ufl.edu/ict/documentation/network-infrastructure/vpn/)).

*Note about using this guide:* For any given command, \<username> should be replaced with the GatorLink username. \<server> should be replaced with a server name specified below.

For example, if you are referencing the command ssh \<username>@\<server>.hcs.ufl.edu, your GatorLink username is smith, and the server you wished to use is shrec1, you would use the command:<br/>
```
ssh smith@ece-b312-shrec1.hcs.ufl.edu
```
While the servers are being worked on, only a few servers are available for use. Those servers are:
```
* ece-b312-shrec0
* ece-b312-shrec1
* ece-b312-shrec2
* ece-b312-shrec3
```

#### Connecting from Windows
<table style="border 2px solid black">
<tr>
<td>
<details>
<summary><i>Expand this section to view instructions for logging in with Windows.</i></summary>
<p>

Since Microsoft Windows does not come with a built-in SSH client, you must download a client from the web.

We recommend using x2Go.  However, if this is giving you trouble we include basic instructions to use Cygwin as your SSH client and to host your X11 server. If you'd like something to manage your session information, we recommend using PuTTY.

**x2go Installation**
* [Download x2go](https://code.x2go.org/releases/binary-win32/x2goclient/releases/4.1.2.0-2018.06.22/x2goclient-4.1.2.0-2018.06.22-setup.exe) to your local machine and launch the setup program
* Click on the Session Tab
* Click on New session
* Use the following settings:
![x2go settings](https://github.com/SHREC-UF/Novo-G/blob/master/x2go_settings.PNG)

You can change display settings if the size of the terminal or launched application is too big or too small.  Google it

**Cygwin Installation**
* [Download Cygwin](https://cygwin.com/install.html) to your local machine and launch the setup program
* Use all default settings until you reach the "Select Packages" page
* Change view to "Category" and use the search box to find packages. Click on the word "Skip" in the "New" column to change it to the version number you'd like to install. At minimum, install the following packages:
  * `openssh` in the "Net" category
  * `xinit` in the "X11" category
  * `xorg-server` in the "X11" category
* Click "Next" in the bottom right-hand corner, confirm the packages, and finish the install

*Note:* You can launch the setup program in the future to install new packages and update/remove existing packages.

**Setting up the Cygwin X11 server**
* To have the X11 server start automatically when you log in (recommended), you first need to navigate to the "Startup" folder located at `C:\Users\<username>\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`
* Right click the background of the folder and select New->Shortcut. For the location of the item, copy and paste the following and hit next:<br/>
```C:\cygwin64\bin\run.exe --quote /usr/bin/bash.exe -l -c "cd; exec /usr/bin/startxwin -- -nowgl -listen tcp"```
* Name the shortcut `XwinServer`

*Note:* This will start the X11 server automatically next time you log in. Until that time, it will not be running. You can either launch the server automatically or just restart your computer.

* In Windows, navigate to your cygwin .bashrc file located at ```C:\cygwin64\home\<username>\.bashrc```. Using a text editor, add the following line to the end of the file:
```
export DISPLAY=:0.0
```
**Using Cygwin**

Launch the Cygwin Terminal application and run
```
ssh -Y <username>@<server>.hcs.ufl.edu
```
Enter your password when the prompt appears. You are now connected and ready to work!

**PuTTY**
* [Download PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty) to your local machine and start the program
* Use `<server>.hcs.ufl.edu` for your "Host Name"
* On the left, expand the "SSH" tab and select "X11"
* Check the box next to "Enable X11 forwarding"
* For the box that is labeled "X authority file for local display", navigate to your Cygwin Xauthority file. It should be located in a path similar to `C:\cygwin64\home\<username>\.Xauthority`
* On the left, click on the "Session" tab and start the session by clicking "Open"
* At the login prompt, enter your username (this should be the same as your GatorLink username)
* Enter your password when prompted. You are now connected and ready to work!

*Note:* You can save your session by entering a name in the "Saved Sessions" box and clicking the "Save" button to the right.
</td>
</tr>
</table>
</p>
</details>

#### Connecting from Linux
<table style="border 2px solid black">
<tr>
<td>
<details>
<summary><i>Expand this section to view instructions for logging in with Linux/Unix.</i></summary>
<p>

Open a terminal and run
```
ssh <username>@<server>.hcs.ufl.edu
```
Enter your password when the prompt appears. You are now connected and ready to work!
</td>
</tr>
</table>
</p>
</details>

#### Connecting from MacOS X
<table style="border 2px solid black">
<tr>
<td>
<details>
<summary><i>Expand this section to view instructions for logging in with OS X.</i></summary>
<p>

For OS X users, connection instructions are very similar to those for Linux users.

**Terminal**, the terminal emulation application for OS X, is located in the folder Applications/Utilities.

Start the terminal application and run
```
ssh <username>@<server>.hcs.ufl.edu
```
Enter your password when the prompt appears. You are now connected and ready to work!
</td>
</tr>
</table>
</p>
</details>

## Transferring Data
#### SFTP
SFTP, or secure file transfer, works well for small to medium data transfers and is appropriate for both small and large data files.

If you would like to use a Graphical User Interface, we recommend:
* [FileZilla](https://filezilla-project.org/download.php?show_all=1) for Windows or MacOS X
* [WinSCP](http://winscp.net/eng/index.php) for Windows. If you wish to open files with WinSCP, you can choose to open files in something other than the default editor by clicking the option tab, preferences, editors, Add.  Then either specify an external editor to use (for example notepad++) or use the associated application with your windows machine (like open csv using excel). Feel free to specify a file type and press ok.  Make sure to double check the editor preference order.
* [Cyberduck](http://cyberduck.ch/) for MacOS X

After you have chosen and downloaded a client, configure the client to connect to `<server>.hcs.ufl.edu`, specifying port number 22. Use your username and password to log in.
## Editing your files
Several methods exist for editing your files on the cluster.
#### Native Editors
* **vim** - The visual editor improved (vim) is the traditional Unix editor; however, it is not necessarily the most intuitive editor. [View a tutorial for using vim](https://www.openvim.com/)
* **emacs** - Emacs is a much heavier duty editor, but again has the problem of having commands that are non-intuitive. [View a tutorial for using emacs](https://www.gnu.org/software/emacs/tour/)
* **code** - VS Code is code editor with development features typically found in an IDE. Code provides comprehensive editing and debugging support, an extensibility model, and lightweight integration with existing tools. [View a tutorial for using VS code](https://code.visualstudio.com/docs/introvideos/basics)

#### External Editors
You can also use your favorite file editor on your local machine, and then transfer the files to the cluster afterward. A caveat to this is that files created on Windows machines usually contain unprintable characters, which may be misinterpreted by Linux command interpreters (shells). If this happens, there is a utility called `dos2unix` that you can use to convert the text file from DOS/Windows formatting to Linux formatting.

## Using installed software
Access to installed software is provided through Environment Modules.

The following command can be used to browse the full list of available modules:
```
module avail
```

To load a module, use the following command:
```
module load <module_name>
```