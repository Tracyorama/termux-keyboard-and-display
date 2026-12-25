# Termux keyboard and display

This is my short guide to my custom Termux look. It covers the keyboard and the display parts that I did not cover in my other termux guides.

## Prerequisites

This is what I use for this guide.

- Termux. The app where I run everything. Install it from F-Droid or GitHub.

  Do not install Termux from the Google Play Store. That version is old and no longer updated. Pick your updates from F-Droid or from GitHub, and do not mix the two. If you install from one, keep updating from that one.
- Gboard. My keyboard. I use it for the background behind the keys and for the extra keys row. Install it from Google Play: https://play.google.com/store/apps/details?id=com.google.android.inputmethod.latin
- `toilet`. Makes big letters from text. Install it with `pkg install toilet`.
- `lolcat`. Adds rainbow colors to text. Install Ruby first with `pkg install ruby`. Then install `lolcat` with `gem install lolcat`.
- `figlet`. Makes the big TracyMux letters for my welcome. Install it with `pkg install figlet`.
- `neofetch`. Shows system information with a text logo. I use it for my welcome screen.
- `proot-distro`. Runs a Linux setup inside Termux. I use it for my Artix Linux setup, and my `pra` alias logs in with `proot-distro login artix`.

## Keyboard

I use Gboard in Termux, with the extra keys row turned on.

### Steps

1. Install Gboard from Google Play: https://play.google.com/store/apps/details?id=com.google.android.inputmethod.latin (Gboard Help: https://support.google.com/gboard/answer/6380730)
2. Turn on the extra keys row in Termux. Long tap the keyboard button in the left drawer menu, or press Volume Up+Q. Volume Up+K also works. (Termux Wiki: https://wiki.termux.com/wiki/Touch_Keyboard)
3. You can change the row in `~/.termux/termux.properties`. After Termux v0.66 you can set `extra-keys` and `extra-keys-style` there. Then run `termux-reload-settings` to load the change. (Termux Wiki)
4. Open Gboard settings: tap the features menu at the top left of the keyboard, then More, then Settings. (Gboard Help)

I did not set a custom `extra-keys` line. Every extra-keys line in my `~/.termux/termux.properties` is commented out with `#`, so Termux ignores it and uses its default row. (A line that starts with `#` is a comment.) The extra keys row in my screenshots is that default row. To copy the look, use the "Two rows with more keys" example in the file. It is the closest match to my screenshot.

### Background picture behind the keys

The picture behind my keys is a Gboard theme setting, not a Termux setting. First, my keyboard itself must be set to Gboard. To check, open the phone Settings app, then System, then Languages & input, then Virtual Keyboard, and pick Gboard. (Gboard Help: https://support.google.com/gboard/answer/6102154)

1. Open an app where I can type, like Gmail or Keep.
2. Tap a text area to open the keyboard.
3. At the top of the keyboard, tap Menu, then Theme.
4. Pick a theme that has a background, like a photo or a color. Then tap Apply.

I can also open Theme from the phone Settings app: Settings, System, Languages & input, Virtual Keyboard, Gboard, Theme. (Gboard Help)

## Command line

The Parrot Security look on my command line comes from Hax4us' TermuxBlack repo: https://github.com/Hax4us/TermuxBlack

Credit for that look goes to Hax4us. I did not copy or relicense their code. Go to their repo for the code and its license.

The install steps are in Hax4us' TermuxBlack repo. Follow the instructions there.

My prompt line is my own `PS1` setting, shown under Banners.

## Background picture

You can use any picture you like as your Gboard background. Just make sure the keys stay easy to read over it.

My wallpaper is "Sugar skull girl in tophat" by Elisanth (Bigstock image 38874064). The page for the photo is https://depositphotos.com/photo/sugar-skull-girl-in-tophat-7605762.html

## Startup message (MOTD)

Termux shows a welcome message when a session opens. It is the Message of the Day (MOTD). I can turn it off in a few ways. The login script from termux-tools shows `$PREFIX/etc/motd` only if `~/.hushlogin` does not exist. Source: https://github.com/termux/termux-tools/blob/master/scripts/login.in

- `touch ~/.hushlogin` makes an empty file that tells the login script to skip the MOTD for my user. To undo it, run `rm ~/.hushlogin`.
- `rm $PREFIX/etc/motd` removes the default MOTD file, so there is no text to show. To undo it, put the file back or reinstall `termux-tools`.
- Edit `$PREFIX/etc/motd` to change the text or make it empty. To undo it, restore the file or reinstall `termux-tools`.

I think I made a backup copy of the motd file, then emptied or moved the original.

## Banners

I can choose the words that show above my prompt when Termux opens. That is my banner. Anyone can make one. You can put any words you want in your banner, in any language. You can also add color or styled letters in the same way.

At login, the login script runs the file `~/.termux/motd.sh` if that file exists. If it does not exist, Termux shows the file `$PREFIX/etc/motd` instead. Source: https://github.com/termux/termux-tools/blob/master/scripts/login.in

### Steps

1. Pick where to put your banner. For a script, make a file at `~/.termux/motd.sh`. The login script runs it with bash and makes it runnable if needed. Source: https://github.com/termux/termux-tools/blob/master/motds/Makefile.am
2. Put the words you want in that file on an `echo` line. The `echo` command prints words on the screen. For example:

   ```
   echo 'TracyMux'
   echo 'ĦȺɨłɆɍɨs,ꝀȺłłɨsŧɨ!93,93/93!' | lolcat
   ```

   `lolcat` adds rainbow colors to the text. Its install steps are in Prerequisites.

   Special letters and symbols work the same way as plain letters. Paste them between the quotes.
3. You can print color and styled lettering the same way. The `printf` command can print color codes. You can also print a logo made of text. Source: the same Termux link.
4. To use plain words without a script, put them in `$PREFIX/etc/motd` instead. Termux shows that file as it is. Termux uses that file only when `~/.termux/motd.sh` does not exist.
5. Save the file. Open a new Termux session to see your banner. The banner shows when a session opens, so a session that is already open does not change.
6. To undo a `~/.termux/motd.sh` banner, delete that file, or empty it. Termux then goes back to `$PREFIX/etc/motd`. To undo a change to `$PREFIX/etc/motd`, restore the file or reinstall `termux-tools`. The file `~/.hushlogin` also skips the banner. Source: the login script link.

My own banners:

- The TracyMux banner is the custom text on my prompt line. The prompt line is the line where I type commands.

  This is the value of `PS1` that makes the TracyMux prompt. I set it in `~/.bashrc`:

  ```
  \[\e[1;34m\]\e[92m\]┌──(\e[37m\]\e[33m\]Tracy\e[m\]\e[37m\]💀️\e[92m\]\e[33m\]Mux\e[m\]\e[92m\])-\e[0m\]\e[92m\][\e[0m\]\e[37m\]~\e[0m\]\e[92m\]]\e[0m\]\e[0m\]\e[92m\]\w\n└─≽
  ```

  `\w` shows the current folder. The special codes like `\e[92m` set text colors. You can swap this style for any colors you want.

  My welcome banner also uses `figlet` in `~/.bashrc` to make the big TracyMux letters:

  ```
  figlet -f standard TracyMux | lolcat
  ```

  `figlet` makes the big letters. `-f standard` picks the letter style. `lolcat` adds the rainbow colors.
- The Thelema banner shows the word θελημα in big rainbow letters. θελημα is Greek for will. Type it with Greek letters, not English ones. I put this line in `~/.bashrc`:

  ```
  toilet -f big θελημα -F gay | lolcat
  ```

  `toilet` makes the big letters. `-f big` picks the letter style. `lolcat` adds the rainbow colors. `lolcat` is a ruby gem. A gem is a small add-on program for Ruby. It adds rainbow colors to text. To use `lolcat` in Termux, install Ruby first with `pkg install ruby`. Then install `lolcat` with `gem install lolcat`. `toilet` comes from Termux with `pkg install toilet` if you do not already have it. In my `~/.bashrc`, this line and my Eris echo line sit before `neofetch --ascii ~/kallisti.txt`. Bash reads `~/.bashrc` when it starts, so the banner shows each time Termux starts.

To see your own prompt, run `echo "$PS1"` in the shell and copy what it prints. `PS1` is the shell variable that holds the text of the prompt line. A shell variable is a named value the shell keeps. In bash, you can set `PS1` in `~/.bashrc`, the file bash reads when it starts.

## My setup

- Termux with Artix Linux.
- `pra` is my alias for `proot-distro login artix`. An alias is a short name for a command. I type it to log in to the Linux setup I run inside Termux.
- The Octocat neofetch welcome and my "Eris" banner. For the welcome screen, see my guide: https://github.com/Tracyorama/Tracyorama/blob/main/termux/GH-ASCII-HOWTO.md

![My Termux display](docs/termux-display.png)

My Termux display.

![My Artix display](docs/artix-display.png)

My Artix display.
