# Draft issue for rendyhd/lumae (optional — the PR already carries this)

Title: **Italian localization (371 strings, iOS-ready) — can I help maintain it?**

Body:

> Hi! I'm an Italian Lumae user and would love to use it in Italian. The
> README says the app is "in English for now", so I prepared a complete
> Italian start: **371 translated UI strings** in `localization/ios/` (this
> PR), covering tabs, Home/Pulse, Discover, Vibe tools, Now Playing/queue,
> Library, setup, Settings, Undertone and the native iOS shell (widgets,
> CarPlay, permission strings).
>
> Since the app is Expo/React Native, the same pack works for Android.
> I don't have access to the app source, so the maintainer-side steps are:
> copy the files into the app project, wire an i18n lookup, add the Italian
> localization in Xcode/App Store Connect, and reconcile a few long-copy
> strings marked in `catalog.csv` against the real source.
>
> Questions:
> 1. Would you like to merge this as a starting point, or would you prefer
>    translations to live on Weblate/Crowdin?
> 2. Do you want brand feature names (The Pulse, Mood Compass…) translated
>    too, or kept in English as I assumed?
> 3. Is there anything else (App Store listing copy, in-app guide) you'd
>    like translated next?
>
> Happy to maintain the Italian strings going forward. Grazie!
>
> Note: no existing files were changed — the PR only adds `localization/`.
> English inventory extracted from the v1.1.0.52 bundle + guide +
> screenshots (SHA-256 of the APK verified against the release).
