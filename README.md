# After Hours · Kynoraa

An original burgundy-and-champagne birthday invitation for any milestone. The static site contains a sample event, an interactive envelope, an RSVP preview, a countdown, directions, calendar links, and a browser editor.

## Preview and personalize

1. Open the published demo and select **Personalize this invite**. To test locally, run `python3 -m http.server 8000` in this directory and visit `http://localhost:8000/`.
2. Enter the event details and both time-zone offsets. For example, `2027-04-17T19:00-04:00` is 7 p.m. in a location observing UTC−04:00.
3. Create and publish a Google Form or comparable web form with the RSVP fields you want. Paste its respondent link into the editor. Responses are stored with your form provider, where you can view them or export them to a spreadsheet.
4. Create the guest link and open it in a private browser window. Test the RSVP, map, and calendar before sharing. Save the edit link if you expect to update the event. After editing, send the new guest link.
5. Share the guest link by text or email. The link contains the event details. Anyone with the link can read them. An optional photo must be a public HTTPS image URL, and a playlist opens at its provider.

The sample's RSVP and music demonstrate the guest experience. The sample RSVP collects no responses. Personalized invitations link out to the host's event-specific form and playlist.

## Publish to GitHub Pages

Place `index.html` in the root of the repository's default branch. Open **Settings → Pages**, choose **Deploy from a branch**, and choose the default branch and `/ (root)`. The published address appears on the same settings page. Share the demo or generated links from that address rather than a local preview.
