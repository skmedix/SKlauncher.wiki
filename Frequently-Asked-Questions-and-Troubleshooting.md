# Table of Contents
- [🌐 Web related](#-web-related)
  - [I can't download SKlauncher: Loading... / Nothing appears](#i-cant-download-sklauncher-loading--nothing-appears)
  - [Can I migrate my Other Launcher account to SKlauncher?](#can-i-migrate-my-other-launcher-account-to-sklauncher)
  - [I forgot my password](#i-forgot-my-password)
- [🎲 Launcher related](#-launcher-related)
  - [I'm a Linux / macOS user, what should I do?](#im-a-linux--macos-user-what-should-i-do)
  - [Can I install SKlauncher in another folder?](#can-i-install-sklauncher-in-another-folder)
  - [This application requires a Java Runtime Environment](#this-application-requires-a-java-runtime-environment)
  - [In your Java build - JavaFX library is missing](#in-your-java-build---javafx-library-is-missing)
  - [Assertion 'GDK_IS_X11_DISPLAY (display)' failed](#assertion-gdk_is_x11_display-display-failed)
  - [I double click the launcher file and nothing happens](#i-double-click-the-launcher-file-and-nothing-happens)
  - [Launcher starts but closes or keeps loading forever](#launcher-starts-but-closes-or-keeps-loading-forever)
  - [I can't log in](#i-cant-log-in)
  - [What's the difference between Premium (Microsoft) and Non-Premium (Offline)?](#whats-the-difference-between-premium-microsoft-and-non-premium-offline)
  - [Why my skin/cape hasn't changed?](#why-my-skincape-hasnt-changed)
  - [Why my skin/cape doesn't work on servers or with mods?](#why-my-skincape-doesnt-work-on-servers-or-with-mods)
  - [The Max RAM Usage is empty and there is nothing to choose from](#the-max-ram-usage-is-empty-and-there-is-nothing-to-choose-from)
  - [I can't allocate more than 1 GB](#i-cant-allocate-more-than-1-gb)
  - [I can only play the Demo mode](#i-can-only-play-the-demo-mode)
  - [Can I play the Demo mode using my Premium or my SKlauncher account?](#can-i-play-the-demo-mode-using-my-premium-or-my-sklauncher-account)
  - [Can I use mods in SKlauncher?](#can-i-use-mods-in-sklauncher)
  - [How do I install mods?](#how-do-i-install-mods)
  - [How does Game Directory work?](#how-does-game-directory-work)
  - [How to uninstall SKlauncher?](#how-to-uninstall-sklauncher)
- [⛏️ Minecraft related](#%EF%B8%8F-minecraft-related)
  - [Release 1.13 and above doesn't launch on Linux x86 (32-bits)](#release-113-and-above-doesnt-launch-on-linux-x86-32-bits)
  - [EXCEPTION_ACCESS_VIOLATION (0xc0000005) | Problematic frame: ig7icd64.dll](#exception_access_violation-0xc0000005--problematic-frame-ig7icd64dll)
  - [Invalid signature for profile public key](#invalid-signature-for-profile-public-key)
  - [Failed to login: Invalid session](#failed-to-login-invalid-session)
- [😭 My problem doesn't appear, I've more questions, etc.](#-my-problem-doesnt-appear-ive-more-questions-etc)
  - [Where is Minecraft installed?](#where-is-minecraft-installed)
  - [Where are the logs located?](#where-are-the-logs-located)

# 🌐 Web related
- Problems and Questions with the [SKlauncher](https://skmedix.pl/sklauncher) site, such as: you can't download SKlauncher. :P 

## I can't download SKlauncher: Loading... / Nothing appears
- Disable any ad blockers and refresh the page.
  * Also disable auto-translate and anything that can modify the page.
- Try in Incognito mode (Private / InPrivate).
- Try in another browser like Microsoft Edge, Google Chrome, etc.
  * It's possible to have problems if you use Mozilla Firefox in InPrivate mode.

## Can I migrate my Other Launcher account to SKlauncher?
- Yes, just make your SKlauncher account and when it asks for a username you type the same username you had in *Other Launcher*.
  - Obviously it must be the same: going from *TheExample* to *theexample* isn't the same thing.
- You won't lose anything because the UUID will remain the same (unless that *Other Launcher* has a different UUID system).

## I forgot my password
- If you used the same email you use in Discord, you can click *Login with Discord*.
  * For now there is no "I forgot my password" option.

# 🎲 Launcher related
- Problems and Questions with the Launcher (`.exe` / `.jar`), such as: double click and nothing happens.

## I'm a Linux / macOS user, what should I do?
- From the [Install Guide](../wiki/Install-Guide), you can literally do everything it says but you must think: do you use a `.exe` file to install things? no, you use `.deb` / `.rpm` in case of **Linux** and `.dmg` / `.pkg` in case of **macOS**.
  * And in case of the *compressed version (portable)* you would use `.tar.gz` / `.zip`
- To start Java and/or SKlauncher you may need to give it executable permissions, so open the Terminal and type this: `chmod +x SKlauncher.jar` (maybe `755` instead of `+x`).
  * Or whatever the file you want to run is called, remember to use quotation marks if the name "contains spaces".
- You may need to start SKlauncher from the Terminal using `java -jar SKlauncher.jar`
  * If you don't know anything about executing commands think a little, here is another way to do the same but with absolute paths: `~/Downloads/jdk8u333-full/bin/java -jar ~/Downloads/SKlauncher.jar`
- And most importantly: [Google it](https://www.google.com/). I can't explain how to make the equivalent of a Windows shortcut *or* make you start the SKlauncher.jar with double click *or* if your distro uses `.deb` or `.rpm` *or* how to show hidden files (the name of a file/folder starts with a dot).

## Can I install SKlauncher in another folder?
- Yes, just start the Launcher with `--workDir` (for example in Windows: [`SKlauncher.exe --workDir "C:\Games\SKlauncher"`](https://i.imgur.com/T1HkqQc.png))
  - Everything that should be in [.minecraft](#where-is-minecraft-installed) will now be in the `--workDir` path.
    - You may be interested in modifying the [Game Directory](#how-does-game-directory-work).

## This application requires a Java Runtime Environment
- As the message says, you need to install *Java 8 Update 60* as minimum.
  - The best choice is [Liberica Full JDK 8](https://bell-sw.com/pages/downloads/) ([Package: Full JDK](https://i.imgur.com/SETFmEa.gif)).
- ⚠️ If you already have Java installed, you must uninstall it and then restart the PC in order to install the correct one.
  - Unless you know how to use CMD commands and do something like this: `"C:\Programs\Java 8\bin\java.exe" -jar "C:\Games\Minecraft\SKlauncher.jar"`

## In your Java build - JavaFX library is missing
- Some Java doesn't include JavaFX (for example, *AdoptOpenJDK*), so you'll have to install a Java that contains it: the best choice is [Liberica Full JDK 8](https://bell-sw.com/pages/downloads/) ([Package: Full JDK](https://i.imgur.com/SETFmEa.gif)).
- ⚠️ If you already have Java installed, you must uninstall it and then restart the PC in order to install the correct one.
  - Unless you know how to use CMD commands and do something like this: `"C:\Programs\Java 8\bin\java.exe" -jar "C:\Games\Minecraft\SKlauncher.jar"`

## Assertion 'GDK_IS_X11_DISPLAY (display)' failed
- If you want to start SKlauncher in Ubuntu you will get an error like that due to Wayland. So you must replace it with another one (like XWayland) or use this command in the Terminal: `java -Djdk.gtk.version=2 -jar SKlauncher.jar`
  * If you don't know anything about executing commands think a little, here is another way to do the same but with absolute paths: `~/Downloads/jdk8u333-full/bin/java -Djdk.gtk.version=2 -jar ~/Downloads/SKlauncher.jar`

## I double click the launcher file and nothing happens
- Assuming you have installed [Liberica Full JDK 8](https://bell-sw.com/pages/downloads/) ([Package: Full JDK](https://i.imgur.com/SETFmEa.gif)) and restarted the PC: try with the `.jar` file.
  * Or any other *Java 8* containing *JavaFX* like [Oracle Java](https://www.java.com/en/download/) (for example, *AdoptOpenJDK* doesn't contain JavaFX).

## Launcher starts but closes or keeps loading forever
- Try these options in order:
  - Delete other launcher folders located in `.minecraft`
  - Delete `sklauncher` folder located in `.minecraft`
  - Delete `pl.skmedix.bootstrap.Bootstrap` folder located in `%APPDATA%`
  - Check that Java is allowed in your Firewall and Antivirus.
  - Install [Liberica Full JDK 8](https://bell-sw.com/pages/downloads/) ([Package: Full JDK](https://i.imgur.com/SETFmEa.gif)) and restart the PC.

## I can't log in
- If you want to use your SKlauncher account: click on "Offline Mode" and then type your username.
- If you want to use your Minecraft account: click on "Login with Microsoft".
  - If SKlauncher says "Account not found" it means you didn't bought the game or you've to set up your username in the Minecraft Launcher first.

## What's the difference between Premium (Microsoft) and Non-Premium (Offline)?
- <u>Login with Microsoft (Premium)</u>: User who bought the game and registered an username, can do everything except change his cape.
  - If SKlauncher says "Account not found" it means you didn't bought the game or you've to set up your username in the Minecraft Launcher first.
- <u>Offline Mode (Non-Premium)</u>: User who didn't bought the game, can do many things but has its limitations (such as not being able to change the skin and cape or play on premium servers).
  - But it will be able to play on non-premium servers (and change the skin/cape if it've [registered in SKlauncher](../wiki/Install-Guide#register)).
- ⚠️ Some things are already explained in the [Comparison table](../wiki/Home#comparison-table).

## Why my skin/cape hasn't changed?
- If there are no problems with the server (like the overload that occurred in August 2021) or problems with your connection:
  - When you upload your skin/cape for the first time you should see the change instantly (if you already have the Launcher/Game open, you should close it).
  - But when you want to change your skin/cape for the second, third, etc. time it may take a couple of hours to change (and it's even possible that the Launcher shows your old skin but inside the Game you already see the new one).
- So if you saved the skin/cape properly (because you go back to the website and it shows you the new one), you don't have much else to do but wait.

## Why my skin/cape doesn't work on servers or with mods?
- <u>Singleplayer</u>: If it works in Vanilla (no mods), then it could be a problem with the Mod Loader or one of the mods.
  * If it's a particular mod, you don't use it and done. But if it was the Mod Loader there is not much you can do (you could report it in [the Discord server](https://discord.com/invite/BdCcpDZ)).
- <u>Multiplayer</u>: Basically the same as above, but in addition check if your username is Premium using [NameMC](https://namemc.com/) / [MCChecker](https://mcchecker.net/), if it's Premium then it will have priority over SKlauncher.
  * Some servers have plugins to change the skin by typing `/skin userpremium` in the chat (and even allow to put the url of the skin, but it depends on the plugin).

## The Max RAM Usage is empty and there is nothing to choose from
- You can add `-Xmx<size>[g|G|m|M|k|K]` to the *JVM Arguments*, for example: `-Xmx2048m` (2.0 GB)
  - Don't forget that there is a space between each argument: `-arg1 -arg2 -Xmx2048m -arg3 -arg4`. And yes, these are the same (they represent 2.0 GB): `-Xmx2g -Xmx2G -Xmx2048m -Xmx2048M -Xmx2097152k -Xmx2097152K`
- But if *Max RAM Usage* has a value assigned to it (without being visible to you), it will use this value and not the *JVM Arguments* you set.
  - So it might be a good idea to report the problem in [the Discord server](https://discord.com/invite/BdCcpDZ).

## I can't allocate more than 1 GB
- You must have x64 (64-bits) Java installed.

## I can only play the Demo mode
- "Login with Microsoft" is for Microsoft (Premium) accounts, click on "Offline Mode" (read the [I can't log in](#i-cant-log-in) point) or buy [Minecraft: Java Edition](https://www.minecraft.net/en-us/store/minecraft-java-edition).

## Can I play the Demo mode using my Premium or my SKlauncher account?
- Yes, just start the Launcher with `--demo` (for example in Windows: [`SKlauncher.exe --demo`](https://i.imgur.com/GpUzil6.png))
  * If you've skin/cape, it should still be visible.

## Can I use mods in SKlauncher?
- Yes, any mod that works with Minecraft Launcher should work with SKlauncher.
  * Some cases require you to enable the *Compatibility Mode* option.

## How do I install mods?
- Hey, ask questions about SKlauncher. But in short: you need to start the game with the version you want to use mods (for example: Release 1.7.10), then close everything to install a Mod Loader (for example: Forge), start the game again BUT using the Mod Loader profile and finally you will be able to install the mods.
  * As it says above: it's the same as in Minecraft Launcher, the only difference is that now you're using a Launcher called SKlauncher.

## How does Game Directory work?
- Imagine it as the [--workDir](#can-i-install-sklauncher-in-another-folder) but only affecting the profile you're editing.
  - Without modifying the Game Directory (points to [.minecraft](#where-is-minecraft-installed)): All your worlds, options, mods, etc. are in the same place.
  - Modifying the Game Directory (points to the path you set - [reference image](https://i.imgur.com/Aj4k5hf.png)): Most files are still downloaded to your .minecraft, you will even have to install the Mod Loader (Forge / Fabric / Others) there. But the invididual mods (OptiFine / Sodium / Others), your options, your worlds, etc. will be separate.
- If this "little explanation" and the reference image don't help you understand it, maybe you should try it yourself.
  - Something simple, like switching from a new to an old version having changed all the new controls / options. In the old one you may see your options unchanged, but when you go back to the new one they're reset. This wouldn't happen if you've the Game Directory modified.

## How to uninstall SKlauncher?
- Like [Where is Minecraft installed?](#where-is-minecraft-installed) says, these are the 2 folders that you will found. So you just have to delete them (as well as the `.exe` / `.jar` you use to run SKlauncher).
  - If you want to be more precise and not delete the whole `.minecraft`, you should delete these things: `runtime`, `sklauncher` and `sklauncher-fx.jar`.

# ⛏️ Minecraft related
- Problems and Questions with the game (everything that happens after pressing PLAY), such as: the game crashes with an error code.

## Release 1.13 and above doesn't launch on Linux x86 (32-bits)
- The Minecraft engine (LWJGL) has dropped Linux x86 support in LWJGL 3.
  * Play older versions or install Linux x64 (64-bits).

## EXCEPTION_ACCESS_VIOLATION (0xc0000005) | Problematic frame: ig7icd64.dll
- Uninstall Java and restart the PC.
- Install [Java SE Runtime Environment 8u251](https://www.oracle.com/java/technologies/javase/javase8u211-later-archive-downloads.html) (`jre-8u251-xxx`) and restart the PC.
  * If it doesn't work, [jre-8u31-xxx](https://www.oracle.com/java/technologies/javase/javase8-archive-downloads.html) should be installed. The Launcher starts with *8u251* but you edit the profile so the game starts with *8u31*.

## Invalid signature for profile public key
- The server you're trying to connect to only allows players with a public key signed by Mojang (`enforce-secure-profile=true`).
  * If it's your server, then set `enforce-secure-profile=false` in your `server.properties` file.

## Failed to login: Invalid session
- The server you're trying to connect to is for Premium users (`online-mode=true`).
  * If it's your server, then set `online-mode=false` in your `server.properties` file.
- I think you should read [this question](#whats-the-difference-between-premium-microsoft-and-non-premium-offline) as well.

# 😭 My problem doesn't appear, I've more questions, etc.
- Well, you can always [join the Discord server](https://discord.com/invite/BdCcpDZ) and use the appropriate channels.
  * We only ask you to do 3 things: explain well what happens, send the logs and patiently waits for help.
- But seriously, searching on the internet isn't a bad thing. A lot of things you search for Minecraft will work in SKlauncher.
  * Officially there is [Minecraft Forum](https://www.minecraftforum.net/) and [Minecraft Wiki](https://minecraft.fandom.com/wiki/Minecraft_Wiki), you can also find some information on [PCGamingWiki](https://www.pcgamingwiki.com/wiki/Minecraft:_Java_Edition) and much more on [Google](https://www.google.com/) (or any other search engine).

## Where is Minecraft installed?
- Windows: `%APPDATA%\.minecraft`
- Linux: `~/.minecraft`
- macOS: `~/Library/Application Support/minecraft`
- You may find `pl.skmedix.bootstrap.Bootstrap` in the folder before `.minecraft` (`%APPDATA%` / `~/` / `~/Library/Application Support`), but it's useless for you. :P

## Where are the logs located?
- Launcher: `.minecraft\sklauncher\sklauncher.log`
- Game: `.minecraft\crash-reports\crash-YYYY-MM-DD_HH.MM.SS-client.txt` and `.minecraft\logs\latest.log`
  * You can copy the logs content and paste it in [mclo.gs](https://mclo.gs/) / [Pastebin](https://pastebin.com/) (or [upload the files](https://support.discord.com/hc/en-us/articles/211866427-How-do-I-upload-images-and-GIFs-) directly to Discord). This way you send a link instead of a huge message.
