<img width="640" alt="banner-magpass01" src="https://github.com/user-attachments/assets/70d09a9d-eaa6-4a18-b956-78de6b410ed4" />

`.magpass` is a binary file format that stores the player's info, such as an avatar, nickname and profile color, along with save data from each game.

## Structure
A `.magpass` file consists of three parts: header, manifest, and data.

| Header | Manifest| Data |
| :--- | :--- | :--- |
| 32 bytes | JSON (UTF-8) | game save files, avatar image |

### Header
The **header** is the first 32 bytes of a `.magpass` file. It identifies the file as a MagPass, denotes its format version, and gives the length and CRC-32 checksum of the manifest. [MagPort](MagPort), the library embedded in games, reads the header to check whether the file is readable before loading it.

| Offset (bytes) | Size (bytes) | Type | Field | Description |
| :--- | :--- | :--- | :--- | :--- |
| 0 | 8 | bytes | Magic | `MAGPASS` + `0x1A` |
| 8 | 2 | u16 / ushort | Major version | `0` |
| 10 | 2 | u16 / ushort | Minor version | `1` |
| 12 | 4 | bytes  | Reserved | Write as 0; readers ignore it. |
| 16 | 4 | u32 / uint | Manifest length | Size of the manifest in bytes |
| 20 | 4 | u32 / uint | Manifest CRC-32 | Checksum of the manifest bytes |
| 24 | 8 | bytes | Reserved | Write as 0; readers ignore it. |

All numbers are **little-endian (LE)**.