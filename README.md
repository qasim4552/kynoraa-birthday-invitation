# After Hours · Kynoraa

An original burgundy-and-champagne birthday invitation for any milestone. The static site contains a sample event, an interactive envelope, an RSVP preview, a countdown, directions, calendar links, and a browser editor.

## Preview and personalize

1. Open the published site to enter the invitation details. Select **See a sample invitation** to try the guest experience. To test locally, run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000/`.
2. Enter the name, event date, start time and venue. The editor uses this device’s time zone by default. For a venue elsewhere, choose the venue's UTC offset on the event date.
3. Optionally add a published RSVP form, dress code, photo, playlist, or wishlist under **Optional details, RSVP and photos**. RSVP responses are stored by your form provider.
4. Select **Create guest link**. Open the guest preview before sharing. Copy the guest link, use WhatsApp, or use the device share menu when available.
5. Save the edit link to change event details later. Send the new guest link after making changes. Anyone with the guest link can read the details.

The sample's RSVP and music demonstrate the guest experience. The sample RSVP collects no responses. Personalized invitations link out to the host's event-specific form and playlist.

## Publish to GitHub Pages

Place `index.html` in the root of the repository's default branch. Open **Settings → Pages**, choose **Deploy from a branch**, and choose the default branch and `/ (root)`. The published address appears on the same settings page. Share the demo or generated links from that address rather than a local preview.
