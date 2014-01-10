# Accomplish the following with Ferret:
Contribution portal (bugs, requests, etc):
[https://github.com/crimsonmane/nightshade/issues](https://github.com/crimsonmane/nightshade/issues)

## Get popular software
* Plex Media Server - A media server if you have Roku
* PS3 Media Server - A media server if you have WDTV
* Wine - Run Windows programs on Linux. This is updated Wine, compared to what you'll find in the Repos
* Netflix-Desktop - Watch Netflix by running Firefox inside Wine
* Netflix/Pipelight - Watch Netflix properly
* Google Chrome - The proper web browser from Google (have you considered Chromium instead?)
* Handbrake - Best way to rip DVD's

## Get help diagnosing your Linux Mint
* Install Bumblebee for systems using Optimus Intel/NVIDIA hybrid/switchable video card
* Automatically checks if Medibuntu is in your sources, and prompts to remove it. Resolves update issue.
* Automatically checks for wifi issues - currently only BCM43xx (note: automatic detection currently disabled because the module will try to install the drivers all the time - run the wifi troubleshooter manaully)
* Boot Repair - a program to help resolve boot issues.
* Check your system for missing drivers (proprietary drivers) - currently it only opens your drivers dialogue; other modules will scan their respective areas for wrong drivers, such as nouveau on an nvidia system. We put this in as-is because a lot of users don't know how to get to their Additional Drivers, or are unaware that they need to.
* Currently requires guidance from particular helpers in the IRC channel.
* It gathers information into a pastebin URL so the helper can get the data they need to assist you.
* Ongoing efforts to auto-detect misconfigurations and resolve them.
* Eventually will be more guided, resembling the windows troubleshooter.

## Screenshots
![http://i.imgbox.com/aciyla68.png](http://i.imgbox.com/aciyla68.png)

# Get ferret
See the source code (it's a big bash script)
[https://github.com/crimsonmane/nightshade/blob/master/ferret](https://github.com/crimsonmane/nightshade/blob/master/ferret)

This command will download Ferret and save it in /home/(username)
It is also how to update Ferret.
``cd; wget https://raw.github.com/crimsonmane/nightshade/master/ferret -O ferret``

Run Ferret with this command:
``bash ferret``

## Contribute to the project
As you help people resolve issues, you can have your fixes put into Ferret. We need to know the following:
* What was the original issue or symptom
* What commands you ran to determine the underlying cause
* What data you gleaned from the output of that command that pointed you to the specific resolution
* What terminal commands repaired the issue, and whether or not a reboot was required.
* Whether or not this fix seems to be universal, specific to only certain Mint versions, specific to only certain desktop environments, or if this fix is related only to a very specific device, etc.