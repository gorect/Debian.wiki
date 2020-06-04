When installing Debian 9, uncheck the fist option for a desktop environment.
When you get to the final screen where is tells you to reboot the host, before you do this, complete the following.

CTRL+ALT+F4 to drop into a tty terminal. 

Run the following command:
```
# apt-install network-manager
```
The screen will go completely blank (except for a dash in the lower right). This will seem like the computer "crashed" but it didn't! Wait awhile (it does take awhile and no progress is shown). The # prompt will return.

Once this happens keep pressing Ctrl+Alt+ (Function key until you get back to the GUI installer)

Then click continue to finish the installation and reboot.