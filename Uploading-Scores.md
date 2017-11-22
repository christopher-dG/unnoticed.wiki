Before uploading your scores, you will need to download a small program which can be found on the [release page](https://github.com/christopher-dG/unnoticed/releases/latest). There are two options:

## `osu-scan`

This is the simpler of the two. When you run this program, your scores are uploaded, and then the program exits. You need to run this any time you wish to upload new scores.

## `osu-watch`

This version runs continuously, and uploads scores whenever a change is made to your score database file (`scores.db`). You can leave this running in the background and forget about it.

`darwin` means MacOS, `386` means 32-bit, and `amd64` means 64-bit.  
Regardless of the version you downloaded, you can run it by simply executing the file (double clicking on Windows).

## osu! Install Folder

Your osu! database files (`osu!.db` and `scores.db`) are expected to be in the following locations:

* **Windows**: `C:\Program Files (x86)\osu!\` or `C:\Users\YourUsername\AppData\Local\osu!\`
* **MacOS**: `/Applications/osu!.app/Contents/Resources/drive_c/Program Files/osu!/`
* **Linux**: `./` (whichever directory you ran the program from)

If this is not the case, then you will be prompted to enter the directory location when you run the program.
If that's too much hassle, you can set a system variable called `OSU_ROOT` containing the location. For more information about that, see [[Setting Environment Variables|setting-environment-variables]].

## Log File

All of the program's output is saved in a log file. It can be found here:
* **Windows**: `C:\Users\YourUsername\AppData\Local\Temp\osu-{scan,watch}.log`
* **MacOS**: `$TMPDIR/osu-{scan,watch}.log` (type `echo $TMPDIR` in Terminal to get the actual location)
* **Linux**: `/tmp/osu-{scan,watch}.log`

## Troubleshooting

If you see a lot of weird messages such as `map 123: ABC`, a good first step is to refresh your map database from osu! by pressing `F5` in the beatmap selection menu. If that still doesn't work, feel free to ask for help in a [new issue](https://github.com/christopher-dG/unnoticed/issues/new) or on [Discord](https://discord.gg/MbJpPMG). However if you're on MacOS, do read [MacOS/OSX](#macososx) first.

## MacOS/OSX

It would appear that on MacOS, `osu!.db` follows a slightly different format and as such needs to be parsed with a different method. This is accounted for, but if you are having problems, it could be that your database file actually follows the normal format. To use the default parsing method on MacOS, set the `UNNOTICED_FORCE_DEFAULT_PARSING` environment variable to any value (see [[Setting Environment Variables|setting-environment-variables]] if necessary) and then try again.

## `scores.db` Updates

When osu! is running, your score database (`scores.db`) is not updated after each play, it's only modified when you exit osu!. This means that there's no use trying to upload your scores after each play, unless you want to restart osu! every time.

## Security Concerns

You might be asking "Why should I run this random program you're giving me?", and I don't blame you. Any antivirus software you're running (including Windows Defender) will probably try to stop you from running the program, because it comes from an unknown source. If you're worried about this (I would be), I encourage you to audit [my code](https://github.com/christopher-dG/unnoticed/blob/master/client). However, this isn't enough. How do you know that the program you downloaded was actually compiled from that code? To verify this, you can go to the Travis CI build for the latest release [here](https://travis-ci.org/christopher-dG/unnoticed/jobs/305534370#L1598-L1613), where the MD5 checksum of each executable can be seen (if this link becomes out of date, please ping me in an issue or on Discord). Then, compute the checksum on your local version, and compare ([this site](http://onlinemd5.com) lets you upload a file to get the checksum). If they match, then you know that the program you've downloaded was built from the code in this repository. Alternatively, you can compile the code yourself.