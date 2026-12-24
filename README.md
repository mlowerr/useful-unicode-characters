# Quick Reference Collection of Unicode characters of interest for my work and side projects.

A decent reference for all characters is available at [https://symbl.cc/en/unicode-table/#miscellaneous-symbols](https://symbl.cc/en/unicode/blocks/arrows/).  This is intended to provide easy access to characters of interest to me.

## Copy symbols into PowerPoint or Excel

Open a file and copy a symbol from the first few rows. Each project reference ends with a tab-separated table of symbols, Unicode code points and names that you can paste into Excel.

| Reference | Sample | Use |
| --- | --- | --- |
| [Status reports](status.txt) | ✓ ✗ ⚠ ⚡ Δ ≈ | Flag risks, record decisions and summarize estimates |
| [Progress](progress.txt) | ○ ◔ ◑ ◕ ● | Show percent complete with circles, square bars or Excel formulas |
| [Milestones](milestones.txt) | ▴ ◇ ◆ ★ ⚑ | Mark decisions, releases and deadlines on a roadmap |
| [Arrows](arrows.txt) | → ⇄ ↗ ↘ ↻ | Connect tasks and show trends |
| [Boxes](boxes.txt) | ☐ ☑ ☒ ▢ | Build checklists and frame phase labels |
| [Lines](lines.txt) | ─ ┄ ├ └ | Separate sections and draw work breakdowns |
| [Small shapes](shapes.txt) | • ◦ ▪ ◎ ⬡ | Distinguish workstreams and status levels |
| [Footnotes](footnotes.txt) | * † ‡ § ‖ ¶ | Link slide figures and table entries to notes |

For consistent sizing, try Segoe UI Symbol on Windows. Use a monospaced font such as Consolas for text diagrams. Check the result on the presentation device, since fonts can change how symbols appear. Pair each status with a label or percentage so readers can interpret it without color.

## Other references

[Dice](dice.txt) — ⚀ ⚁ ⚂ ⚃ ⚄ ⚅

## To enter direct from keyboard on

### Windows

• Microsoft Office & WordPad: Type the hexadecimal code (without U+) and immediately press Alt + X. For example, typing 221A and pressing Alt + X turns it into √. (Note: If a letter or number precedes the code, include U+—such as 1U+00B5—so it doesn't merge with the preceding text.)

• System-Wide (Requires Setup): Windows does not enable universal hex input by default. To turn it on:

1. Open Registry Editor (regedit) and go to ```HKEY_CURRENT_USER\Control Panel\Input Method```.
	
2. Create a new String Value named ```EnableHexNumpad``` and set its value to ```1```.
	
3. Restart your computer.
	
4. Hold Alt, press the + key on your numeric keypad, type the hex code, and release Alt.
	
• Symbol Picker (No Codes Needed): Press Win + . (period) or Win + ; (semicolon), then click the Ω (Symbols) tab to browse and insert common Unicode characters.

### macOS
1. Open System Settings > Keyboard > Input Sources (click Edit).
2. Click + at the bottom left, scroll to Others, select Unicode Hex Input, and click Add.
3. Switch your keyboard input source to Unicode Hex Input from the menu bar.
4. Hold Option and type the 4-digit hex code (e.g., Option + 2318 produces ⌘). (For 5-digit codes like emojis, use the 8-digit UTF-16 surrogate pair instead.)
• Quick Alternative: Press Control + Command + Space to open the Character Viewer and search by symbol name.

### Linux & ChromeOS

• GTK / Qt Apps (Chrome, VS Code, Terminal, etc.): Press Ctrl + Shift + U (an underlined u appears), type the hex code, and press Enter or Space.

### Code Editors & Browsers

• Vim (Insert Mode): Press Ctrl + V, then u followed by a 4-digit hex code (or Shift + U for up to 8 digits).
• Browser DevTools Console: Open DevTools (F12 or Ctrl + Shift + I) and run copy('\u{1F600}') (replacing 1F600 with any hex code) to copy the character straight to your clipboard.

### See also 
[Wikipedia Unicode Input Guide](https://en.wikipedia.org/wiki/Unicode_input).
