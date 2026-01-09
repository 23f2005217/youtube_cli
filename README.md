# YouTube CLI (yt)

A lightweight Bash script to search, browse, and play YouTube videos, playlists, and channels directly from your terminal or using a GUI launcher (rofi/dmenu).

## Features

- **Search:** Search for videos and playlists on YouTube.
- **Subscriptions:** Manage and browse your favorite channels.
- **History:** Keep track of your watch history.
- **Playlists:** Save and play your favorite playlists.
- **Mixes:** Play YouTube Mixes.
- **Modes:** Support for both CLI (interactive) and GUI (rofi/dmenu) modes.
- **Audio Only:** Music mode for audio-only playback.

## Prerequisites

Ensure you have the following dependencies installed on your system:

- **Bash**
- **mpv**: For playing media.
- **yt-dlp**: For extracting video information.
- **fzf**: For the interactive CLI selector.
- **rofi** or **dmenu**: For the GUI selector (optional, if using `-g`/`-r`).
- **grep** (GNU grep): Required for text processing. `ripgrep` (rg) can be used as a replacement if configured.
- **curl**: For fetching YouTube pages.

## Installation

1.  Clone this repository or download the `yt` script.
2.  Make the script executable:

    ```bash
    chmod +x yt
    ```

3.  Move it to a directory in your `$PATH` (e.g., `/usr/local/bin` or `~/.local/bin`):

    ```bash
    sudo mv yt /usr/local/bin/
    ```

## Usage

Run the script from your terminal:

```bash
yt [options]
```

### Options

| Option | Description |
| :--- | :--- |
| `(no args)` | Use defaults (prompts for search). |
| `-h` | Display help/usage information. |
| `-c` | Browse channels/subscriptions. |
| `-s query` | Search for a specific query. |
| `-g` / `-r` | GUI mode (uses rofi/dmenu). |
| `-m` | Music mode (audio only). Do not use with `-r`. |
| `-H` | View watch history. |
| `-p` | View saved playlists. |
| `-P url` | Add a playlist to saved playlists. |
| `-x url` | Play a YouTube Mix (remember to quote the URL). |

### Examples

*   **Search for a video:**
    ```bash
    yt -s "lofi hip hop"
    ```

*   **Browse subscriptions (CLI mode):**
    ```bash
    yt -c
    ```

*   **Use GUI mode (rofi/dmenu):**
    ```bash
    yt -g -s "linux tutorials"
    ```

*   **Play audio only (Music mode):**
    ```bash
    yt -m -s "rain sounds"
    ```

## Configuration

The script uses `~/.config/yt` for storing data and configuration.

### Subscriptions

To use the subscriptions feature (`-c`), add channel names to the file `~/.config/yt/sublist`.

**Format:**
```text
channel_url    Channel Name    Description
```

**Example:**
```text
markrober       Mark Rober
vsauce1         VSauce          Michael Steven's Channel
TomScottGo      Tom Scott
```

*Note: The first word must be the channel URL/ID/Handle. Tabs or spaces can be used as separators.*

### History & Playlists

*   **History:** Watched videos are automatically saved to `~/.config/yt/history`.
*   **Playlists:** Saved playlists are stored in `~/.config/yt/playlists`.

## Disclaimer

This script scrapes YouTube pages and uses `yt-dlp`. It is not associated with Google or YouTube. Use responsibly.
