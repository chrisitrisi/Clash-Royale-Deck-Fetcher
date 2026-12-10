# Clash Royale Deck Fetcher

**See which deck a Clash Royale player just used.** Give it a clan and a player name, and it prints the eight cards from that player's most recent PvP battle.

Handy for scouting a clanmate before a friendly battle or checking what deck someone is climbing with.

```text
$ node deck.js "#990R0VL8" polo077
Clan Tag: #990R0VL8
Player Tag: #XXXXXXXX
Last played deck for polo077:
 - Hog Rider
 - Musketeer
 - ...
```

## Features

- Finds the player by **clan name or clan tag**, so you do not need to know their player tag
- If several clans share a name, it checks which one the player is actually in
- Uses the **latest PvP battle**, and falls back to the deck on the player's profile if there is none
- Clear error messages when a clan or player cannot be found

## Requirements

- [Node.js](https://nodejs.org/) (LTS)
- A free API key from the official [Clash Royale API](https://developer.clashroyale.com/). When you create the key, allow the public IP address of the machine you run the script on.

## Installation

```bash
git clone https://github.com/chrisitrisi/Clash-Royale-Deck-Fetcher.git
cd Clash-Royale-Deck-Fetcher
npm install
```

## Configuration

Put your API key in the `CR_API_KEY` environment variable.

**Linux / macOS**

```bash
export CR_API_KEY="your_api_key_here"
```

**Windows (PowerShell)**

```powershell
setx CR_API_KEY "your_api_key_here"
# then open a new PowerShell window
```

## Usage

```bash
node deck.js <ClanName|#ClanTag> <PlayerName>
```

Examples:

```bash
node deck.js wien chrisitrisi
node deck.js "#990R0VL8" polo077
```

Put the clan tag in quotes, because `#` starts a comment in most shells.

## Project structure

```text
├── deck.js        # the script
├── package.json   # dependencies
└── README.md
```

## Disclaimer

This content is not affiliated with, endorsed, sponsored, or specifically approved by Supercell and Supercell is not responsible for it. For more information see [Supercell's Fan Content Policy](https://www.supercell.com/fan-content-policy).
