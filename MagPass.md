<img width="640" height="360" alt="banner-magpass01" src="https://github.com/user-attachments/assets/70d09a9d-eaa6-4a18-b956-78de6b410ed4" />

`.magpass` is a binary file format that stores the player's info, such as an avatar, nickname and profile color, along with save data from each game.

## Structure
A `.magpass` file consists of three parts: header, manifest, and data.

| Header | Manifest| Data |
| :--- | :--- | :--- |
| 32 bytes |  JSON (UTF-8) | game save files, avatar image |