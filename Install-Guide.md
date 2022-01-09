# Table of Contents
- [☕ Java](#-java)
  - [Why Java 8 with JavaFX?](#why-java-8-with-javafx)
  - [Which Java 8 should I use?](#which-java-8-should-i-use)
  - [Can I install Liberica Full JDK 8 and 16?](#can-i-install-liberica-full-jdk-8-and-16)
- [🎲 SKlauncher](#-sklauncher)
  - [Register](#register)
  - [Login](#login)
  - [Download](#download)
  - [Launcher](#launcher)

***

# ☕ Java
- To start the Launcher, Java must be installed on your system.

## Why Java 8 with JavaFX?
- *Minecraft: Java Edition* uses Java to work and in most of its versions it used *Java 8*, but since *Release 1.17* you need *Java 16*.
- The problem is that **SKlauncher** uses **JavaFX** library which is only in **Java 8**.
  - This is only to start the launcher, to play you can use a different Java or let SKlauncher download the required version.

## Which Java 8 should I use?
- The ideal is to use **[Liberica Full JDK 8](https://bell-sw.com/pages/downloads/)** ([Package: Full JDK](https://i.imgur.com/SETFmEa.gif)), but you can use [Oracle Java](https://www.java.com/en/download/) or any other that contains JavaFX.
  - For example: AdoptOpenJDK doesn't contain JavaFX and you can't use it to start the launcher.
    - Unless you know what you are doing, ideally you should remove any Java you have installed, restart the PC and then install [Liberica Full JDK 8](https://bell-sw.com/pages/downloads/).

## Can I install Liberica Full JDK 8 and 16?
- ⚠️ If you aren't sure what you are going to do, it's best to just get Java 8 and then let SKlauncher download the required Java version.
- On my PC I get better performance using Liberica Full JDK, so I've both installed in a specific order so SKlauncher doesn't get angry. :P
  - I'm a Windows user, I'm not sure how things work on Linux and macOS (plus I don't have any other Java installed).

1. Install *Liberica Full JDK 8* with [all options](https://i.imgur.com/2d6agct.png) and restart the PC.
2. Install *Liberica Full JDK 16* without [Setup JAVA_HOME, Associate .jar files and Create JavaSoft registry keys](https://i.imgur.com/rDBqvpk.png) and restart the PC.
3. If everything is OK, SKlauncher will start without any problems.
    - Note: if you open CMD and type `java.exe -version` you will see that it says 16. This means that commands like `java.exe -jar SKlauncher.jar` will use Java 16 and not Java 8.
      - If you know how to use CMD, I think your best option is to install Java 8 but the rest use the one that says ZIP (so you have only one Java installed while Java 16 would be used as `"C:\Programs\Java 16\bin\java.exe" -version`).

# 🎲 SKlauncher
- Everything you need to enjoy SKlauncher and play Minecraft: Java Edition.

## Register
- Go to [SKlauncher](https://skmedix.pl/sklauncher) and click **[Sign up](https://skmedix.pl/sklauncher/register)**.
  - ⚠️ Not necessary unless you want to have your own **Skin** and **Cape**.
- Now you must type your **Email address** and a **Password**.
  - For now there is no [I forgot my password](Frequently-Asked-Questions-and-Troubleshooting#i-forgot-my-password) option, so don't forget what you wrote.
- Once finished, click **Register**.
  - You may need to receive a confirmation email, it may take hours/minutes and may even be in your junk/spam folder (but you can try [Login](#login) anyway).
- Done, now you have an **SKlauncher** account.

## Login
- Go to [SKlauncher](https://skmedix.pl/sklauncher) and click **[Log in](https://skmedix.pl/sklauncher/login)**.
- Now you must type your **Email address** and the **Password** you used to register and click **Sign in**.
- You will appear in **Profile Manager**, type the username you want to use and click **Create profile**.
  - ⚠️ The Username you type here will be the one you will use in the Launcher and in-game.
- Now it will allow you to change your **Skin** and **Cape**, once done click on **Save changes**.
  - [It may take a while for you to see your skin and cape](Frequently-Asked-Questions-and-Troubleshooting#why-my-skincape-hasnt-changed), don't be impatient.

## Download
- Go to [SKlauncher](https://skmedix.pl/sklauncher) and click **[Downloads](https://skmedix.pl/sklauncher/downloads)**.
- Click on the one you want to download, in my case I prefer to use the one that says **Universal** (`.jar`) because it works on any Operating System.
- Once downloaded you can close the Browser and go to the folder where you have `SKlauncher 3-beta.20.jar` downloaded (or whatever name it currently has).

## Launcher
- Start the `SKlauncher 3-beta.20.jar` and wait for it to finish downloading everything you need.
- Once finished, you will have a screen like this where you will type your data and click on **Log In**.
  - If you don't have **Premium**, you must check the **Offline** option and type your *SKlauncher Username*.

> <a href="https://i.imgur.com/pzt75hA.gif"><img src="https://i.imgur.com/pzt75hA.gif" alt="SKl-01.gif]" width="426" height="240"></a>\
> <sup>Click the image to see a larger gif</sup>

- Once logged in, you will have a screen like this one where you can configure various options for the **Launcher**, Minecraft **Profiles**, etc.
  - And done, it's up to you how to configure everything. Once you are ready, click **PLAY** and it will start downloading everything to play.

> <a href="https://i.imgur.com/PrUhRga.gif"><img src="https://i.imgur.com/EmqyNAE.png" alt="SKl-02.gif" width="426" height="240"></a>\
> <sup>Click the image to see a larger gif</sup>
