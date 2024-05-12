We Offer a All in one Manager Script for CommunityCAD!

# Prerequisite

-   OS with bash scripting enabled (Ubuntu, Linux AMI, macos). Windows systems Must Have [WSL Installed](https://linuxconfig.org/ubuntu-22-04-on-wsl-windows-subsystem-for-linux)
-   User context used must have root access normally
-   Use the terminal (or WSL) window to run all the future steps

# Downloading the Manager

```
mkdir community-cad && cd community-cad && curl -fsSL -o cc-manager.sh https://raw.githubusercontent.com/CommunityCAD/docker-community-cad/main/cc-manager.sh && sudo chmod +x cc-manager.sh
```


# Proceed with setup

Above steps will set you ready to install and start Plane services.

Let’s get started by running the command below!

`sudo ./cc-manager.sh`

This will prompt you with the below options.


```
--------------------------------------------
  Community CAD Management Tool
--------------------------------------------
Select an action:
   1) Install Community CAD
   2) Start 
   3) Stop
   4) Restart
   5) Upgrade
   6) Other
   7) Exit

Select an option [2]: 
```

For the 1st time setup, type “1” as action input.
Then follow the on screen instructions!