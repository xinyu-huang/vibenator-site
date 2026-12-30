---
title: Privacy Policy
permalink: /privacy/
---

# Gershwin Privacy Policy

_Last updated: 16 December 2026_

Gershwin is a music library application that runs entirely on your Mac. It has
no accounts and no sign-in. The one server we run, Gershwin Lookup (described
below), answers questions about albums and keeps no log of who asks. The
application does not collect, store, receive, or transmit any personal
information about you. The
only personal information we ever receive is what you choose to send us by email
— see "Contacting support" below.

## What stays on your Mac

Your music files, the library database Gershwin builds from them, your play
history, and every setting you change are stored only on your own computer,
inside the library package you create (usually in your Music folder).
Gershwin never uploads them anywhere.

## What Gershwin sends to other services

To identify your music and fetch cover art, Gershwin sends queries to the
following third-party services. These queries contain information about your
music files — such as track titles, album and artist names, durations, disc
identifiers, and acoustic fingerprints computed from the audio — and never your
name, email address, account identifiers, or the contents of your files.

- **Gershwin Lookup**, our own lookup service on **Cloudflare** (a workers.dev
  address) — release, recording, and album-search lookups, answered from the
  free monthly MusicBrainz and Discogs catalogue data (both CC0). The service
  keeps no logs and stores nothing about who asks; Cloudflare handles your
  IP address as part of any internet request. Gershwin also downloads, when a
  new one is published, one file from it with the genre of each known album;
  that request contains nothing about your music. MusicBrainz and Discogs themselves are not
  contacted.
- The **Cover Art Archive** (coverartarchive.org) — cover art lookups.
- **AcoustID** (api.acoustid.org) — acoustic fingerprint lookups, used to
  identify tracks whose tags are missing or wrong. The fingerprint is a compact
  numeric summary of the audio; the audio itself is never sent.

When you ask the built-in Search assistant about an album, Gershwin also looks up
background about that album and the people credited on it. Those queries contain
the album title and artist names, and go to:

- **Wikipedia** (wikipedia.org) — articles about the album, the work, and the
  performers, conductors and composers credited.
- **DuckDuckGo** (api.duckduckgo.com) — an instant-answer summary, used when
  Wikipedia has nothing or as a second source.
- **Apple iTunes Search** (itunes.apple.com) — release facts such as date, genre
  and label, from Apple's public catalogue search.

These three are used only by the Search assistant. If you never use it, they are
never contacted.

Each of these services receives your device's IP address as an ordinary part of
making an internet request, and each has its own privacy policy governing what
it does with the requests it receives. Gershwin sends no identifier that would
let them connect those requests to you across sessions.

## Your local network

If you play music to a UPnP/DLNA renderer, Gershwin discovers devices on your
local network and serves audio to the device you select. This traffic stays on
your network and reaches no one else. macOS will ask your permission the first
time; if you decline, the rest of the application continues to work.

## Gershwin Remote

Gershwin Remote is a separate app for iPhone, iPad and Apple TV that controls
Gershwin on your Mac. Remote Control is off by default on the Mac; nothing listens
until you turn it on in Playback ▸ Remote Control.

- The Remote app talks only to your own Mac, over your home network, using an
  encrypted (TLS) connection. The Mac refuses connections from addresses outside
  your private network, and nothing is routed to the internet.
- A device must pair first: the Mac asks you to allow it and shows a six-digit
  code that you type into the Remote app. You can revoke any paired device at any
  time in the same window.
- Your library, album art and what is playing travel only between your Mac and
  your own device. They are not sent to us or to any server, and there is no
  account, analytics, advertising or tracking in the Remote app either.
- If you tap the microphone in the iPhone or iPad app to speak a search or a
  question, it uses speech recognition on your device. Your voice is not recorded,
  stored or sent anywhere. iOS asks your permission the first time.
- Questions you type or speak in the Ask tab are sent only to your Mac, which
  answers them there with Apple Intelligence. If an answer needs background about
  an album or performer, your Mac looks it up from the services listed above; the
  Remote app contacts none of them itself, and your questions are not sent to us.
- The Remote app keeps the pairing credential for your Mac on your device, in the
  Keychain. macOS and iOS ask your permission for local network access the first
  time; without it the Remote app cannot find your Mac.
- On iPhone and iPad, what is playing on your Mac (title, artist and artwork) is
  shown on the Lock Screen, in Control Center and as a Live Activity in the
  Dynamic Island. This is drawn on your device from what your Mac reports. There is
  no push notification service, and nothing about it is sent to us or to anyone
  else.
- "Try Demo" in the Remote app shows a built-in sample library that lives entirely
  inside the app. It makes no network connection, does not ask for local network
  access and stores nothing.

## Gershwin - Vinyl Collection

Gershwin - Vinyl Collection is a separate app for iPhone and iPad that identifies
and catalogs your vinyl records. It has no account and no sign-in.

- Your photos of covers, labels and runouts, the text read from them, and the
  records you save stay on your device. Text is read on the device with Apple's
  frameworks; your photos are never uploaded.
- To list the releases that fit your record, the app sends search queries to its
  own lookup service, which serves Discogs' free monthly catalogue data (CC0) and
  runs on **Cloudflare** (a workers.dev address): the catalog number, barcode,
  runout, title and names typed or read from your record, and the release you
  pick. They contain nothing about you. The service keeps no logs and stores
  nothing about who asks; Cloudflare handles your device's IP address as part of
  any internet request. Discogs itself is not contacted.
- "Look up sold prices in your browser" opens a search page in your browser; the
  app itself sends nothing.
- If you turn on syncing, the app finds Gershwin on your Mac or Raspberry Pi over
  your home network and exchanges your saved records with it and with your other
  devices that sync with it. This stays on your network, over an encrypted
  connection, after you pair with a six-digit code. iOS asks your permission for
  local network access the first time.
- On devices with Apple Intelligence, Apple's on-device model can sort text already
  read from your photos. Nothing is sent off the device.
- The camera is used only to photograph your records and scan barcodes. iOS asks
  your permission the first time.

## Microphone

If you turn on View ▸ Show Music Sound Level, Gershwin uses your Mac's built-in
microphone while music is playing to show roughly how loud it is in the room.
Only a sound level is calculated; nothing is recorded, stored, or sent anywhere.
macOS asks your permission the first time, and the microphone is never used
unless you turn this on.

## Analytics, advertising, and tracking

There are none. Gershwin contains no analytics framework, no advertising, no
crash reporting service, and no tracking of any kind. Nothing about how you use
the application is reported to us or to anyone else.

## Contacting support

Help ▸ Send Feedback… opens a new, unsent email to
gershwin.appsupport@gmail.com in your own mail app, with Gershwin's version, your
macOS version and your Mac model filled in. Gershwin does not send it — nothing
leaves your Mac unless you read the draft and send it yourself, and you can edit
or remove anything in it first. No log or library information is attached.

If you do write to us, we receive your email address, your message and anything
you include in it. We use them only to reply to you and to fix problems you
report, never share or sell them, and delete them once they are no longer
needed for that.

## Children

Gershwin is not directed at children and collects no information from anyone,
including children.

## Changes

If this policy changes, the updated version will be posted at this address with
a new date at the top.

## Contact

Questions about this policy: gershwin.appsupport@gmail.com
