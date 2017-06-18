# Background: "web platform" Spectrum 

| \#1 | \#2 | \#3 | \#4 | \#5 | \#6 | \#7 |
| --- | --- | --- | --- | --- | --- | --- |
| web&nbsp;app (pre-HTML5) | SPA / HTML5 | PWA | Electron | <strike>Chrome App</strike> | hybrid | desktop native |
| 2001 | 2010 | 2017 | 2015 | 2014-16 | 2009 | 1995 |

[This is the table from spectrum wiki page.](./02-web-platform.md).

# Goal: A New Hybrid (4+ years)

Electron is the best platform for innovation, but one of the least efficient when it comes to bundling & runtimes considering a power user might end-up with 20 copies of chromium on their machine.  

But this "electron-plan" project I plan to come up with recipies to reuse the same electron shell.  The same way NPM deploys multiple dependencies of the same library as sibling or "under" as dependencies evolve, this library should allow multiple "web platform apps" live side-by-side and share the same electron shell and "shared" services.

Eventually I'd like to see app that don't just reuse the "Electron + npm" runtime.  In 2-3 years I hpoe electron-plan will also be local front-end for **"local HTTPS"** apps that our Electron front-ends talk to and rely upon.  The various local apps might require multiple simultaneous versions.  See [./10-future-experiment-runtimes.md](wiki page about future runtimes experiments) for more.

# Goal: Bring "Hybrid innovation" to local apps

This is the "Alchemy" mode of the electron-plan project.

# Long-Term

Still in early days.  There's plenty of work to do to make the first few goals "real", see the editorial pages for the author's long-term goals (which are not yet concrete enough to be considered project goals).
