# Install Information 

### Cloning the Repository and Navigating into It

1.  **Clone the Repository**: Open your terminal and run the following command to clone the repository:

```
git clone https://github.com/CommunityCAD/docker-community-cad.git
```
    
2.  **Navigate into the Repository**: Change your current directory to the cloned repository:

```
cd docker-community-cad
```
    

### Editing the .env File

1.  **Open the .env File**: Use a text editor like Nano or Vim to open the `.env` file:

    ```
    nano .env
    ```
    
2.  **Edit the Environment Variables**:
    
    -   `APP_NAME`: Change the value after the `=` to the desired name of your community.
        
    -   `APP_KEY`: Generate an app key from [https://laravel-encryption-key-generator.vercel.app/](https://laravel-encryption-key-generator.vercel.app/) and paste it after `APP_KEY=`.
        
    -   `APP_URL`: Set the URL of your community CAD after `APP_URL=`. Example: `APP_URL=https://communitycad.app` (Make sure to include https://)
        
    -   `STEAM_CLIENT_SECRET`: Obtain this value from [https://steamcommunity.com/dev/registerkey](https://steamcommunity.com/dev/registerkey) and paste it after `STEAM_CLIENT_SECRET=`.
        
    -   `STEAM_ALLOWED_HOSTS`: Set this to your community CAD URL. Example: `STEAM_ALLOWED_HOSTS=communitycad.app` (Make sure to remove https://)
        
    -   `DISCORD_CLIENT_ID`: Get this value from [https://discord.com/developers/applications](https://discord.com/developers/applications) and paste it after `DISCORD_CLIENT_ID=`.
        
    -   `DISCORD_CLIENT_SECRET`: Obtain this from your Discord application settings and paste it after 
    
    -   `DISCORD_CLIENT_SECRET=`.  Obtain this from your Discord application settings and paste it after 

    -   `DISCORD_BOT_TOKEN`: Set this to your Discord bot token.
        
3.  **Save and Exit**: After making the changes, press `Ctrl + X`, then press `Y` to confirm, and then press `Enter` to save the changes.
