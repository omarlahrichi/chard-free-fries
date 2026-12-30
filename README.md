# Char'd free fries funnel

The sign-up page (`index.html`) and the Toast rewards page (`rewards/index.html`). Same as https://chard.omarlhh.com/c/

## Put it on the Char'd site (10 minutes)

1. In Replit, make a folder `public/freefries/` (or wherever static files are served).
2. Copy `index.html`, `rewards/`, `fries.webp`, `fries.jpg`, `logo.png`, `favicon.png`, `apple-touch-icon.png` and `og.jpg` into it.
3. Deploy. The ad link is `https://chardeats.com/freefries/index.html` (keep `index.html` or the trailing slash, the image paths are relative).
4. If you pick another address, change the `og:url`, `og:image` and `twitter:image` lines at the top of both HTML files.

No env values, keys or database needed.

## Where sign-ups go

The form posts to one address, set as `SIGNUP_URL` near the bottom of `index.html`:

    https://chard.omarlhh.com/signup

Leave it. Our backend saves each sign-up and accepts posts from chardeats.com and Replit preview addresses. Omar reads the list.

No text goes out yet. The backend only stores the sign-up, while the page says the code comes by text. Texting has to be on before ads run.

## Test without texting a real person

1. Open the page on your phone.
2. Sign up with first name `Test` and number `202-555-0123` (a reserved fake number).
3. You should see the check mark, "You're in" and the rewards button.
4. Tell Omar, so he deletes the test row.

The rewards page loads Toast's real sign-up. Do not submit it while testing.

## Do not change

- Form field names: `first_name`, `phone`.
- Posted fields: `first_name`, `phone`, `consent_text`, `version` (stays `c`), `referrer`, `user_agent`, `timestamp`.
- Tracking: `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`, `fbclid`. The page reads them from the ad link, so no redirect may drop the `?...` part.
- The consent line under the button (it is saved with each sign-up).

The Meta pixel is already in both pages. Do not add it again.

