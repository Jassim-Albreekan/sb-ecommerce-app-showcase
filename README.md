# SB: a student marketplace app

Buy and sell used products, books and devices with students near your university. Arabic and English, on Android and the web. Built for a client.

> This repository is a showcase. The source code is private.

<p align="center">
  <a href="sb-showcase.mp4"><img src="sb-showcase-preview.gif" width="300" alt="SB app preview: browsing, basket, sign-up, checkout, chat, English, fingerprint sign-in"></a>
</p>

<p align="center"><a href="sb-showcase.mp4">Watch the full 1-minute video</a> (recorded on an Android emulator with demo data)</p>

## What it does

- Shows products from the nearest university first, with search, categories and favourites.
- Sellers list items at a fixed price or as an auction. Each seller has a store page with ratings and reviews.
- Buyers chat with sellers and can send photos.
- Checkout takes card payments through Moyasar, and each order can be followed from placed to delivered.
- Push notifications for replies, orders and new versions.
- Sign up with a phone number and an SMS code, then sign back in with a fingerprint, face or passkey.
- Arabic (right to left) and English. Arabic text that people write is translated to English on the phone itself.
- New versions install themselves: when a release goes out, the app asks to update and installs it.

## My role

I built SB on my own. I designed every screen in Figma, then wrote the app in Flutter and Dart, along with the Firebase backend, the security rules and the release pipeline.

I used AI coding agents as part of my workflow, mainly Claude Code and OpenAI's Codex, to plan, write and review code and tests. I made the design and product decisions and checked the work.

## How it's built

- Flutter and Dart: one code base for Android and the web.
- Firebase: Authentication, Firestore, Cloud Storage, Cloud Functions, Hosting, Cloud Messaging and App Check.
- Fingerprint sign-in with the phone's biometrics, and passkeys (WebAuthn) in the browser, checked by Cloud Functions.
- On-device translation: ML Kit on Android, Bergamot in the browser.
- Moyasar for card payments.
- GitHub Actions tests, builds, signs and publishes every release.
- 656 app tests, 175 security-rule tests and server function tests.

## Screens

Each image shows the Arabic version on the left and the English one on the right.

### Home

![Home](screenshots/01-home-shopping.webp)

### Product page

![Product page](screenshots/07-product.webp)

### Checkout

![Checkout](screenshots/13-checkout.webp)

### Chat with a seller

![Chat with a seller](screenshots/12-chat.webp)

<details>
<summary>All 28 screens</summary>

#### 1. Home

![Home](screenshots/01-home-shopping.webp)

#### 2. Favourites

![Favourites](screenshots/02-home-favorites.webp)

#### 3. Basket

![Basket](screenshots/03-home-basket.webp)

#### 4. Messages

![Messages](screenshots/04-home-messages.webp)

#### 5. Add a product

![Add a product](screenshots/05-home-add-product.webp)

#### 6. Account

![Account](screenshots/06-home-settings.webp)

#### 7. Product page

![Product page](screenshots/07-product.webp)

#### 8. Product page, auction

![Product page, auction](screenshots/08-product-auction.webp)

#### 9. Seller store

![Seller store](screenshots/09-store.webp)

#### 10. My seller page

![My seller page](screenshots/10-my-store.webp)

#### 11. Edit a product

![Edit a product](screenshots/11-edit-product.webp)

#### 12. Chat with a seller

![Chat with a seller](screenshots/12-chat.webp)

#### 13. Checkout

![Checkout](screenshots/13-checkout.webp)

#### 14. Notifications

![Notifications](screenshots/14-notifications.webp)

#### 15. Orders

![Orders](screenshots/15-orders.webp)

#### 16. Order details

![Order details](screenshots/16-order-info.webp)

#### 17. Addresses

![Addresses](screenshots/17-addresses.webp)

#### 18. Add an address

![Add an address](screenshots/18-add-address.webp)

#### 19. Edit an address

![Edit an address](screenshots/19-edit-address.webp)

#### 20. Payment cards

![Payment cards](screenshots/20-cards.webp)

#### 21. Add a card

![Add a card](screenshots/21-add-card.webp)

#### 22. Become a seller

![Become a seller](screenshots/22-become-seller.webp)

#### 23. About the app

![About the app](screenshots/23-about.webp)

#### 24. Sign in with a phone number

![Sign in with a phone number](screenshots/24-sign-up.webp)

#### 25. Verification code

![Verification code](screenshots/25-otp.webp)

#### 26. Unread messages badge

![Unread messages badge](screenshots/26-state-home-unread.webp)

#### 27. Unread conversations

![Unread conversations](screenshots/27-state-messages-unread.webp)

#### 28. Fingerprint sign-in offer

![Fingerprint sign-in offer](screenshots/28-state-fingerprint-offer.webp)

</details>
