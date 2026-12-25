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

The Parrot Security look on my command line comes from aHax4Us' TermuxBlack repo: https://github.com/Hax4us/TermuxBlack

Credit for that look goes to aHax4Us. I did not copy or relicense their code. Go to their repo for the code and its license.

**to do: Tracy's exact install steps for the look (if I want to add them).**

## Background picture

My phone wallpaper is "Sugar skull girl in tophat" by Elisanth, Bigstock image 38874064. I use it as my phone wallpaper, so it shows behind Gboard.

**to do: link to the image page.**

## My setup

- Termux with Artix Linux.
- The `pra` alias. **to do: add what `pra` runs.**
- The Octocat neofetch welcome and my "Eris" banner. For the welcome screen, see my guide: https://github.com/Tracyorama/Tracyorama/blob/main/termux/GH-ASCII-HOWTO.md

**to do: Tracy's exact steps for the "Eris" banner (if I want to add them).**
