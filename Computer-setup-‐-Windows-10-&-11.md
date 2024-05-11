**Windows 10 & 11**

You will need "ssh" and "scp" commands for remote login to Cypress, and a Unix-based CLI (terminal program).  Here's how to get set up in advance:

***

#### Check for SSH and SCP commands

1. Locate and open the command prompt program (your Windows-flavored terminal) by typing "cmd" into your Start Menu
1. Check that your computer has the "ssh" and "scp" commands. Windows 10 and 11 may have these pre-installed.
    1. Type  `where ssh` into the console, and hit enter.
    1. Type  `where scp` into the console, and hit enter.
    1. You should see the console output something *like* `C:\Windows\System32\OpenSSH\ssh.exe`

1. If your computer does not have these commands, install **OpenSSH Client**:
    1. Scroll to "Install OpenSSH for Windows" [in this link](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=gui) for instructions on how to install this through your system settings.  

        NOTE: You only need to install *OpenSSH Client*.
    1. Close any open command prompt terminals, open a new one, and retry the above commands (step 2).

***

AFTER confirming that you have working ssh and scp commands, install **Git Bash**, a terminal emulator that will give you access to Unix-like commands.  
        Computers with Windows operating systems do not ship with a Unix Shell installed. This program is a lightweight solution that is more than sufficient for this workshop.  It may not be what you ultimately use in your own work... but it's easy to uninstall!

#### Installing Git Bash- an emulation of the Unix-flavored BASH shell.  

Download the [Git for Windows installer](https://gitforwindows.org/), which includes 3 programs, including Git Bash. 
    (These instructions were adapted from http://software-carpentry.org/)
1. Run the installer and follow the configuration settings below.  Deviations from defaults are in **bold**:
    1. Click on "Next" four times; no changes to make to Information, location, components, and start menu screens.
    1. **From the dropdown menu, "Choosing the default editor used by Git", select "Use the Nano editor by default" (NOTE: you will need to scroll up to find it).**
    1. On the screen that says "Adjusting the name of the initial branch in new repositories", ensure that "Let Git decide" is selected. 
    1. Ensure that "Git from the command line and also from 3rd-party software" is selected. 
    1. **Select "Use external OpenSSH".**
    1. Ensure that "Use the native Windows Secure Channel Library" is selected.
    1. **Ensure that "Checkout Windows-style, commit Unix-style line endings" is selected.**
    1. **Ensure that "Use Windows' default console window" is selected.**
    1. Ensure that "Default (fast-forward or merge) is selected.
    1. Ensure that "Git Credential Manager" is selected.
    1. Ensure that "Enable file system caching" is selected.
    1. Click "Install".
    1. Click "Finish".

***

#### Check that your assigned login credentials work
You should have received a unique temporary user ID and password for this workshop.

1. Login using the ssh command like this: `ssh [TemporaryUserID]@cypress.tulane.edu`, hit enter.
1. You will probably get a message that looks like this:
 <img src="https://github.com/JessicaMBlanton/CmdLine_and_Cypress_workshop/blob/main/pics/Screenshot_sshAuth.png"  width="500">

3. Accept by typing `yes`, hit enter.
1. Enter your temporary password when prompted (for security the cursor will not show what you type), hit enter.
 <img src="https://github.com/JessicaMBlanton/CmdLine_and_Cypress_workshop/blob/main/pics/Screenshot_sshPass.png"  width="500">

5. Notice that your prompt has changed to a Cypress address.
 <img src="https://github.com/JessicaMBlanton/CmdLine_and_Cypress_workshop/blob/main/pics/Screenshot_sshCypress.png"  width="500">

6. Disconnect by typing `exit`, hit enter.

*** 
After all of this, you get something like:

 `Error msg: Unable to negotiate with xx.xx.xx.xx port 22: no matching host key type found. Their offer: ssh-rsa,ssh-dss`

We can resolve that before the workshop! Check out the Cypress wiki, email, and/or come by before the workshop, Tidewater 1204, as early as 9am day-of.  Some things are best done in person :)


