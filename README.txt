# Shreya & Roshan — Christian Wedding Website

A responsive, pastel-pink Christian wedding invitation starter site.

## Included
- Animated opening envelope
- Countdown to 18 January 2027 (India time)
- Bible verse
- Church details and Google Maps search directions
- Photo gallery placeholders
- RSVP and blessings forms (email-draft fallback)
- Optional background music button

## Personalise before publishing
1. Replace `assets/photos/photo-1.jpg`, `photo-2.jpg`, and `photo-3.jpg` with your own couple photos. Keep the same filenames, or edit `index.html`.
2. Add a music file named `wedding-music.mp3` in `assets/music/`. Use music you own or are licensed to use. Browsers require a visitor to tap Play; music will not autoplay.
3. Confirm the ceremony time and exact church address with the church/family. The current map link searches for “St. Xavier Church Chavdapura Anand Gujarat India”; verify the pin before sharing.
4. To direct email RSVP drafts to a particular email, edit the two `mailto:` links in `script.js` and insert the intended email after `mailto:`.

## Important: collecting RSVPs and blessings online for free
This is a static website. It cannot securely store visitor submissions by itself. The current forms open the visitor's email app and do not create an online guest list.

For real online collection:
1. Create a Google Form for RSVP (name, attendance, guest count, message).
2. Create another Google Form for blessings (name, message).
3. In each Google Form, choose **Send → link** and copy the response link.
4. Replace the form submit handlers in `script.js` with redirects to your form links, or embed the forms in `index.html` using an iframe. Google Forms stores responses in a linked Google Sheet. Test with a guest before publishing.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository named `shreya-roshan-wedding`.
3. Upload all files and folders from this ZIP (keep the folder structure).
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Your address will look like `https://YOUR-USERNAME.github.io/shreya-roshan-wedding/`.

GitHub Pages is free for public repositories. You can update photos and details later by uploading replacements.

## Details currently used
- Bride: Shreya
- Groom: Roshan
- Date: 18 January 2027
- Location: Anand, Gujarat, India
- Church: St. Xavier Church, Chavdapura

Please verify spelling, venue, ceremony time, and map pin before sharing.
