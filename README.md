# Screenshot Pro

Your recent screenshots, one click away in the Mac menu bar.

Take a screenshot and it's already on your clipboard, ready to paste. Need an older one? Click the menu bar icon to see your latest shots, then click one to copy it or drag it straight into Slack, email, a doc or a design tool. No more digging through a cluttered Desktop.

Created by Deepend Projects.

## What it does

- **Copies new screenshots for you.** Every new screenshot lands on the clipboard on its own. Turn it off any time.
- **Keeps your recent shots close.** Show your last 3, 6, 9 or 12 screenshots in a small shelf under the menu bar.
- **Click to copy, drag to share.** Click any shot to copy it, or drag it into another app.
- **Opens in Preview.** Open a shot in Preview when you need to mark it up.
- **Tidies up after itself.** Optionally move screenshots older than 30 minutes, 1 hour or 6 hours to the Trash, so your Desktop stays clear.
- **Stays out of the way.** Lives in the menu bar, not the Dock, and can open at login.

## Download

[Screenshot Pro 1.0 for Mac](https://github.com/deependlabs/ShotShelf/releases/latest/download/ShotShelf.zip)

Needs an Apple silicon Mac on macOS 14 or later. Unzip it, move `Screenshot Pro.app` to Applications, then open it.

Screenshot Pro lives in the menu bar: click the photo icon. The first time it reads your screenshot folder, macOS will ask for folder access.

## Build it yourself

```sh
./build.sh
```

That runs the tests, builds `build/Screenshot Pro.app`, zips `build/ShotShelf.zip`, and installs a copy in `~/Applications`.
