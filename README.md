# OpenShop static demo

OpenShop is a static marketplace prototype built with plain HTML, CSS, and browser JavaScript. It has no server, database, npm packages, Docker setup, real authentication, or payment processing.

## Run and publish

There is nothing to install or build. Open `index.html` in a browser to try it locally. For a public static site, publish the repository with GitHub Pages:

1. Push the project files to the root of your GitHub repository, keeping the `images/` folder beside `index.html`. The page uses relative `images/...` links so the photos continue to load from the published site.
2. In the repository, open **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. Open the Pages URL GitHub provides.

## What this demo does

- Browse the example products and services, search, and filter by category or listing type.
- Create buyer or seller demo profiles. The profile label is unverified and used only to switch profiles in this browser; no password or real email is requested.
- Create seller listings with a photo, description, display price, and display-only payment preferences.
- Switch between local profiles to try buyer/seller messages.
- Buyers can rate local seller demo profiles from the Ratings dashboard with a 1–5 star score and optional feedback; they can update their own rating.
- Save profiles, listings, photos, messages, and ratings in this browser's local storage.

## Important limitations

This is not a live marketplace. Browser-local data is not uploaded or shared between visitors, devices, or browsers. Anyone using this browser can inspect or change the demo data. Do not enter real passwords, bank details, wallet addresses, or other sensitive information.

Ratings are local demo feedback only. Buyer-role checks control the interface but do not securely verify buyer identity, a purchase, or a seller.

Payment preferences are labels only. There is no card checkout, bank transfer, USDT handling, order processing, identity verification, or seller payout. The site cannot securely authenticate users or provide shared messaging without a backend service. Do not use this static demo to accept orders or money.

Example listings and stock photos are illustrative, not verified seller offers. Photos are from [Unsplash](https://unsplash.com/license).
