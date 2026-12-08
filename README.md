# Video-Debanding
Quick script for debanding or fixing artificial bands / stepping artifacts in video where it should be smooth gradients (lighting, shadows).

Download: https://github.com/pftq/Video-Debanding/releases/tag/20261102<br>
You may also find these useful (one-click to download all [here](https://drive.google.com/drive/folders/1nvQFC5uwsZlf-82LuskCP-qut9xHw-lt?usp=sharing)):\
• [Video Player](https://github.com/pftq/Video-Player) (extremely fast, no bloat, stripped-down from other tools)\
• [Video Compare](https://github.com/pftq/Video-Compare) (to check export errors, differences, etc)\
• [MP4 Audio Delay Fix](https://github.com/pftq/MP4-Audio-Delay-Fix) (20ms delay at start of file)\
• [Video Frame Sync](https://github.com/pftq/Video-Frame-Sync) (syncing 2 files that drift out of sync)\
• [Video Color Match](https://github.com/pftq/VideoColorMatch) (correcting color grading drift)\
• [Video Mask](https://github.com/pftq/Video-Mask) (mask, sync, color-correct, and merge changes in one tool)\
• [Video Splicer](https://github.com/pftq/Video-Splicer) (trim/merge mp4 without re-encoding)\
• [Video To Selective Color](https://github.com/pftq/Video-To-Selective-Color) (selectively leave things in color on black-and-white video)\
• [Video Freckles Remover](https://github.com/pftq/Video-Freckles-Remover) (removes freckles from the skin for basic airbrushing)\
• [Adobe CS5 MP4 Fix for Color Tint](https://github.com/pftq/Adobe-CS5-MP4-Fix-for-Color-Tint) (fixes the pink tint old Premiere adds MP4s)\
• [Screencaps Generator](https://github.com/pftq/Screencaps-Generator) (smart screencaps selection + gallery grid sheet)\
• [Gallery Grid Generator](https://github.com/pftq/Gallery-Grid-Generator) (combines multiple images into a gallery grid sheet)

The functionality is primarily from FFMPEG, which this sits on top of as a UI you can drag/drop videos onto.

<img width="1320" height="440" alt="image" src="https://github.com/user-attachments/assets/afb8ef4e-0151-49a0-b24c-2867067412e5" />

Credits:
- Python, application runtime
- Tcl/Tk, user interface
- FFmpeg, video decoding, debanding, and encoding
- PyInstaller, Windows executable packaging
