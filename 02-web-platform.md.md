# The "web platform" Spectrum 

I'm not happy with the options available to efficiently leverage "web platform" technologies for local applications.  This is a summary of the **spectrum** of technology/deployment options.  

| \#1 | \#2 | \#3 | \#4 | \#5 | \#6 | \#7 |
| --- | --- | --- | --- | --- | --- | --- |
| web&nbsp;app (pre-HTML5) | SPA / HTML5 | PWA | Electron | <strike>Chrome App</strike> | hybrid | desktop native |
| 2001 | 2010 | 2017 | 2015 | 2014-16 | 2009 | 1995 |

<p style="font-size: 0.7rem">Note: The year line is my guess as the first year the technology was "minimally viable", if I can be permitted to play "ThoughtWorks analyst" for a minute.</p>

1. web app
1. HTML5/SPA circa 2013, in AngularJS (ng), Backbone, Knockout, MooTools
    * modern flavors like Elm or React+Redux circa 2015
1. PWA: [see this 2017 Google GDC talk](https://www.youtube.com/watch?v=aCMbSyngXB4)
1. Electron
    * Seeing **astounding** pace of innovation.  For me (@yzorg) the pace of innovation in VSCode alone proves this point.
    * But the learning curve for an app author is steep.  Developers don't just to write the app, but manage:
        * updaters, i.e. <https://github.com/Squirrel>
        * complex runtime hierarchy: V8 / Chromium / NodeJS / NPM
        * Our package manager (the [npm cli](https://docs.npmjs.com/cli/npm)), can't filter out packages that include nodejs-specific C/C++ bindings (see complex builds).
1. <strike>Chrome App</strike>
    * [Chrome Apps are retired in favor of PWAs](https://blog.chromium.org/2016/08/from-chrome-apps-to-web.html).  Which is great for "self contained" apps, where the web is the ecosystem, but not like Electron, we can't combine local resources that work together.
1. \#hybrid
    * the classics: Apache Cordova, ReactNative
    * corollary: write your own "WebView wrapper" per platform
    * Win8 JS/HTML5 apps
    * WebOS
    * many more...
1. Native

# Innovation

Notice the "wings" (far left & far right) are the oldest and most mature, and new options are appearing in the middle.  In my opinion the middle is where we could start combining technologies in ways that could see a resurgence of innovation in desktop computing.  Browser PWA features are innovative, but also long overdue, considering they're replacing <span id="appcache-unvialbe">"application cache" features from 2014 that proved unviable.</span>

> <p style="font-size: 0.75rem">Specifically, \*AppCache\* couldn't handle many real-world update scenarios, the type of content changes or JS changes that require custom code or application updates in app store apps).<br>
> <br>
> Related: "Safe Updates" in [../roadmap.md](../roadmap.md).</p>

