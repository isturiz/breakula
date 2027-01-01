# Breakula

An app for macOS that reminds of breaks, written only in Blood: no Objective-C, C or Swift files. macOS is
called through one `extern service`, `Mac`.

- `blood guide` has the language, `blood guide std` the standard library, `blood guide ffi` how to call
  macOS. Blood is newer than most training data: look things up instead of recalling them.
- Before a commit: `blood check src`, `blood lint FILE` for what changed, `blood test src` and `blood run
  breakula.rehearsal.main`, which goes through breaks and settings with real events in hidden windows. After
  a change to the menu, `blood run breakula.rehearsal.main -- --menu` opens it a few times. `blood lint` of the
  files that use blocks also complains about functions of the `objc` package, which aren't used here.
- `blood run breakula.probe.main -- FOLDER` writes the windows, the icon and the sounds to files, to see
  changes in how they look. `--dark` and `--spanish` show the others.
- When a break comes is decided in `timer.blood`, which knows nothing of macOS: a `Moment` goes in, and
  events come out. What changes there gets a test in `timer_tests.blood`.
- Times are milliseconds of a clock that goes on while the Mac sleeps. Only what is kept for the next start
  of the app is in Unix time.
- State lives in the main loop. A callback of macOS only posts an event for it (`tell`).
- The app sleeps until `Timer.next`. Nothing may wake it each second, except a countdown that is seen.
- To try the app with other settings without keeping them, give them as arguments:
  `build/Breakula.app/Contents/MacOS/Breakula -launched 1 -frequency 10 -length 5`. Notifications work only
  when it's opened with `open`.
- What is being tried is in the Labs tab, and is off at first. What a break waits for is decided in `front.blood`.
  Settings there have the names that they'll keep, without «labs», so that a feature that stays only moves to
  another tab, and whoever used it still has it on.
- Texts are in English and in Spanish, side by side: `kit.say("…", "…")`. What a break can say is in
  `ideas.blood`, and has a language of its own. Its titles fit in one line of the card, beside «Terminar pausa».
- The version of Breakula is written only in `package.blood`. The version of Blood is written only in
  `package.blood` and `package.lock`. `.github/workflows/upgrade.yml` opens a pull request when there's a new
  one, and merges it if nothing else changes and the tests pass.
- For a release: `SIGN_ID=… blood run breakula.bundle.main -- --zip` makes the file that goes to GitHub, and
  its sum goes to the cask in `isturiz/homebrew-tap`.
- `docs/film/breakula.blood` is the film of the README, made with
  [Bloodshot](https://github.com/anomalyco/bloodshot), and `src/film.blood` draws its pictures. The first lines
  of the film say how to render it.
- Don't read the source of BreakTimer, which is GPL-3.0. Breakula is MIT.
- Commits follow Conventional Commits.
