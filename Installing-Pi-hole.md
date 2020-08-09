# 1. Update the system

The following lines check to make sure that the system is up to date
```
apt-get update -y
apt-get upgrade -y
```

Important: Ensure that you have sudo access as well as curl installed in order to proceed with the installation.
           As well as, having a static IP address set for your Pi-Hole server> As you will need your DNS IP address to stay static.

# 2. Pi-Hole Installation
Next you will execute the following command:
```
curl -sSL https://install.pi-hole.net | bash
```
_Note: This line pulls down the pihole installer and then run it with bash_

Next follow the install instructions and note the default admin password that PiHole generates for you.
Then run the following command to change the default password (Replacing "NewPassword" with the actual password that you want to use).
```
pihole -a -p NewPassword
```

Now that your PiHole is setup, you can test that it is running by running the following command:
```
ping pi.hole
```
And as long as it is returning the ipaddress that you set up for your dns then you are good to go!
_Note: Don't forget to either manually point your devices to this new server. Or for the best ecperience, edit the DNS entry in your router and point it to your PiHole's IP address._

-CtG