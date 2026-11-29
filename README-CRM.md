# Connecting timloss.com to the Perennia CRM

Both forms on the site (the "Request a call" form and the call-scheduler) send inquiries to the Perennia CRM
through `POST https://api.perenniaai.com/api/v1/public/website-leads`. If the CRM is not configured or cannot be
reached, they fall back to opening an email to Tim, exactly as before.

## Go-live checklist (do these in order; do not merge this PR earlier than step 3)

1. In Perennia, run the latest database migrations (revision `106_website_connections`) and deploy the backend.
2. In Perennia: Settings > Website connections > Create connection
   - Allowed origins: `https://timloss.com` and `https://www.timloss.com`
   - Consent text: the wording approved by CMG compliance
   - Default owner: Tim
   Copy the **site key** (starts with `wsk_`) and note the **consent version** shown for the connection.
3. In `index.html`, replace the three placeholders near the top of the lead-form script:
   - `__PERENNIA_SITE_KEY__` with the site key
   - `__PERENNIA_CONSENT_VERSION__` with the connection's consent version
   - `__PERENNIA_CONSENT_TEXT__` with the consent wording, **identical** to what is saved in Perennia
4. Merge. In Perennia click **Send test lead**, then submit both forms from the live site, with and without the consent
   box ticked, and confirm the leads and their consent state. Delete the test leads.

## How it behaves

- While any placeholder is unreplaced, the consent box is hidden and nothing is sent to the CRM (email fallback only).
- The consent box is unchecked by default and is never pre-ticked. A phone number is only marked as contactable for
  texts/calls in the CRM when the visitor ticks it. Leads without consent are still saved; no automated outreach is sent.
- UTM parameters, the referring page and the page URL are captured with each lead.
- The request uses `Content-Type: text/plain` so browsers send it without a CORS preflight.

See the CRM repository's `docs/WEBSITE-INTEGRATION.md` for the full API, webhook mode and troubleshooting.
