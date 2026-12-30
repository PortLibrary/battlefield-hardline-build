# Battlefield Hardline for iPhone and iPad · Build your own IPA

Build **Battlefield Hardline** (Xbox 360, 2015) as a native iOS app from your own discs. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT. This port covers the campaign only.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#BattlefieldHardlineiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Battlefield Hardline on PortLibrary](https://portlibrary.com/port/battlefield-hardline-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/BattlefieldHardlineiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Battlefield Hardline already selected. The game files have to come from discs you own.

## What you need

- A free GitHub account
- Both Xbox 360 discs as full, unpacked ISO images. Disc 2 is enough for the build, but the game does not start without the HD Content from Disc 1
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool
- A computer with Python 3 to copy the HD Content out of Disc 1

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Disc 2 | `6D5C564F` | 0.0.0.3 | The four files for the build, and the ISO to play |
| Disc 1 | `2B4E0DEA` | 0.0.0.3 | Only the two HD Content packages |

Other revisions are refused, because the files are checked by SHA-256. Disc 1 has files with the same names but different contents, so take all four from Disc 2.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `BattlefieldHardlineiOS`. This imports the port and creates a draft release.
3. **Get the four files.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#BattlefieldHardlineiOS), tap **Choose ISO from Files** and pick your Disc 2 image. The page reads the image on your device and does not upload it. Keep the file names exactly like this:
   - `Default.xex`
   - `BF.Splash.xex`
   - `BF.Main.xex`
   - `Engine.BuildInfo.xex`
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach all four files in the **Attach binaries** box and wait until every upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took just under six minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Copy the HD Content out of Disc 1. On a computer, download this repository and run this in its `port` folder:

   ```sh
   python3 tools/extract_hd_content.py '/path/to/Battlefield Hardline Disc 1.iso' packages
   ```

   It writes two files, `454109E000000001` (1.5 GB) and `454109E000000002` (2 GB).
2. Sign the IPA and install it.
3. Copy these three files into the app's Documents folder:
   - your Disc 2 image, named exactly `Battlefield Hardline.iso`, with the space
   - `454109E000000001`
   - `454109E000000002`
4. Open **Battlefield Hardline** from the Home Screen. The first launch installs the HD Content, deletes the copies and prepares the shaders.

Use a gamepad if you can. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| Campaign | The Prologue is playable on an iPhone Duo. Later episodes have not been played |
| Frame rate | 30 FPS on the title screen, the game's cap. 28.0 to 28.8 FPS in the Prologue on an iPhone Duo |
| Saves | Continuing from a checkpoint worked on a Mac |
| Multiplayer | Not available. It is on Disc 1, which this port does not include |
| Picture | Errors were reported on the iPhone with the first build. The cause is not known |

A new effect can pause the game the first time it is drawn. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| A file is missing in the guide | Choose the full ISO of Disc 2, not Disc 1 or an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| The build stops at the file check | Check that all four files are listed under the `game-input` release with their original names. Add the missing one, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The game asks for content or the multiplayer disc | The HD Content is not installed. Copy both `454109E0…` files into the app's Documents folder and open the app again |

## Keep game files private

The four `.xex` files and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Battlefield and all related names belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
