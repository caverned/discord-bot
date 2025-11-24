# Discord Meme Bot

A simple Discord bot built with Python that fetches and posts random memes to your Discord server using the meme-api.

## Features

- Responds to `$meme` command with a random meme from Reddit
- Uses the meme-api.com API for fresh meme content
- Built with discord.py library

## Prerequisites

- Python 3.8 or higher
- A Discord account and server
- Discord bot token (see setup below)

## Setup

1. **Install dependencies:**
   ```bash
   pip install discord.py requests
   ```

2. **Create a Discord Bot:**
   - Go to [Discord Developer Portal](https://discord.com/developers/applications)
   - Click "New Application" and give it a name
   - Navigate to the "Bot" section and click "Add Bot"
   - Under "Privileged Gateway Intents", enable "Message Content Intent"
   - Copy your bot token

3. **Configure the bot:**
   - Open `bot.py`
   - Replace the token in `client.run()` with your bot token

4. **Invite the bot to your server:**
   - In the Developer Portal, go to "OAuth2" → "URL Generator"
   - Select scopes: `bot`
   - Select bot permissions: `Send Messages`, `Read Messages/View Channels`
   - Copy the generated URL and open it in your browser to invite the bot

## Usage

1. **Run the bot:**
   ```bash
   python bot.py
   ```

2. **Use the bot in Discord:**
   - Type `$meme` in any channel where the bot has access
   - The bot will respond with a random meme image

## Commands

- `$meme` - Posts a random meme from Reddit

## License

This project is open source and available for personal use.
