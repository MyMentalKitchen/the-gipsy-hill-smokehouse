# 2 December 2026: Google tag / GTM / Ads conversion changes

Made live on the server (cPanel, `public_html/thegipsyhillsmokehouse.co.uk`), at the request of Google Tag Manager support, then synced here.

## Page `<head>` (all 23 HTML pages)

1. **Removed the direct Google Ads tag (AW-355858447).** The `gtag('config', 'AW-355858447')` line and the `gtag/js?id=AW-355858447` loader are gone. The Ads account now loads only through GTM-WT5RSM4.
2. **Restructured to Google's Consent Mode template.** There are now four separate blocks, in this order:
   1. Consent defaults: dataLayer, gtag, everything `denied`, `wait_for_update: 500`, `ads_data_redaction`.
   2. Standard Google Tag Manager snippet (GTM-WT5RSM4).
   3. Consent updates: `allConsentGranted()`, plus re-applying a returning visitor's stored choice (`ghs_cc_v2`). `cookie-consent.js` still sends its own updates (granted / analytics / ads / denied).
   4. GA4 (G-QC3BZG396T), loaded directly via `gtag/js?id=G-QC3BZG396T`. GA4 is **not** in the GTM container, so don't remove this unless GA4 is added to GTM, or visits will be counted twice.
3. `script.js` cache-buster bumped to `?v=20261202a` on every page.

## script.js

- The two direct Ads conversion calls (`ghsTrack(GHS_ADS.phone)` and `ghsTrack(GHS_ADS.quote)`) are commented out. Both conversions now fire from GTM, so they aren't counted twice.
- After Formspree confirms an enquiry, it now pushes `dataLayer.push({ event: 'quote_submitted' })`.
- The GA4 events (phone_click, email_click, generate_lead, …) are unchanged.

## GTM-WT5RSM4 (published as version 17)

- Tag **GHS site - Phone click conversion - tel link**: Google Ads Conversion Tracking, ID 355858447, label `d064CL2S-LQdEI_w16kB`. Trigger: Just Links, Click URL starts with `tel:`.
- Tag **GHS site - Get a Quote conversion - form submitted**: Google Ads Conversion Tracking, ID 355858447, label `3DkiCMm_mswZEI_w16kB`. Trigger: Custom Event `quote_submitted`.
- The existing tags (including the TechSol click tags) were left untouched.

Tested live: one tel: click sent exactly one phone conversion, and one `quote_submitted` sent exactly one quote conversion. Test conversions in Google Ads around 11:16–11:25 on 2 Dec 2026 should be ignored.

## Notes

- Server backups in the cPanel home folder: `aw-backup-2026-12-02` (before any change), `gtm-backup-2026-12-02`, `consent-backup-2026-12-02`.
- cPanel's file API inserts `<meta charset="utf-8">` straight after `<head>` when a file is read and saved through it, so the live files show that in place of the original `<meta charset="UTF-8">` line. It's harmless. This repo keeps the original line.
- The host (GoDaddy) also injects a `_trfq` / `tccl.min.js` monitoring script before `</html>` at serve time. It isn't in the files and shouldn't be committed.
