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


### Discord Oauth URL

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
    
    -   After entering the redirect URL, make sure to scroll down to the bottom of the page and click the "Save Changes" button to apply your modifications

### Docker Compose

1.  **Build and Run Docker Containers**: Run the following command to build and start the Docker containers:

```
docker compose up -d
```
