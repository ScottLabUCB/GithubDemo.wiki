# How to access scottlab workstations remotely:
If you're not using LBNL-employee wifi, sign into the LBL virtual private network (VPN) (see [here](https://commons.lbl.gov/display/itdivision/Virtual+Private+Networks+at+LBL) for information on how to do that). 

# Ping the computer to make sure it's on

Type the following command into a Powershell or Command shell:

`ping scottlab-gpu01.dhcp.lbl.gov`

     PS C:\WINDOWS\system32\openssh> ping scottlab-gpu01.dhcp.lbl.gov
       
     Pinging scottlab-gpu01.dhcp.lbl.gov [131.243.158.20] with 32 bytes of data:

     Reply from 131.243.158.20: bytes=32 time=55ms TTL=64
     Reply from 131.243.158.20: bytes=32 time=92ms TTL=64
     Reply from 131.243.158.20: bytes=32 time=76ms TTL=64
     Reply from 131.243.158.20: bytes=32 time=14ms TTL=64

     Ping statistics for 131.243.158.20:
     	Packets: Sent = 4, Received=4, Lost = 0 (0% loss),
     Approximate round trip times in mili-seconds:
     	Minimum = 14ms, Maximum = 92ms, Average = 59ms


Press `Ctrl+c` to stop pinging.

While you’re on the VPN, that should tell you the IP address associated with scottlab-gpu01 (in the case above the IP address was 131.243.158.20). You can use this IP address to log in (see instructions below) or you can use scottlab-gpu01.dhcp.lbl.gov in place of the IP address.

If the remote computer is off or the server is not running, pinging it should result in nothing followed by a time-out error.  

# SSH into scottlab-gpu01

If you haven't been given an account yet on this workstation you can use the following username and password to become familiar with signing in:
user: scottlab-demo
pw: demo-scottlab

Type the following command into a Powershell or Command shell:

`ssh scottlab-demo@scottlab-gpu01.dhcp.lbl.gov`

When prompted type in the password (in this case "demo-scottlab") and press `Enter`
You should be logged into the computer remotely. Any commands you type in the terminal will be processed on scottlab-gpu01.
Press `Ctrl + d` to end ssh session.


# Export a virtual display
1. SSH in to the desired workstation
2. Start a vncserver:
    - While remotely logged into scottlab-gpu01.dhcp.lbl.gov:
    - Type: `vncserver :1`
    - This will open a vncserver at port 5901

3. Now go back to your local computer:
    - Make sure you are on the LBNL VPN
    - Open tigervnc viewer (or other vnc viewer)
    - In the VNC server box type: `scottlab-gpu01.dhcp.lbl.gov:5901`
      >  (Note: If you typed vncserver :3  in step 2 then use 5903 instead of 5901 in the step above.
    - Press connect
    - When a new box pops up asking for your password enter the password associated with the account you used to start the vncserver.
        
       > (Ex. If I used _scottlab-demo_ to start vncserver: **1** and account _hannah_ to start vncserver: **3**. Then I would use _"demo-scottlab"_ as the password for `scottlab-gpu01.dhcp.lbl.gov:590**1**` and _<hannah's password>_ for `scottlab-gpu01.dhcp.lbl.gov:590**3**`)


## Extras
1. If more than one person wants to use it concurrently, make a new vncserver:` vncserver :3` and connect with `scottlab-gpu01.dhcp.lbl.gov:5903`

2. To see all the current vncservers running use `vncserver -list`

3. For collaborative coding, open the vncviewer with the same port and share a mouse!
