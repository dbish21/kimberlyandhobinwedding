Wedding Website

HTML5
CSS3
JavaScript
Netlify

A wedding website I designed and built from scratch for my own wedding — hand-written HTML, CSS, and JavaScript, no framework. Real users (my guests), a real deadline, and a working RSVP pipeline that had to not break.

Live: https://kimberlyandhobinwedding.netlify.app





What it does





Single-page site with a photo slideshow, event details, travel/accommodation info, and an FAQ



Custom RSVP form — guests submit their response, dietary needs, and party details right on the site



Responsive layout, hand-written CSS — works on the phone most guests actually opened it on



How the RSVP works

The RSVP is the interesting part — it's a full slice, front to back, without a form service doing the work for me:

RSVP form (vanilla JS)  ->  Google Apps Script endpoint  ->  Google Sheet

The form posts submissions to a Google Apps Script web app, which writes each response into a Google Sheet that acts as the backend datastore. That let me collect and track RSVPs in real time — no third-party form product, no monthly cost — and gave me one place to see who's coming, dietary needs, and headcount.

Built with





Frontend: hand-written HTML5, CSS3, vanilla JavaScript (no framework)



Backend: Google Apps Script (form handler) + Google Sheets (storage)



Hosting: Netlify (continuous deploy from this repo)



Notes





No build step — it's static files, which keeps hosting simple and fast.



Photos are compressed for web so pages load quickly on mobile.
