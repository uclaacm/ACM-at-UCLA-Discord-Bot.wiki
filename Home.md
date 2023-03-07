## Overview

The ACM-at-UCLA-Discord-Bot is the main Discord bot for the official ACM at UCLA Discord server. It provides slash commands for multiple purposes, including user verification and management, role assignment, and server statistics.

## Repo organization

The code in the repository is organized as follows

- `main.js` - the script that runs the bulk of the bot's logic. Includes initialization, defining commands, setting permissions, and calling the right functions to handle individual commands
- `commands/` - contains all of the functions that are called by `main.js` to handle each individual command
- `test/` - contains all of the unit tests for the codebase
- `scripts/` - contains scripts for exporting the database, as well as setting up the test database
- `config.dev.js` and `config.prod.js` - contain the configuration for the development and production builds of the bot respectively
- `package.json` – contains the npm configuration of the project

## Tech Stack

This bot runs on node.js, and uses the discord.js library to serve a discord server. The bot uses a SQLite database that is stored locally on a database file in the same directory (this is auto-generated if not already present).

### Database schema


### Database users vs Discord users