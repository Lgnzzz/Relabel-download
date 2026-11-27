<p align="center">
  <img src="icon.png" width="96" alt="Relabel icon">
</p>

<h1 align="center">Relabel</h1>

<p align="center">
  <b>Rename hundreds of files at once — and see the result before you apply it.</b><br>
  Made for illustrators and designers: PSD, PNG, JPG, TIFF and any other file.
</p>

<p align="center">
  <a href="https://github.com/Lgnzzz/Relabel-download/releases/latest/download/Relabel.exe"><b>⬇ Download Relabel.exe</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Lgnzzz/Relabel-download/releases">All versions</a>
  &nbsp;·&nbsp;
  <a href="README.it.md">🇮🇹 Italiano</a>
</p>

<p align="center"><img src="screenshot-2.png" width="900" alt="Relabel in action"></p>

---

## Why Relabel

- **Live preview.** You see *current name → new name* for every file while you type.
- **No surprises.** Duplicate names, characters Windows doesn't allow and files that already exist are flagged in red. Relabel won't let you apply until they're fixed.
- **Always undoable.** Ctrl+Z puts your files back, even after closing the app.
- **Never loses files.** If something goes wrong halfway (say, a PSD open in Photoshop), everything goes back as it was.
- **Portable.** A single `.exe`: no installation, nothing else to download. Runs from a USB stick too.
- **English and Italian**, switchable at any time.

## What it can do

| Rule | Example |
|---|---|
| **New name (template)** | `Cover_{n:2}` → `Cover_01.psd`, `Cover_02.psd`… |
| **Find and replace** | `draft` → `final`, regular expressions included |
| **Prefix / suffix** | `{folder}_` → `Moon Project_plate.psd` |
| **Numbering** | start, step, digits (`001`), before or after the name |
| **Letter case** | lowercase, UPPERCASE, Title Case, snake_case, kebab-case — also `.JPG → .jpg` |
| **Clean up** | removes accents (`è → e`), special characters and double spaces |

Rules can be combined and run from top to bottom. Save them as **presets** and reuse them in one click.

### Tokens

In *New name* and *Prefix / suffix*, plain text stays the same and the parts in `{ }` change for each file. No need to remember them: buttons under the field insert them at the cursor.

| Token | Becomes |
|---|---|
| `{name}` | the file's original name |
| `{n:3}` | a running number: `001, 002, 003…` (`{n}` → `1, 2, 3…`) |
| `{date}` | the last modified date: `2026-11-27` |
| `{folder}` | the name of the file's folder |
| `{ext}` | the extension, without the dot: `psd` |

### Learn from example

Already have a folder of well-named files? Use it as a reference: Relabel gives your new files the same names, matching them in order. It can also figure out the pattern itself (like `plate_###`) and **continue the numbering** where you left off. It always shows you what it understood before applying anything.

### And also

- Sort files by name (with `plate2` before `plate10`), date, size, or by dragging them by hand.
- Rename in place, or **copy** the files with their new names to another folder.
- Light, dark or automatic theme, plus support for Windows high contrast.
- Fully usable from the keyboard.

## How to use it

1. **Download** `Relabel.exe` and run it.
2. **Drag** files or folders into the window.
3. **Add a rule** from the left panel and watch the preview.
4. Press **Apply**. Changed your mind? **Ctrl+Z**.

Language and theme are at the bottom right.

## Requirements

Windows 10 or 11, 64-bit. Nothing else to install.

> **On first launch** Windows may show *"Windows protected your PC"*, because the app isn't digitally signed.
> Click **More info → Run anyway**.

## Privacy

Relabel works only on your computer: it never connects to the internet and collects no data.
Presets, settings and undo history are stored in `%AppData%\Relabel`.
To keep them next to the exe instead (handy on a USB stick), create an empty `portable.txt` file in the same folder.
