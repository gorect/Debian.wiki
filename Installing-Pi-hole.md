1. Update the system

The following lines check to make sure that the system is up to date
```
apt-get update -y
apt-get upgrade -y
```

Important: Ensure that you have sudo access as well as curl installed in order to proceed with the installation.
           As well as, having a static IP address set for your Pi-Hole server> As you will need your DNS IP address to stay static.

2. Pi-Hole Installation
Next you will execute the following command:
```
curl -sSL https://install.pi-hole.net | bash
```
_Note: This line pulls down the pihole installer and then run it with bash_

Next follow the install instructions

