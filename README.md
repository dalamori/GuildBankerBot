## Guild Banker Bot
A simple distrubuted guild banking system for Discord, commisioned by Emberline


### How to Deploy the application
Instructions tested with bash on Ubuntu 24.04 LTS

1. **Go to the Deploy folder.**
   - `cd deploy`

2. **Update compose.yaml.** You need a Discord Bot Token, and Strong Passwords
   - `nano compose.yaml` Or any other text editor will do.

3. **Build the Container** You will need docker installed.
   - `docker compose build`
   
4. **Run the Container** 
   - `docker compose up -d`

---

### How to Get a Discord Bot Token

1. **Open the Developer Portal**
   - Go to the [Discord Developer Portal](https://discord.com/developers/applications) and log in with your Discord account.

2. **Create an Application**
   - Click **New Application** in the top-right corner.
   - Enter a name for your application, agree to the Developer Terms of Service and Policy, and click **Create**.

3. **Generate Your Bot Token**
   - In the left sidebar, select **Bot**.
   - Under the **Token** section, click **Reset Token** (and confirm if prompted).
   - Click **Copy** to save your token immediately—Discord will not display it again unless you reset it.

4. **Configure Intents (If Needed)**
   - On the same **Bot** page, scroll down to **Privileged Gateway Intents** and enable any intents your bot requires (e.g., *Message Content Intent* or *Server Members Intent*), then click **Save Changes**.

> **Security Warning:** Treat your bot token like a password. Never share it publicly or commit it to version control (such as GitHub). Store it in an environment variable or `.env` file instead.

#### Official Documentation
- [Discord Developer Documentation — Building Your First Bot](https://docs.discord.com/developers/quick-start/getting-started)
- [Discord OAuth2 & Authentication Reference](https://docs.discord.com/developers/platform/oauth2-and-permissions)
