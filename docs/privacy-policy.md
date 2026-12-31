# Pocket DRS privacy policy

Last updated: 31 December 2026

This page explains what Pocket DRS collects, why, and how long it keeps it. Pocket DRS has no ads
and never sells your data.

Pocket DRS is a product of [Saarathi Academy](https://saarathiacademy.com.np), Kathmandu.

## Signing in

You sign in with your Google account. Google handles the sign-in through Firebase Authentication,
so the app never sees your Google password. On our server we keep:

- your email address
- your name
- your plan (free or premium)
- when you first and last used the app

We keep this so you can sign in again. It stays until you delete your account.

## Your phone's identifier

Each account gets 5 free reviews a day, and so does each phone, so a second account on the same
phone doesn't start the day afresh. To count them, the app sends an identifier for the phone. On
Android this is the phone's Android ID. In a web browser it is a random code the page makes and
saves in that browser. It is stored only with the record of each review, described below, and goes
with it.

## Your videos and reviews

When you send a ball, our server in Central India gets the clip and what you told us about it: the
stump marks, the batter's hand, the pitch length, the stumps and the ball. If you are asked after
the check whether a shot was played, whether the ball hit the pad first or what the umpire gave,
your answer stays on your phone. Only when you then mark the same ball again in the app does your
answer about the shot go along. App versions before 3.0.0 send both answers with every ball. The app and the website send only the part you cut, without sound. If the website can't
cut a kind of video, it sends the whole one.

- The clip is deleted as soon as the server has finished checking it.
- The result is the ball's path, the call, and the pitch, stumps and answers they were worked out
  from. It is deleted 24 hours after the check, within the hour after that.
- Each review also leaves a short record: when it was sent, your email, the phone's identifier,
  whether it worked and the call. It is used to count your free reviews for the day and is
  deleted at the same time as the result.

## Backups

Once a day the server copies its database (your account details and the review records above) to a
backup on the same server. The last 7 copies are kept, so anything deleted is gone from the
backups within 8 days.

## Server log

The server log holds the time, the page asked for, how long the answer took, and for each clip what
the check measured or why it was refused. It never holds your network address, your email or your
video. Old lines are dropped once the log reaches 30 MB.

## Usage statistics

The app and the website use Google Analytics for Firebase to count things like sign-ins, reviews
started, finished or failed, and the call (out, not out, umpire's call or none). Your email and your
videos are never sent in these events. Google Analytics also collects general details it gathers in
every app that uses it, such as the phone or browser model, the app version and a rough country.

## Looking for a newer app

When it opens, the Android app asks our download page on Cloudflare for the number of the newest version. After an answer it
waits at least an hour, without one it asks again every minute. If you tap Update, the new app comes from the same page. Only
your network address goes along, as with any web page.

## What stays on your phone

- Every ball you send, with its clip, the frame you marked and the result, until you delete it or
  your account. A ball you cut or marked but never sent stays too, until you send or delete it.
- The last picture you marked the stumps on, so the next ball needs no marking.
- In a web browser, the clip you are working on and the last one you sent, until you sign out.
- Your settings, such as the theme, speed unit and pitch length.

If backup is turned on in your phone's settings, Android may also keep a copy of these in your own
Google account.

## Permissions

The app uses the camera to record deliveries, and nothing is recorded at any other time. When you pick a
clip, the phone's own picker opens, and the app sees only that clip. It sends a notification with the call
when it isn't open in front of you. It needs the internet to sign in, send the clip and get the call back.

While the app's camera page is open, the app also reads the phone's motion sensors. They show whether the phone
leans to one side, and whether it was moved after you marked the stumps. The readings are used on the phone only,
and are never saved or sent.

The app doesn't use the microphone or your location.

## Deleting your account

Delete your account in the app under Settings, or at https://pocketdrs.saarathiacademy.com.np/delete-account
after signing in. Either way the server deletes your account details, your review records and any
result it still holds straight away, stops any review still running, and deletes your Google
sign-in from Pocket DRS. Deleting in the app also removes the reviews saved on that phone. Backups
follow within 8 days.

Two things stay a little longer, under scrambled codes that can't be turned back into your email or
your phone's identifier. For up to two hours the server remembers that the account was deleted, so
an old sign-in can't bring it back. And it keeps how many reviews you used that day, so deleting an
account doesn't start the day's free reviews afresh. That goes within an hour after midnight UTC.

## Children

Pocket DRS is not meant for children under 13 and we don't knowingly collect their data. If you
think a child has signed in, contact us and we will delete the account.

## Contact

Saarathi Academy, Kathmandu. Email: info@saarathiacademy.com.np

## Changes

If this policy changes, the new version goes on this page with a new date.
