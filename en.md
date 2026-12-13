# Fracture privacy policy

*[Lire cette politique en français](./)*

**Last updated: December 13, 2026**
**Publisher: Youkar.** Contact: [YoukarC@hotmail.com](mailto:YoukarC@hotmail.com)


## In one sentence

Fracture plays offline and keeps your progress on your phone. Two things leave
it: your device's advertising data (advertising ID, IP address…), sent to
Google to show the ads that fund the
game, after your consent where the law requires it (Europe); and, if you use the online leaderboards, your
scores, sent to Google Play Games (Android) or Apple's Game Center (iPhone)
with the identity of your gaming account.

## Your consent, first

At about 12 minutes of cumulative play, a note from the author explains the
model, then, in Europe, a screen asks whether Google may use your device's advertising ID.
That screen is provided by Google (the "User Messaging Platform"): it lists the
ad partners involved and records your answer. It is the same on Android and on
iPhone.

- **You may decline.** The whole game stays available.
- **You may change your mind**, either way, at any time: Settings, then "Ad
  privacy" (shown where the law requires it).

**On Android**: where consent is required, without your consent no ad request
is sent, so no ad is shown. Elsewhere (outside Europe), Google asks for no
prior consent: ads are active, and you stay in control of the advertising ID
from your phone's settings (see "Deletion").

**On iPhone**: iOS adds its own permission, "App Tracking Transparency". After
Google's screen, a system prompt asks whether you allow the app to track your
activity across other companies' apps and websites. If you decline, the
advertising identifier (IDFA) is not used. You can change this at any time in
iOS Settings, then Privacy & Security, then Tracking.

## When an ad appears

Never during a run, never during the tutorial, never before 15 minutes of
cumulative play, then at most one every 5 minutes of play, and only when you
leave the end-of-run screen ("Replay" or "Menu"). If no ad is ready, the game
carries on without waiting.

## What is collected, and by whom

**For advertising**, Google's kit collects, when an ad is requested or shown:

- your device's **advertising identifier** ("Advertising ID" on Android, IDFA
  on iPhone) and Android's "app set" identifier: numbers the system assigns,
  which you can reset or delete from your phone's settings (see "Deletion");
- the device's **IP address**, from which an approximate location (country,
  region) can be estimated;
- your **interactions with ads** (impressions, taps);
- **diagnostic information** about how the kit runs (crashes, load times).

This data is encrypted in transit (TLS). Source: Google's disclosure for its
ads kit, <https://developers.google.com/admob/android/privacy/play-data-disclosure>.

- **Collected by**: the Google Mobile Ads (AdMob) kit built into the app.
- **Shared with**: Google and its advertising partners, who use it to choose
  the ads shown, for ad measurement and billing, and for fraud prevention.
- **Received by the publisher**: nothing. Youkar sees neither these identifiers
  nor any data about you. Only anonymous totals (ads shown, revenue) appear in
  the AdMob dashboard.

Google's privacy policy applies to this processing:
<https://policies.google.com/privacy>.

## Online leaderboards

The game offers four global leaderboards (Daily challenge, Recovery, Permanent
Fracture, Duo). They are not run by the publisher: they are kept by **Google
Play Games** on Android and by **Apple's Game Center** on iPhone, with the
gaming account you already have there (or choose to create). Using them is
optional: the game is complete without them.

- **What is sent**: at the end of each finished run, its score, to the
  leaderboard of its mode; the service links it to your player ID and player
  name (those of your Play Games or Game Center account), and that name is
  shown next to the score in the leaderboards other players can see.
- **What the app reads back**: the top of the leaderboard (rank, player name,
  score) and your own row, for the "Leaderboards" screen. None of it is stored
  on the phone, except the best score waiting to be sent while you are offline
  or not signed in.
- **Sign-in**: on Android, Google Play Games signs your account in
  automatically at launch if it is already used for other games; otherwise the
  "Sign in" button (Settings, Leaderboards screen) offers it. On iPhone, Game
  Center authenticates at launch as in any game that uses it. Without sign-in,
  nothing is sent.
- **Received by the publisher**: nothing. Leaderboards can be viewed by all
  players, the publisher included, like any other player.

Applicable policies: Google <https://policies.google.com/privacy>, Apple
<https://www.apple.com/legal/privacy/>. To hide your profile, change your
player name or opt out: Google Play Games settings (Android), or Settings, then
Game Center (iPhone).

## What the app does not do

- No game-specific account, no sign-up. Leaderboards use the Google Play Games
  or Game Center account you already have, if any.
- No server, no sync, no online backup run by the publisher.
- No analytics, no tracking of what you do in the game.
- No access to contacts, photos, location or microphone.

## Permissions requested

### On Android

- `INTERNET`: needed to load ads, the consent screen, the store and the
  leaderboards. The game itself works without a network.
- `com.google.android.gms.permission.AD_ID`: reading the advertising
  identifier, requested by the Google Mobile Ads kit.
- `com.android.vending.BILLING`: added by the purchase library, it only lets
  the app talk to Google Play about the in-app purchase. It gives no access to
  any of your information.

The ad kit adds a few more, purely technical and with no access to your
information (connection state, Android Privacy Sandbox interfaces, background
tasks). No location, contacts, camera, microphone or file-storage permission
is declared.

### On iPhone

Fracture asks for no access permission: no photos, location, microphone or
contacts. The only permission requested is tracking ("App Tracking
Transparency"), described above. Game Center is a system feature, not a
permission: it is turned on or off in Settings, then Game Center.

## What is stored, and where

Your progress (records, shards, unlocks, milestones, settings) is written **to
your phone's private storage**, which no other app can access. The publisher
receives no copy.

On Android, the system's automatic backup may copy these files to the device's
Google account so they can be restored on a new phone (rules declared in the
app); that is a Google service, outside the publisher's control, and can be
turned off in Android settings.

## Deletion

Uninstalling the app erases all your local progress. The publisher has nothing
to delete on its side, since it never received anything. Scores already sent
to the leaderboards are kept by Google Play Games or Game Center: their
deletion is requested in those services' settings (for example, deleting your
Play Games profile erases its scores). "Reset data"
(Settings) also erases progress; the "Remove ads" purchase is kept, since it is
tied to your store account.

For the advertising identifier:

- **Android**: in Settings (Google, then Ads), you can reset or delete it for
  all apps at once.
- **iPhone**: in Settings, then Privacy & Security, then Tracking, you can
  refuse tracking, for Fracture or for all apps.

## In-app purchase

The game offers a single optional, non-consumable in-app purchase, "Remove ads"
(€1.49 in France, local price elsewhere). The transaction is handled
**entirely by Google Play** (Android) or by **Apple's App Store** (iPhone). The
publisher receives no payment data, and no banking details pass through or are
visible to the app.

The app only keeps an "ads removed" flag on your phone. If you reinstall the
game, "Restore purchases" asks the store to find your purchase again.

After this purchase the ad kit is no longer started: no more ad requests are
sent.

For App Store purchases, Apple's privacy policy applies:
<https://www.apple.com/legal/privacy/>.

## Review request

After about an hour of play, the app may open the native Google Play or App
Store review sheet, at most once. The system manages that sheet: the publisher
receives neither your rating nor your identity.

## Children

Fracture is not aimed at children and is not designed for them. It asks nobody
for any information: no name, age, address or account. The data involved is
still the advertising identifier described above, which can be declined
(consent screen, and the tracking permission on iPhone) and erased from your
phone's settings, and, for players who use the leaderboards, the scores and the
name of the Play Games or Game Center account, subject to Google's and Apple's
rules for children's accounts.

## Changes

Any change to this policy is published at this address, with the update date
above. A change affecting your data will be announced in the app, not slipped
into a silent update.
