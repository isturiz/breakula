<div align="center">

<img src="docs/icon.png" alt="A count who sleeps in front of the moon" width="128">

# Breakula

**Breaks for your Mac. He insists.**

[![test](https://github.com/isturiz/breakula/actions/workflows/test.yml/badge.svg)](https://github.com/isturiz/breakula/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/isturiz/breakula)](https://github.com/isturiz/breakula/releases/latest)
[![license](https://img.shields.io/github/license/isturiz/breakula)](LICENSE)

</div>

https://github.com/user-attachments/assets/83d37f11-9d17-4341-bf5f-ad5e0a1e8560

Breakula lives in the menu bar and reminds you to rest. It's written in
[Blood](https://github.com/anomalyco/blood), all of it: there is no Objective-C or Swift in here. The app takes
less than half a megabyte.

> [!WARNING]
> Early development. Blood itself is pre-alpha.

![A bar that says: start your break when ready, with the buttons Start and Snooze](docs/bar.png)

Every 28 minutes a bar at the top of the screen asks for a break. Start it when you're ready, or snooze it.
After a minute without an answer it counts down for another one, and then the break begins by itself.

![A card over a red screen that says: time for a break, with a countdown](docs/break.png)

A break covers all screens for two minutes, and a gong begins and ends it. End it early with the button, or
with `Return`, `Space` or `Esc`.

When you leave the Mac for five minutes, lock it or put it to sleep, that was your break, and the count
begins again when you're back.

The count goes on while Breakula is closed. Open it again and the break comes when it would have, unless that time
has passed: then a new count begins. If you'd rather have a new one each time, turn that off in the settings.

During a call nothing comes, and the bar waits until it's over. If you are typing when a break would cover the
screen, it waits until you stop, for a minute at most.

## Install

It needs macOS 14 or later and an Apple silicon Mac.

```sh
brew install --cask isturiz/tap/breakula
```

Apple hasn't checked this app, so macOS stops it the first time. Allow it in System Settings → Privacy &
Security, or [build it yourself](#build).

## Menu

The menu says when the next break is. It can start one now, or turn them off for a while: for half an hour,
one, two or four hours, the rest of the day, or until you turn them on.

## Settings

![The settings, with how often breaks come and how long they last](docs/settings.png)

| | |
|---|---|
| **General** | how often breaks come and how long they last; a window or only a notification |
| | what they say: something different each time or always the same, and in which language |
| | a button that writes another title and message, for when you run out of ideas |
| | how long you have to be away for it to count as a break, and whether to be told |
| | how long a snooze is, and how many a break can have |
| | whether breaks can be skipped or ended early, and whether they ask before they start |
| | whether they wait for a call to end, and for you to stop typing |
| | whether the count goes on while Breakula is closed |
| **Working Hours** | the hours of each day with breaks, up to four spans; they can go on after midnight |
| **Customization** | the colors, the sound and its volume, and how much of the screen can be seen behind a break |
| **System** | whether it opens at login, which it does from the first time that you open it; the language of the app |
| **Labs** | experiments, off until you turn them on: breaks can wait for videos and games in full screen, and for apps that you choose |

Breakula speaks English and Spanish. It follows macOS unless you choose one, and what a break says can be in the
other one.

Breakula never uses the network, and needs no permission except the one for notifications, if you want them.
macOS tells it whether an app uses the microphone, which is what counts as a call, and how long ago you pressed
a key. It never hears you, and doesn't know which key it was. If you turn on something in Labs, it also asks which
app is in front, whether that is a game, and whether it keeps the screen on, as apps do while they play a video.
Where the windows are tells it what is in full screen. It doesn't read their titles, and never knows what you watch.

## Build

It needs the Xcode Command Line Tools and [Blood](https://github.com/anomalyco/blood), in the version that
`package.blood` names.

```sh
blood pkg fetch
blood run breakula.bundle.main   # makes build/Breakula.app
open build/Breakula.app
```

macOS ties what you allow to the signature of the app. To keep it from one build to the next, sign with a
certificate of yours, as `security find-identity -p codesigning` names it:

```sh
SIGN_ID="Apple Development: …" blood run breakula.bundle.main
```

## Thanks

To [BreakTimer](https://breaktimer.app), whose way of asking for breaks this follows. None of its code is
here.

## License

[MIT](LICENSE)
