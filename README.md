# Seekr releases

Installers for Seekr, a local-first job search workbench, for Windows and macOS. Download them from [Releases](../../releases). Each release lists the SHA-256 of its installer: compare it with the file you downloaded before you open it.

New here? Read the [user guide](docs/guide.md).

## Windows

Download the latest `Seekr_*_x64-setup.exe` and run it. It installs for the current user and needs no admin rights.

The installers are unsigned, so Windows SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.

## macOS

For Macs with Apple silicon (M1 or newer) on macOS 15 (Sequoia) or later. There is no build for Intel Macs.

1. Download the latest `Seekr_*_aarch64.dmg`, open it and drag **Seekr** into **Applications**.
2. Open Seekr from Applications. The app is not notarized by Apple, so macOS says "“Seekr” Not Opened". Click **Done**, not **Move to Trash**.
3. Open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to the message about Seekr. Confirm in the windows that follow: click **Open Anyway** again and enter an administrator's password or use Touch ID.

macOS asks once for each version you install. To upgrade, quit Seekr, download the newer `.dmg` and drag Seekr into Applications again, replacing the old copy, then repeat steps 2 and 3. Your data is kept.

## First run

Seekr needs a runtime pack (a few hundred MB: semantic search libraries, an embedding model and a browser). Click **Install** in the banner at the bottom of the window, and **Restart** if it asks. Seekr downloads the pack from the [runtime-pack](../../releases/tag/runtime-pack) release; you do not need to download it by hand.
