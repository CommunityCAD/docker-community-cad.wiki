We Offer a All in one Manager Script for CommunityCAD!

# Prerequisite

-   OS with bash scripting enabled (Ubuntu, Linux AMI, macos). Windows systems Must Have [WSL Installed](https://linuxconfig.org/ubuntu-22-04-on-wsl-windows-subsystem-for-linux)
-   User context used must have root access normally
-   Use the terminal (or WSL) window to run all the future steps

# Downloading the Manager

```
<span class="token function">mkdir community-cad</span> plane-selfhost

<span class="token builtin class-name">cd</span> community-cad

<span class="token function">curl</span> <span class="token parameter variable">-fsSL</span> <span class="token parameter variable">-o</span> cc-manager.sh https://raw.githubusercontent.com/CommunityCAD/docker-community-cad/main/cc-manager.sh

<span class="token function">chmod</span> +x setup.sh

```


# Proceed with setup

Above steps will set you ready to install and start Plane services.

Let’s get started by running the `sudo ./setup.sh` command.

This will prompt you with the below options.


```
Select a Action you want to perform:
   1) Install
   2) Start
   3) Stop
   4) Restart
   5) Upgrade
   6) Exit

Action [2]: 1

```

For the 1st time setup, type “1” as action input.
Then follow the on screen instructions!