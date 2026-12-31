<p align="center">
  <img src="images/icon.png" width="96" alt="Ukupha EXIF Editor icon">
</p>

<h1 align="center">Ukupha EXIF Editor</h1>

<p align="center">
  See, change and remove the details stored in your photos, on your own computer.<br>
  Made for digital photos, film scans and vintage lenses. Free for Windows and Mac, now in public beta.
</p>

<p align="center">
  <a href="https://github.com/lensboard/exif-editor/releases/tag/UkuphaExifEditor-0.9-beta-2026.12.31.0423"><b>Download the beta for Windows or Mac</b></a> ·
  <a href="https://ukupha.com/exif-editor.html">Website</a> ·
  <a href="https://ukupha.com/exif-editor-features.html">All features</a> ·
  <a href="https://ukupha.com/exif-editor-film-scans.html">Film scans guide</a> ·
  <a href="https://ukupha.com/contact.html#problem">Report a problem</a>
</p>

![The main window, with folders on the left, small pictures of the photos beside them, and the details of the selected photo on the right](images/folders.png)

*The pictures on this page show the Windows version, with example photos and details. The Mac version has the same functions in a Mac look.*

Every photo file can carry details about itself: when it was taken, with which camera and lens, at what settings, where, and by whom. These details are called EXIF data. Ukupha EXIF Editor shows them in plain words and lets you change them, for one photo or for many at once.

- **Your photos stay on your computer.** They are never uploaded.
- **No account and no ads.**
- **Every feature is free,** including changing many photos at once.

> [!IMPORTANT]
> Version 0.9 is a beta, and it has had little testing so far. It changes photo files, so please use it on copies of your photos and keep a backup somewhere else.

## Contents

- [What it can do](#what-it-can-do)
- [Download and start](#download-and-start)
- [Opening it on a Mac the first time](#opening-it-on-a-mac-the-first-time)
- [If Windows shows a warning](#if-windows-shows-a-warning)
- [Your first edit](#your-first-edit)
- [File types](#file-types)
- [Privacy](#privacy)
- [Questions and answers](#questions-and-answers)
- [What's planned](#whats-planned)
- [Help and feedback](#help-and-feedback)
- [Who makes it](#who-makes-it)
- [Terms and credits](#terms-and-credits)

## What it can do

### Film scans, vintage cameras and vintage lenses

A film scan usually carries the name of the scanner and nothing about the film. A manual lens can't tell a digital camera what it is, either. Here you can write down what you really used.

<img src="images/film.png" width="520" alt="The film details: film, roll, frame, lab, developing, lens filter, scanner and date scanned">

- Add the film, the camera, the lens, and the ISO, shutter speed and aperture.
- Add the roll and frame number, lab, developing, lens filter, scanner and scan date.
- Keep your own lists of cameras, lenses, films, scanners and labs, and pick from them.
- Save a camera, lens and film you use together as a kit, and fill them all in with one pick.
- Give a whole roll the same camera, lens and film at once, and number the frames in one go.

EXIF has no field for film, so these details are saved as readable lines in the photo's User Comment:

```
Film: Kodak Tri-X 400
Roll: 12
Frame: 7
Lab: Home
Developing: Kodak D-76 1+1, 9:45
Lens filter: Yellow 8
Scanner: Epson V850
```

If you like, the film goes into the keywords too, so that you can search for it in Lightroom and other photo programs.

### Many photos at once

Open several photos and check only what you want to change. Before anything is saved, the program tells you what will change and on how many photos.

<img src="images/several-photos.png" width="620" alt="Three photos open, with only Keywords checked, so only the keywords will change">

### Dates and places

- Set the date, time and time zone, or shift the dates of many photos when the camera's clock was wrong.
- Pick a place on a street or satellite map, or paste a link from Google Maps, Apple Maps, Bing Maps or OpenStreetMap.
- Add locations from a GPS track (GPX files), matched by date and time.
- Add the altitude and the direction the camera pointed.
- Take the date and place from a phone photo of the same scene. Camera, lens, film, keywords and more can be copied from another photo too.

### Rename files by their data

Build names from the date, camera, lens, film, roll, frame, the old name and your own words. You see the new names first, no file is ever overwritten, and you can undo it later.

<img src="images/rename.png" width="680" alt="Old and new file names side by side before anything is renamed">

### Spreadsheets

Export photo details to a CSV file for Excel, Google Sheets or LibreOffice. Or fill in a whole roll there and import it. You see every old and new value before anything is saved.

### Remove private information

- See the location, serial numbers, names and comments a photo carries, and save a copy without them.
- Or remove all metadata, and keep your name and copyright if you want. The picture, its rotation and its colors stay the same.

Raw photos keep some details, which can include a serial number, because other programs need them. Only change photos you have the right to change.

### And also

- Titles, captions, keywords, photographer and copyright. Keep your own lists of photographers and copyright lines, and pick from them.
- Three views: a simple one, all EXIF fields, and everything in the file, including IPTC and XMP. A Find box shows only the lines you are looking for. Add EXIF, IPTC and XMP values that a photo doesn't have yet.
- A folder panel with small pictures, or lists you can sort by camera, lens, film, date and exposure.
- The untouched original is kept beside your photo the first time you save, and one button brings it back.
- Back up your settings and gear lists in one file, and restore them on another computer.

The [features page](https://ukupha.com/exif-editor-features.html) describes all of it in detail.

## Download and start

| | Windows | Mac |
|---|---|---|
| **Runs on** | 64-bit Windows. Tested on Windows 11. It may run on Windows 10, but that hasn't been tested yet | A Mac with Apple silicon (M1 or newer) and macOS 14 or newer. Tested only on macOS Sequoia (15) so far. It doesn't run on Macs with an Intel processor |
| **File to download** | `UkuphaExifEditor-Windows-0.9-beta-2026.12.31.0423.zip` | `UkuphaExifEditor-Mac-0.9-beta-2026.12.31.0423.zip` |
| **Size** | About 45 MB | About 42 MB |

Both are on the [download page](https://github.com/lensboard/exif-editor/releases/tag/UkuphaExifEditor-0.9-beta-2026.12.31.0423), under **Assets**. GitHub adds the other files in that list by itself, and they don't contain the program. Setup needs an internet connection.

### On Windows

1. Download the Windows zip file, right-click it and choose **Extract All**.
2. Open `UkuphaExifEditor.exe` in the new folder. There is no installer. If Windows stops you, see [If Windows shows a warning](#if-windows-shows-a-warning).
3. Read the terms of use and agree to them.
4. Choose where ExifTool should go. The program needs it to read and change photos. It downloads it for you, or uses the one you already have.

### On a Mac

1. Download the Mac zip file and double-click it, unless your browser has already unpacked it.
2. Drag **Ukupha EXIF Editor** to your Applications folder.
3. Open it. **The first time, your Mac will stop it.** The steps just below get you past that, and you only need them once for each version you download.
4. Read the terms of use and agree to them.
5. Choose where ExifTool should go. The program needs it to read and change photos. It downloads it for you, or uses the one you already have.

Your Mac may also ask whether the program may use a folder, such as Desktop or Documents. It needs that to open your photos there and save your changes.

### Opening it on a Mac the first time

This beta hasn't been sent to Apple for its check. So your Mac says that Apple can't check it for malicious software. That message doesn't mean that something bad was found.

1. Open the program. When the warning appears, click **Done**, not **Move to Trash**.
2. Open the Apple menu, choose **System Settings**, and click **Privacy & Security** in the sidebar.
3. Scroll down to **Security**. Next to the message about Ukupha EXIF Editor, click **Open Anyway**. The button is only there for about an hour after you tried to open the program. If it's gone, open the program again first.
4. When the warning comes back, click **Open Anyway**, and enter your Mac's password if it asks.

After that, it opens like any other program. Apple describes the same steps on its page [Safely open apps on your Mac](https://support.apple.com/en-us/102445).

Only do this if you downloaded the program from this page and you're comfortable with it. If you want to be sure the file is the right one, [check your download](#check-your-download) first. If your Mac says the program **will damage your computer** or contains malware, don't open it, and [tell me](https://ukupha.com/contact.html#problem).

### Check your download

To make sure the zip file is complete and unchanged, compare its SHA-256.

**Windows:** open PowerShell in the folder the zip file is in, and run:

```powershell
Get-FileHash .\UkuphaExifEditor-Windows-0.9-beta-2026.12.31.0423.zip
```

```
5add6c1f8b7707966d41d6a2f1b20421b763a9b2b61331f9cd3c40a08be86f88
```

PowerShell shows it in capital letters, which makes no difference.

**Mac:** open Terminal and run this, if the zip file is in Downloads:

```sh
shasum -a 256 ~/Downloads/UkuphaExifEditor-Mac-0.9-beta-2026.12.31.0423.zip
```

```
6523227975e83bd79c0d477bce1c22ede14f2fcd2fe76138220c97cd2503d7fc
```

If your browser unpacked the zip file by itself, the zip may be in the Trash.

## If Windows shows a warning

The Windows version isn't signed yet, so Windows doesn't know who made it.

- **"Windows protected your PC":** if you want to go on, click **More info**, then **Run anyway**. If you aren't sure, don't run it.
- **Your antivirus program says it found a virus:** please don't override it. Leave the file blocked and [tell me](https://ukupha.com/contact.html#problem).
- **Smart App Control blocks it:** some Windows 11 PCs block unsigned programs, with no way to run them anyway. Please leave your protection on and wait for a signed version.

## Your first edit

1. Make a copy of a photo to practice on.
2. Drag it onto the window, or click **Open photos**.
3. Type in any box, such as **Title**, **Camera** or **Film**.
4. Click **Save**. The untouched photo is kept in the same folder. For `beach.jpg`, it is called `beach.jpg_original`.
5. Changed your mind? Click **Go back to original**.

To work through a whole folder, click **Show folders**, pick the folder, and use **Save and next** (Ctrl+Enter, or Command+Enter on a Mac).

## File types

| | |
|---|---|
| **Photos** | JPEG, HEIC, HEIF, HIF, AVIF, TIFF, PNG, WebP, Photoshop PSD, and some JPEG XL files |
| **Raw photos** | DNG, CR2, CR3, NEF, NRW, ARW, SR2, RAF, ORF, RW2, PEF, SRW, and X3F (but not from the Sigma SD9 and SD10) |
| **Mostly to look at** | GIF, BMP and Canon's old CRW files. They have little or no room for these details, and the program tells you what it couldn't save |
| **Spreadsheets** | CSV |
| **GPS tracks** | GPX |

On Windows, some types, such as HEIC, WebP and AVIF, only show their picture if Windows has support for them. The details can be changed either way.

## Privacy

Your photos are never uploaded, and the program sends nothing to me. It uses the internet for these things:

- downloading ExifTool during setup
- showing the map, searching for a place, and looking up short map links, when you use them

If a photo has a location, the map opens there, so the map services can tell roughly where that is. They never get the photo. The [privacy page](https://ukupha.com/privacy.html) has all the details, including what the map window of the Windows version sends to Microsoft.

## Questions and answers

**Does it change the picture itself?**
No. It changes only the details stored with the picture.

**Why doesn't Lightroom show my changes?**
Lightroom Classic keeps its own copy of the details. Select the photos in its Library and choose **Metadata > Read Metadata From File**. Be careful: this replaces what Lightroom has for those photos, so edits you never saved to the files can be lost. To keep them, choose **Save Metadata To File** in Lightroom *before* you change the photos here.

**Do the Windows and Mac versions do the same things?**
Yes, apart from a few things that belong to one system. On Windows, you can turn on a right-click menu for photos in File Explorer. On a Mac, use **Open With** in the Finder instead.

**How do I remove it from Windows?**
If you turned on its right-click menu, turn that off in Preferences first. Then delete the program, and the folder `ukupha-exif-editor` that it made for ExifTool. Your settings and gear lists are in `%APPDATA%\ExifEditor`, and map files are in `%LOCALAPPDATA%\ExifEditor`. You can delete those too.

**How do I remove it from a Mac?**
Move the program from Applications to the Trash. Delete the folder `ukupha-exif-editor` that it made for ExifTool, in the place you chose. Your settings and gear lists are in `~/Library/Application Support/ExifEditor`. You can delete that too.

There are [more answers on the website](https://ukupha.com/exif-editor.html#questions).

## What's planned

These don't exist yet, and they have no date.

- Version 1.0 in the Microsoft Store.
- A version for Ubuntu Linux.

What has changed so far is in the [change log](https://ukupha.com/exif-editor-change-log.html).

## Help and feedback

The beta is open to everyone, and I'd like to hear what works, what doesn't and what is missing.

- [Report a problem](https://ukupha.com/contact.html#problem). Please say which build you have (it's at the bottom right of the window), your version of Windows or macOS, and the kind of photo.
- [Become a beta tester](https://ukupha.com/contact.html#beta)
- [Ask a question](https://ukupha.com/contact.html#question)

## Who makes it

I'm Tony Gillilan, a photographer and coder since the early 80s. This page is where the program is downloaded from, and its home is [ukupha.com](https://ukupha.com/). I also wrote about [adding EXIF data to film scans](https://home.expertphoto.com/blog/add-exif-data-to-film-scans) on my photography blog.

## Terms and credits

The program is free to use on as many computers as you like, for personal or paid work. You may not sell it, change it or offer it as your own. If you'd like to share it, please send people to [ukupha.com](https://ukupha.com/exif-editor.html), so they get the current version. The full [terms of use](https://ukupha.com/exif-editor-terms.html) apply.

It works with [ExifTool](https://exiftool.org/) by Phil Harvey, who has my thanks. The other software and map services it uses are listed in the program, in the About window under **Licenses**.
