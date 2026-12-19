# Lumae Books Privacy Policy

Last updated: December 19, 2026

This policy covers Lumae Books, the audiobook player, ebook reader and podcast
app for Android phones and iPhone. Lumae Books plays and reads the books on your
own Audiobookshelf and Grimmory servers, or in a folder on your phone. There is
no Lumae Books account and no developer-operated book, analytics or advertising
backend.

Lumae Books' developer does not receive your books, your places, your history,
your notes or your sign-ins. The exceptions are app-update checks handled by
Expo and anything you choose to send for support. The privacy of Lumae Music,
Lumae Radio and this website is described in the
[Lumae Privacy Policy](https://lumaemusic.app/privacy/).

## The short version

- Your books, places, history, marks, notes and settings stay on your phone and
  on servers you run.
- Sign-ins are kept in your phone's secure storage, never your password.
- The listening model that lines up an audiobook with its ebook runs on your
  phone; the audio never leaves it.
- Podcasts, the Want List and AI reach other services only when you use them,
  and each receives only what its feature needs.
- No ads, no tracking, no selling of data.

## What Lumae Books keeps on your phone

Depending on the features you use, Lumae Books stores:

- Your library's details and covers, and the books and episodes you keep
  offline.
- Your place in each book and episode, your listening and reading history, your
  marks, notes, voice notes and captures, and your Want List.
- The shows you follow, their episodes and each show's settings, and the words
  and ad marks found in episodes you kept offline.
- The listening and read-aloud models you download, and the words they find.
- Server addresses, folder choices and settings.
- Short-lived diagnostic logs.

This information makes playback, reading, offline listening, sync and the rest
of the app work.

## How your sign-ins are stored

Lumae Books signs in to Audiobookshelf and Grimmory and keeps the token each
server gives it in your phone's secure storage: the iOS Keychain, or on Android,
storage encrypted with a key held in the Android Keystore. Your password is used
only to sign in and is never kept. An AI key you enter is kept in secure storage
too. Server addresses and other settings are kept in the app's private storage,
which the operating system protects but does not separately encrypt.

## Your book servers and folders

Lumae Books sends your Audiobookshelf and Grimmory servers the sign-ins and
requests it needs to browse your library, stream and download books, and keep
your places and progress in step with them. What a server does with that is set
by the server you run.

If you choose a folder on your phone instead, Lumae Books reads the books in
that folder and sends nothing anywhere to do so.

## Podcasts

Podcasts need no account. When you follow a show, Lumae Books fetches its feed,
its pictures and its episodes from the show's own hosts, as any podcast app
does, and looks for new episodes every few hours. Those hosts see your phone's
IP address and that it asked for the feed or episode. A private feed's address
stays on your phone and never goes into a backup.

When you search for a show by name or open the top shows, Lumae Books asks
Apple's public podcast directory, with nothing but what you typed: no cookies,
no country or language and no identifier.

## The Want List

When you search for a book you don't own yet, Lumae Books asks Open Library's
public catalog, with nothing but what you typed: no cookies and no personal
details.

## Listening and read-aloud models

To line up an audiobook with its ebook, transcribe a voice note, find the ads in
a podcast episode or read a book aloud, Lumae Books downloads a model when you
ask for one, from Hugging Face or GitHub. Those hosts see your phone's IP address
and which model was asked for. The models run on your phone: the audio and text
they work on never leave it.

## AI

AI is off until you set it up, and you choose where it runs:

- **On the phone.** Where the phone has its own model (Gemini Nano through
  Google's ML Kit on Android, Apple's on-device model on iPhone), the text stays
  on the phone.
- **Your own key.** With your own key for Anthropic, OpenAI or Google Gemini,
  Lumae Books sends that provider what the feature needs, such as the passage
  you asked about, the part of the book up to where you are, and your question,
  under that provider's privacy policy. Nothing past your place is sent.
- **Your own model server.** With Ollama or another compatible server you run,
  nothing leaves your network.

Chats are not sent anywhere else and are not used to train anything by Lumae
Books.

## Your Lumae Books server

The Lumae Books server is optional and runs on your own machine. If you set it
up, the app sends it what its features need: the books it makes transcripts
for, your places, and your questions. If you set the server up to, it asks a
public book catalog about new books in a series, and it sends passages of a book
to a model provider you gave it your own key for. With a model on your own
machine, nothing leaves it.

## The car and widgets

Android Auto and CarPlay show your books, episodes and Up next on the car's
screen, and Home Screen widgets show what you're listening to. What they show is
kept on your phone.

## App updates

Lumae Books uses Expo Application Services to check for and download app
updates, at launch and when the app comes back to the foreground. Expo may
receive your IP address, a random installation identifier, your phone's
operating system, the app and update versions, and occasionally technical
details of an app launch that failed, as described in the
[Expo Privacy Policy](https://expo.dev/privacy).

## Permissions

- **Microphone:** used only when you record a voice note, and only while you
  record. The recording stays on your phone.
- **Local network (iPhone):** to reach your Audiobookshelf or Grimmory server on
  your network.
- **Notifications:** to show books being kept offline and, if you ask, to tell
  you about new episodes.
- **Photos (iPhone, add only):** to save an image you share, such as your year
  in review, when you choose Save Image. Lumae Books can't see your photos.
- **Background playback and downloads:** so books play and download with the
  app in the background.

## Device backups

Your places, history, marks and settings go into your phone's own backup, on
iPhone and on Android 16 and later. Sign-ins, AI keys, private feed addresses,
downloaded books and the downloaded models are never in a backup.

## Diagnostics and support

Diagnostic logs stay on your phone. A diagnostics file is made only when you
ask for one, and you choose whom to send it to. Look it over before you share
it.

Issues opened on GitHub are public and fall under GitHub's privacy statement, so
don't post logs or personal details there. Email them to
`apps@rendyjansen.com` instead. When you email, the developer receives your
email address and whatever you send, and uses it only to help you, look into
problems and keep necessary support records.

## Testing

If you test Lumae Books on Android through Google Play's testing program, the
developer sees the email address you joined with; leave the test to end that.
If you test it with TestFlight on iPhone, TestFlight shares details such as your
name or email address, the builds you installed and the feedback you sent; tap
Stop Testing in TestFlight to end that. The developer uses these only to run and
support Lumae Books. To have your details removed, email
`apps@rendyjansen.com`.

## Security

Use HTTPS for servers you reach over the internet. Lumae Books allows plain
HTTP for self-hosted servers. Traffic security then depends on your network.
Use trusted networks, a screen lock, strong passwords, and a VPN or HTTPS when
you connect over the internet.

## Ads, analytics and selling data

Lumae Books contains no advertising SDKs and no analytics or crash-reporting
SDK. The developer does not sell, rent or use your personal information for
advertising or cross-app tracking.

## Your choices

You decide which servers and optional services Lumae Books uses. You can turn
AI off or clear its key, unfollow a show, remove books kept offline and the
downloaded models, and forget a server or a folder. The developer can't see or
delete data that lives only on your phones and your own servers. Requests about
information held by an AI provider, a podcast host, Apple, Open Library,
Hugging Face, GitHub or Expo should go to that provider.

## Changes

This policy changes when Lumae Books' features or data practices do. The date
at the top shows when it last changed.

## Contact

Questions about this policy: `apps@rendyjansen.com`.
