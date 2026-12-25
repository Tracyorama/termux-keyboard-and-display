# Termux keyboard and display

This is my short guide to my custom Termux look. It covers the keyboard and the display parts that I did not cover in my other termux guides.

## Keyboard

I use Gboard in Termux, with the extra keys row turned on.

### Steps

1. Install Gboard from Google Play: https://play.google.com/store/apps/details?id=com.google.android.inputmethod.latin (Gboard Help: https://support.google.com/gboard/answer/6380730)
2. Turn on the extra keys row in Termux. Long tap the keyboard button in the left drawer menu, or press Volume Up+Q. Volume Up+K also works. (Termux Wiki: https://wiki.termux.com/wiki/Touch_Keyboard)
3. You can change the row in `~/.termux/termux.properties`. After Termux v0.66 you can set `extra-keys` and `extra-keys-style` there. Then run `termux-reload-settings` to load the change. (Termux Wiki)
4. Open Gboard settings: tap the features menu at the top left of the keyboard, then More, then Settings. (Gboard Help)

**to do: Tracy's exact Gboard settings.**

**to do: Tracy's exact extra keys row layout (the `extra-keys` line).**

## Command line

The Parrot Security look on my command line comes from Hax4us' TermuxBlack repo: https://github.com/Hax4us/TermuxBlack

Credit for that look goes to Hax4us. I did not copy or relicense their code. Go to their repo for the code and its license.

**to do: Tracy's exact install steps for the look (if I want to add them).**

## Background picture

My phone wallpaper is "Sugar skull girl in tophat" by Elisanth, Bigstock image 38874064. I use it as my phone wallpaper, so it shows behind Gboard.

**to do: link to the image page.**

## Startup message (MOTD)

Termux shows a welcome message when a session opens. It is the Message of the Day (MOTD). I can turn it off in a few ways. The login script from termux-tools shows `$PREFIX/etc/motd` only if `~/.hushlogin` does not exist. Source: https://github.com/termux/termux-tools/blob/master/scripts/login.in

- `touch ~/.hushlogin` makes an empty file that tells the login script to skip the MOTD for my user. To undo it, run `rm ~/.hushlogin`.
- `rm $PREFIX/etc/motd` removes the default MOTD file, so there is no text to show. To undo it, put the file back or reinstall `termux-tools`.
- Edit `$PREFIX/etc/motd` to change the text or make it empty. To undo it, restore the file or reinstall `termux-tools`.

I think I made a backup copy of the motd file, then emptied or moved the original.

## Banners

I can change the banner that shows above my prompt when Termux opens. The login script runs `~/.termux/motd.sh` if that file exists, and it shows `$PREFIX/etc/motd` only if `~/.termux/motd.sh` does not exist. Source: https://github.com/termux/termux-tools/blob/master/scripts/login.in

### Steps

1. Make a file at `~/.termux/motd.sh`. The login script runs it with bash and makes it executable if needed. Source: https://github.com/termux/termux-tools/blob/master/motds/Makefile.am
2. Print the banner from that script with `echo` or `printf`. The script can print text, colors, and a logo. Source: the same Termux link.
3. To add text like `ĦȺɨłɆɍɨs,ꝀȺłłɨsŧɨ!93,93/93!`, put it as plain text in an `echo` line in `~/.termux/motd.sh`, or in `$PREFIX/etc/motd`. The login script shows the text in `$PREFIX/etc/motd` as it is. Source: the login script link.
4. Open a new Termux session to see the banner. The `~/.hushlogin` file skips this banner too. Source: the login script link.

**to do: Tracy's exact "Tracymux" prompt text and setup.**

**to do: Tracy's exact Thelema banner text and setup.**

## My setup

- Termux with Artix Linux.
- The `pra` alias. **to do: add what `pra` runs.**
- The Octocat neofetch welcome and my "Eris" banner. For the welcome screen, see my guide: https://github.com/Tracyorama/Tracyorama/blob/main/termux/GH-ASCII-HOWTO.md

![My Termux display](docs/termux-display.png)

My Termux display.

![My Artix display](docs/artix-display.png)

My Artix display.

**to do: Tracy's exact steps for the "Eris" banner (if I want to add them).**
