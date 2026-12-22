# Suyantrita: app releases

Suyantrita is a free Android app for students: hourly time log, day, week and month reports, sleep, phone lock, app limits, focus reading, and a library of Śrīla Prabhupāda's books, lectures, letters and conversations, biographies, pastimes, recordings and kirtans.

**Install:** open [Suyantrita.apk](https://github.com/suranandadasa-prog/suyantrita-release/releases/latest/download/Suyantrita.apk) on an Android phone (Android 7 or newer).

The app looks here for a newer version each time it is opened.

## To send out an update

1. Write what is new in `notes.txt`, one point per line.
2. Replace `Suyantrita.apk` with the new signed file. Its version number must be higher than before.

The rest is automatic. If the file is wrong, unsigned or older, nothing is published and the Actions page says why.

Never put the signing key or its password in this repository.

## Library files

The branch `library` and the release `library-1` hold one zip per work. The app checks each file before it is used.

## Kirtans

`listen.json` holds the approved kirtans. Phones read it by themselves, so a new kirtan needs no new version of the app. To add one, put `["Title", "channel/track-name", list number, []]` in `tracks`. The list numbers count from 0 in the order of `lists`. Only SoundCloud links work.

## Copyright and terms of use

**Not for sale. For education only. No money is taken or earned with this app.**

* The books, lectures, conversations, letters, quotations and recordings of His Divine Grace A. C. Bhaktivedanta Swami Prabhupāda are © The Bhaktivedanta Book Trust International, Inc. All rights reserved. Used with the permission of the BBT. Recordings are played from Vanipedia.
* The biographies and pastimes are © their authors and publishers, who are named in the app. All rights reserved. Used with their written permission, for educational use only.
* Kirtans are played by SoundCloud's own player. All rights stay with the singers and the channels.
* The name Suyantrita, the design and the program are © 2026 Surananda Das. All rights reserved.

You may use the app for your own study and practice and pass it on whole, unchanged and free of charge. Without written permission from the owners of the rights nobody may sell or rent it, ask for a fee, subscription or donation for it, put advertisements in it, make it part of a paid course, product or service, copy texts or recordings out of it for publication, change it or publish it under another name or in an app store, or remove these notices. The permissions given to this app are for this free app only and do not pass on to anyone else. The full terms are in the app under Settings, About Suyantrita.
