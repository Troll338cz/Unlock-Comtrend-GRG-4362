## Quick setup for T-Fiber + Kaon PM1191
Even with mixed information available on the web regarding using your own devices on T-Mobiles own infrastructure, it is possible to do so.

For both GPON and XGS-PON, only serial number is used to authenticate ONU to OLT.

I verified this information when technician came to activate my service, although he noted that officially, this is not advertised anywhere and makes you responsible for any damage or disruption to their optical network.

All commands should be run with fiber unplugged. Information was taken from my KAON PM1191

### SSH configuration
```sh
# mib set OMCI_OLT_MODE 3
OMCI_OLT_MODE=3
# mib set OMCI_FAKE_OK 1
OMCI_FAKE_OK=1
# mib set GPON_SN KAON01234567
GPON_SN=KAON01234567
# mib commit
```

### Web UI configuration
![OMCI](Pics/T-Mobile/omci_menu.png)
![WAN](Pics/T-Mobile/wan_port.jpg)

PON VLAN 2510 is mapped to LAN port, passive bridge doesn't work[^first] for me and probably isn't needed.

After config is done save it from "Management -> Commit/Reboot" just to be sure (mib commit is done automaticly in intervals).

Sometimes when running flash/mib set settings didn't save after reboot so verify they are correct before plugging fiber in.

[^first]: Configured on providers OLT, some won't accept frames from MAC address other then ONU itself
 
## Issue with Sagemcom F@st 5670 v2 AX "Magenta Home Box"
Copying GPON SN when service was initaly setup with default crappy gateway prevents the converter from reaching O5. 

The OLN enters an O5->O3 loop, accompanied by the error `DEACTIVE_ONUID_REQ` sent from OLT.

If you know you want to use your router then tell this to the person who you are ordering the service from, they will add it as a requirement.

The cause is unknown. see the solution below for an explanation as to why I did not investigate further.

### Solution A - Ask for replacement
Simply going to a customer center and requesting to be given a bridge is easyest method, swapping free and with no need for technician to come, you will swap it yourself after device is sent to you by Alzabox or Zásilkovna. 

Then return the Sagemcom and accessories like any other device return.

This also cancles the 75Kč/mo rental, and removes the ugly box.

### Solution B - Bridge Mode
Sagemcom can be put into bridge mode, but its broken on this device.

From settings enter WAN page, save your PPPoE login, then remove/invalidate them, this is needed so it doesnt dial a second session!

Then enable PPP passtrough and reboot the router. PPPoE will be untagged on its 2.5G port.

Its known that this DOES NOT give you full speed, reaching 2000 / 150 on my line, also protocols such as IPSEC and GRE are dropped by the gateway.

### Solution C - Jailbreak and investigate
If you get the backup from the device and enable SSH you can read the full parameters it sends, then copying them to your bridge might work.
