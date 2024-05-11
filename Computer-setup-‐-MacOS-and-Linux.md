**MacOS and Linux**

You will need "ssh" and "scp" commands for remote login to Cypress, and a Unix-based CLI (terminal program).  Here's how to get set up in advance:

1. Locate your terminal program- the command line interface:
    * MacOS - open the "Terminal" program in your applications
    * Linux - search for and open the "Terminal" program

1. Check that your computer has the "ssh" and "scp" commands 
    (Mac and Linux have ssh and scp commands pre-installed)
    * Type `which ssh`  into the console, and hit enter.
    * Type `which scp`  into the console, and hit enter.
    * You should see something *like* `/usr/bin/ssh` & `/usr/bin/scp`

<img src="https://github.com/JessicaMBlanton/CmdLine_and_Cypress_workshop/blob/main/pics/Screenshot_whichssh.png"  width="500">


***

## Check that your assigned login credentials work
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

