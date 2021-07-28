1. Create a Amazon Lightsail  
   a. Connect to your AWS account  
   b. Click on "Create Instance"  
   c. Change the location for Montréal  
   d. Select the Linux platform  
   e. Choose "OS only"  
   f. Choose the 5$ plan. That should be enough for your purpose  
   g. In the section "SSH Key pair manager", click on "Create New". Choose a name for it and save it.  
   h. Click on the "Create instance" button all the way down.  
   i. Wait a few minutes  

2. In unity, launch a Linux Server build.  
[[Build and Run Executables for Server]]
3. Connect to the Lightsail using this command, using the ssh file generate earlier and the lightsail user found in the Lightsail's details:  
    `ssh -i D:\ETS\E2021\PFE\Alteredux\key\defaultsshkeypair.pem ec2-user@99.79.122.127`
4. Download the build of the server into  the lightsail using this command:  
    `scp -i D:\ETS\E2021\PFE\Alteredux\key\defaultsshkeypair.pem 'D:\ETS\E2021\PFE\Alteredux\Alteredux - builded\Virtual Reality Learning 03_15_2021 Build 2019.4.26 - LinuxServer.zip' ec2-user@99.79.122.127:.`
5. Unzip the folder and go inside.
6. Launch the server using:
    `./MatchUpServer`
7. If it dosen't work, give the right to execute the server:
    `chmod +x ./MatchUpServer`

For more details : https://www.youtube.com/watch?v=RIvEJ2LP0W0