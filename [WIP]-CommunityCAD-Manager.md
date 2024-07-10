We Offer a All in one Manager Script for Community CAD!

This Script Will Allow you to

- Install All Requirements needed to Run Community CAD
- Walk you through the setup process and help you install a reverse proxy.
- Start/Stop/Restart or Update your Instance
- Additional Options to Install a Reverse Proxy (if you did not during the setup), Update your system Packages, or reset your install

# Prerequisite

-   OS with bash scripting enabled (Ubuntu, Linux AMI, MacOS). Windows systems Must Have [WSL Installed](https://linuxconfig.org/ubuntu-22-04-on-wsl-windows-subsystem-for-linux) _Notice: This Has been tested and Working on Debian and Ubuntu. Your millage may vary._
-   User context used must have root access normally
-   Use the terminal (or WSL) window to run all the future steps
-   [Optional] an A Record for your Domain pointed towards your VPS IP

Please read more about our [system recommendations here](https://github.com/CommunityCAD/docker-community-cad/wiki#system-recommendations)!

# Downloading the Manager

```
sudo mkdir community-cad && cd community-cad && sudo curl -fsSL -o cc-manager.sh https://raw.githubusercontent.com/CommunityCAD/docker-community-cad/main/cc-manager.sh && sudo chmod +x cc-manager.sh
```
This will put you into the `community-cad` folder. You can now procced with set up.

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

Only thing else you need to do in configure the Discord OAuth URL

## Discord Oauth URL

1.  **Access Discord Developer Portal**:
    
    -   Go to [https://discord.com/developers/applications](https://discord.com/developers/applications) and log in with your Discord account.
2.  **Select Your Application**:
    
    -   If you haven't created an application yet, click on "New Application" and follow the prompts to create one.
    -   Otherwise, click on your existing application from the list.
3.  **Navigate to OAuth2 Section**:
    
    -   Once inside your application dashboard, find and click on the "OAuth2" tab from the left sidebar menu.
4.  **Configure Redirect URL**:
    
    -   Under the "Redirects" section, locate the "Redirects" input field.
    -   Enter the redirect URL with your with `/login/discord/handle` at the end. Example: `https://communitycad.app/login/discord/handle`.
5.  **Save Changes**: