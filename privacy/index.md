# Unbeknown privacy policy

**Effective date:** 16 December 2026 (previous version: 29 November 2026)
**Published at:** https://airapetianart.github.io/unbeknown-pages/privacy/

Unbeknown is a mobile app that shows a few short true stories a day. It has no
accounts and no sign-in. This policy says what the app collects, why, and what
you can do about it. It covers the Unbeknown app on iPhone and Android.

## Who is responsible

Artur Airapetian, Berlin, Germany ("we") is responsible for
the data described here (the "controller" under EU and UK data protection law).
Contact: unbeknown.app@gmail.com.

## The short version

- No account, no name, no email, no contacts, no photos, no precise location,
  no advertising, no selling or sharing data for advertising.
- Your saved cards, settings and a running log of what you read and do in the
  app stay on your phone. We never receive that log.
- Usage analytics are **off unless you turn them on**. Until you do, the
  analytics library isn't even started: nothing is sent to our analytics
  provider and no analytics ID is created. If you turn it on, the app sends
  which cards you're shown, open, like, save or skip, how long and how far you
  read them, your memory-check answers, when the app is opened, and your phone
  model and system version, with a random ID for your phone. Turning it off
  stops this and deletes that ID from your phone.
- The app checks for content updates through our hosting provider, Expo, each
  time it opens. That check sends a random install ID and technical details.

## What stays on your phone

The app keeps these on your device only. We can't see them.

- Which cards you've seen, opened, liked or saved, and when.
- Your answers to the daily memory check.
- Today's set of cards and the topics filter.
- Your settings: appearance, reminder time, whether you've chosen to share
  usage data, and which tips you've seen.
- Your answer to the onboarding question "What brings you here?" (it is also
  sent to PostHog only if you share usage data; see below).
- **A reading log.** The app writes down each thing listed under "What you do
  with cards" below, with the date and time, whether or not you share usage
  data. It keeps the whole history, not just the latest state, so the app can
  later learn which kinds of stories you prefer, on the phone. It takes about
  1 MB a year.

The reading log is never sent to us or to anyone else, and turning usage data
on doesn't upload it: if you opt in, only new events are sent from then on. The
app keeps the last 24 months of it (the current month and the 23 before) and
deletes older months when it starts. You can delete the whole log at any time
in **Settings › Privacy › Clear reading log**. That keeps your saved cards,
today's cards and which cards you've read or liked, because the app needs those
to work. Like the rest of the app's data, it may be included in
your phone's own backups (iCloud or Google) if you use them; we can't see those
backups.

Deleting the app deletes all of this. (See "Your choices".)

## What leaves your phone

### 1. Usage analytics (only if you opt in)

The last onboarding screen, before your first card, asks once, "Shape the
next stories?", with "No thanks" and "Share" side by side. You can change your
answer at any time in **Settings › Privacy › Share usage
data**. Until you say yes, the app doesn't start the analytics library at all:
nothing is sent to PostHog and no analytics ID is stored on your phone.

If we change what is shared, a yes you gave to the earlier wording no longer
counts. Sharing is paused, nothing is sent, and the app asks you again on the
end-of-day screen ("What's shared has changed"). If you said no before, it
stays no and we don't ask again.

If you say yes, the app sends these to our analytics provider, PostHog:

- **What you do with cards:** a card was shown (and where it fell in your
  day), opened or skipped (and how long it was on screen first), read (for how
  long, how far you scrolled, whether you reached the end, and the story's
  length), liked or un-liked, saved or unsaved, shared (and which kind of share
  target the phone reports, such as "Messages"), or reopened from the Library
  (and which list: read, liked or saved); where you did it (the cards, the
  Library, or today's list); your memory-check answer (remembered, forgot,
  skipped), how long you took to answer, and how many days since you read that
  card; your answer to "Heard this one?" before a story that corrects a common
  belief (believed it, doubted it, or hadn't heard it); when you open a word's
  explanation or its "Read more" link (which word), or a card's sources (how
  many there are, and whether you opened the main one or another); when you
  open the Library's progress view or a topic in it; topic filter changes; when
  you open today's list; when the start and end-of-day screens appear (which
  cards the end-of-day screen lists, and how many days since your last visit);
  when you report a card as wrong (only that you tapped it, not your message);
  changes to the daily reminder (on or off and the hour); opening the app from
  a reminder (which one of the week, whether it showed a story's opening line,
  and which story); and when a tip animates because you paused (which tip, and
  how many times it has played).
- **How the app picked each card:** when a card joins your day, which
  selection rule and version chose it (for example a random draw or your topic
  filter), how many cards it was chosen from, the chance it had of being
  picked, and its place in the day. This lets us tell your choices apart from
  the app's. Which stories you like or skip changes, on your phone, how likely
  stories on related subjects are to come up; nothing about that leaves the
  phone except this record of how each card was chosen.
- **App opens:** the app being opened, backgrounded, installed or updated. The
  app doesn't record which screens you visit.
- **Your answer to "What brings you here?":** what you picked and where it
  appeared in the list. This stays on your phone until you opt in.
- **Technical details:** a random ID created for this install when you opt in,
  app version, phone model and maker, operating system and version, language,
  time zone and screen size.
- **Your IP address**, which reaches PostHog with every request, as with any
  internet connection. The app tells PostHog not to work out your location from
  it, so no city or country is added to your data. PostHog is also set to
  discard IP addresses, so they are not stored.

We don't attach your name, email or any account. The data is pseudonymous: it's
linked to the random ID, not to who you are.

**Why:** to learn which stories people open and finish, whether the daily
format works, and whether people come back, so we can improve the app and the
stories. Not for advertising, and we don't build profiles of you for any other
purpose.

**Legal basis (EU/UK):** your consent (GDPR Art. 6(1)(a)), including consent to
storing and reading the analytics ID on your phone. You can withdraw it at any
time; that doesn't affect what was sent before.

**Turning it off:** switch off **Settings › Privacy › Share usage data**. From
that moment nothing more is sent, and the random analytics ID is deleted from
your phone. If you turn sharing on again later, the app starts with a new ID
that isn't linked to the old one. Data already sent stays with PostHog until it
is deleted (see "How long we keep it" and "Your choices").

### 2. Content updates (always, when online)

So stories can be corrected or added without a new app version, the app checks
for updates from Expo (EAS Update) each time it opens. Each check sends a random
ID for this install, created on the phone (not a hardware or account ID), the
platform and app version, which update is running, and, if the app failed to
start, the error text and the IDs of updates that failed. Your IP address is
visible to Expo with each request, and Expo stores it with the request record. Expo describes this in its documentation:
https://docs.expo.dev/eas-update/store-privacy-declarations/

**Why:** to deliver story corrections and fixes. **Legal basis:** our
legitimate interest in delivering a working, accurate app (GDPR Art. 6(1)(f)).

### 3. When you email us

"Spot a mistake?" on a card opens your own email app with the card's
ID filled in. Nothing is sent unless you send the email. If you do, we receive
your email address and whatever you write, and use them only to check the card
and reply. Legal basis: our legitimate interest in correcting content and
answering you. We keep these emails for 2 years and
then delete them. Our email is provided by Google (Gmail).

### 4. Reminders

If you turn on the daily reminder, the app asks your phone's permission to show
notifications and schedules them on the phone itself, a week ahead; the next
one shows the opening line of your next story. Reminders are local
notifications: no push token is created and the reminders themselves send
nothing to us. If you share usage data, the app records that it was opened
from a reminder (see above).

### 5. Sharing a card

Sharing uses your phone's share sheet. What you share, and with whom, is between
you and the app you pick; we only learn that a card was shared if you've opted
in to analytics.

### 6. Source and "Read more" links

Sources, and "Read more" under a word's explanation, open that website in a
browser inside the app. The website receives your visit as with any web page,
under its own privacy policy; we don't see what you do there (only, if you
share usage data, that you opened the link).

## What we don't do

No ads. No selling or "sharing" of personal data as US state laws define it. No
tracking across other companies' apps or websites. No data brokers. No precise
location, contacts, photos, microphone or camera.

## Who else processes the data

- **PostHog** (PostHog, Inc., USA), analytics, EU cloud (Frankfurt,
  Germany), as our processor under a data processing agreement.
  https://posthog.com/privacy
- **Expo** (650 Industries, Inc., USA), app update hosting, as our service
  provider. https://expo.dev/privacy
- **Google (Gmail)**, for emails you send us.
- **Apple and Google** run the app stores and TestFlight and have their own
  policies for the data they collect.

We require these providers to protect the data at least as well as this policy
describes, and to use it only to provide their service to us.

## International transfers

Analytics data is stored in the EU. Expo is based in the United States, so
update-check data may be processed there; Expo takes part in the EU-U.S. Data
Privacy Framework (and its UK and Swiss extensions), as it states in its own
privacy policy. PostHog, Inc. is a US company: any access to the analytics data
from outside the EU is covered by the EU Standard Contractual Clauses in our data
processing agreement with PostHog (and the UK addendum to them).

## How long we keep it

- Analytics events: 24 months, then deleted.
- Update-check records: Expo stores the install ID and IP address with each
  update request and doesn't publish how long it keeps them; launch-error text
  is deleted after three days.
- Emails: as above.
- Reading log on your phone: 24 months (older months are deleted when the app
  starts), or until you clear it or delete the app.
- Everything else on your phone: until you delete the app.

## Your choices

- **Turn analytics off:** Settings › Privacy › Share usage data. Nothing more is
  sent from that moment, and the analytics ID is deleted from your phone. The
  reading log on your phone carries on either way; it is never sent.
- **Clear the reading log:** Settings › Privacy › Clear reading log, then
  confirm. Your saved cards and today's cards stay.
- **Delete everything on your phone:** delete the app.
- **Delete analytics data we hold:** email unbeknown.app@gmail.com. Because we don't
  know who you are, we can only find your data if you can tell us your
  analytics ID. The app doesn't show this ID, and turning sharing off deletes
  it from your phone, so we may not be able to identify your data (GDPR Art.
  11).
- **Reminders:** turn them off in Settings or in your phone's notification
  settings.

## Your rights

**EU and UK:** you can ask for access to, correction or deletion of your data,
restrict or object to its use, ask for a copy (portability) and withdraw consent
at any time. You can complain to your local data protection authority, or to
ours: the Berlin Commissioner for Data Protection and Freedom of Information
(Berliner Beauftragte für Datenschutz und Informationsfreiheit),
https://www.datenschutz-berlin.de. We're based in
the EU, so no EU representative is needed.

**US states (e.g. California):** we don't sell or share personal information for
cross-context behavioural advertising and don't use sensitive personal
information. You can ask to know or delete what we hold at unbeknown.app@gmail.com; we
won't treat you differently for asking.

## Children

Unbeknown is a general-audience app and is not directed at children under 13.
We don't knowingly collect personal data from children under 13 (or under the
age of digital consent where you live, between 13 and 16 in the EU). If you
believe a child has opted in to analytics, email us and we'll delete the data we
can identify.

## Security

All data the app sends uses encrypted connections (HTTPS). On your phone, data
is stored in the app's private storage.

## Changes

If we change what the app collects, we'll update this page and the effective
date. If what is shared with PostHog changes, the app pauses sharing and asks
again (see "Usage analytics").

## Contact

unbeknown.app@gmail.com · Artur Airapetian, Berlin, Germany
