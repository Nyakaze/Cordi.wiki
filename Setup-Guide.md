# Setup Guide

## 1. Create Discord Application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) and log in.
2. Click on the **New Application** button in the top right.
3. Enter a name for your bot (this can be anything) and click **Create**.

## 2. Bot Permissions & Token Generation

1. On your new application's page, click **Bot** in the left sidebar.
2. Scroll down to **Privileged Gateway Intents**.
3. Enable the following three options:
    * Presence Intent
    * Server Members Intent
    * Message Content Intent
4. Click **Save Changes**.

Next, scroll up to the **Token** section. Click **Reset Token**, confirm the prompts, and **copy your new Token**. You will need this for the plugin configuration.

<img width="1300" height="600" alt="Bot Page" src="https://github.com/user-attachments/assets/160ab1f0-36a5-4005-8c19-a77c1c6cc9dc" />

> [!WARNING]
> **Keep your Token secret!** Never share this token with anyone. Anyone with this token can control your bot.

## 3. Installation Settings & Invite

1. Click on **Installation** in the left sidebar.
2. Under **Installation Contexts**, check only the box for **Guild Install**. If both are checked, uncheck **User Install**
3. Under **Default Install Settings**, look at the **Scopes** section and verify **bot** is selected.
4. Under **Permissions**, select the permissions you desire.
    * *Note: The easiest method is to select **Administrator**, but only do this if you fully trust the application.*
5. Your settings should look like the screenshot below.

<img width="1300" height="700" alt="Installpage" src="https://github.com/user-attachments/assets/21d15a10-5759-4964-90e4-3b29daed0e85" />

**Invite the Bot:**
> [!TIP]
> For better privacy, create a dedicated Discord server for this plugin, as it will relay your visible in-game chat.


Copy the **Discord Provided Link** (found on the Installation page), paste it into a new browser tab, and authorize the bot to join your server.

## 4. Add Custom Repository

1. In FFXIV, type `/xlsettings` in chat (or open the Dalamud Settings).
2. Go to the **Experimental** tab.
3. Scroll down to **Custom Plugin Repositories**.
4. Paste the following link into the text field and click the **+** (Plus) icon: https://raw.githubusercontent.com/Nyakaze/DalamudPlugins/refs/heads/main/uwu.json

## 5. Install the Plugin

1. Click **Save and Close** on the settings window.
2. Open the Plugin Installer (type `/xlplugins`).
3. Search for **Cordi**.
4. Click **Install**.

## 6. Configuration

1. In-game, type `/cordi` to open the plugin window.
2. Go to the Settings Tab
3. Paste the **Token** you copied in Step 2 into the **Discord Bot Token** field.

<img width="770" height="85" alt="Bot Token" src="https://github.com/user-attachments/assets/350cd4ea-b13a-493d-9f15-e92725b50084" />

3. Click **Save**.
4. Click the **Discord Bot** button at the top to connect.

<img width="114" height="32" alt="Discord Bot" src="https://github.com/user-attachments/assets/f024bd4e-108b-4995-83fb-0401337c8925" />

> [!CAUTION]
> **CLICK THE BUTTON ONLY ONCE!**
> After clicking, wait a few seconds for the connection to establish. Clicking multiple times may create duplicate connections and require a game restart.

---
**Good job!** You have successfully installed and configured Cordi. Have fun exploring the features!