# Installing Tokyo Majin Gakuen Gehouchou Keppuuroku, the English translation (v1.0.1)

The download contains only the changes to the game's disc image, not the game. You need your own
disc image of Tokyo Majin Gakuen Gehouchou Keppuuroku (Japan), the Redump version.

## What you need

- **Tokyo Majin Gakuen Gehouchou Keppuuroku (Japan)** (product code SLPS-25379), one `.iso` file, as in
  the Redump version. The Best Collection reissue (SLPS-25405) has the same image.
- The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Tokyo Majin Gakuen - Gehouchou Keppuuroku (Japan).iso` | 4,412,342,272 bytes | `aac2f9266bffcb690d9086987fc9e0b04d6690e1` |

  (CRC-32 `f7a1334c`, MD5 `f701ae1830cbf7216b8fc5a1adb2f279`.)

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply. If you have the limited first edition (SLPS-25378), check your image's
  checksum against the one above.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. The download does not include a
  patching program.
- About 9 GB of free disk space, for the original and the patched image side by side.
- A PlayStation 2 emulator, such as PCSX2.

## What is in the zip

| File | What it is |
|---|---|
| `Gehouchou-Keppuuroku-EN-v1.0.1.xdelta` | The patch for the disc image |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your Japanese `.iso`
2. XDelta patch = `Gehouchou-Keppuuroku-EN-v1.0.1.xdelta`
3. Tick Backup original file in the settings, then Apply patch.
4. Rename the patched file to `Tokyo Majin Gakuen Gehouchou Keppuuroku (English).iso`.

### With the command line

```
xdelta3 -d -s "Tokyo Majin Gakuen - Gehouchou Keppuuroku (Japan).iso" Gehouchou-Keppuuroku-EN-v1.0.1.xdelta "Tokyo Majin Gakuen Gehouchou Keppuuroku (English).iso"
```

Open `Tokyo Majin Gakuen Gehouchou Keppuuroku (English).iso` in your emulator.

### Check the result

| File | Size | SHA-1 after patching |
|---|---|---|
| `Tokyo Majin Gakuen Gehouchou Keppuuroku (English).iso` | 4,510,814,208 bytes | `2764aa42695c791878995a66a3cd689698cb4358` |

The patched image is larger than the original. Files that grew were moved to the end of the disc.

## After patching

Start a new game. A save made with the Japanese game will not show its names correctly. An emulator
save state made on the Japanese game keeps the old program and text in memory, so boot the game
fresh instead. In-game saves on a memory card work.

On the title screen, Begin Yang and Begin Yin start the story from either side.
