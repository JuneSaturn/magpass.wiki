# MagPass
`.magpass` is a binary file format that stores the player's info, such as an avatar, nickname and profile color, along with save data from each game.

## Structure
A `.magpass` file consists of three parts: header, manifest, and data.

| Header | Manifest| Data |
| :--- | :--- | :--- |
| 32 bytes |  JSON (UTF-8) | game save files, avatar image |