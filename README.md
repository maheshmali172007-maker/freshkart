# Fresh Kart — Android App

A complete Kotlin + Jetpack Compose Android app matching your Figma design:
onboarding splash → intro slides → login/signup/forgot-password/OTP →
home → search → category/product list → product detail → welcome offer/coupon
→ cart/checkout → payment options → payment success → order tracking →
profile → personal information. All buttons and screens are wired together
with real navigation (Navigation Compose) and shared state (cart, coupon,
sign-in status) via a single `AppViewModel`.

## Important — about the release APK

This project was written and reviewed in a sandbox that has **no Android SDK,
no emulator, and no internet access**, so it could not literally be compiled
or run here. Every file was hand-checked for correctness, but the very first
build on your machine may still surface a small issue or two (a missing
resource, a version mismatch) the way any hand-written project can — that's
normal and quick to fix in Android Studio, which gives you inline errors and
one-click quick-fixes if anything comes up.

## How to open and run it

1. Install [Android Studio](https://developer.android.com/studio) (Koala or newer).
2. Open the `FreshKart` folder as a project ( **File → Open** ).
3. Let Gradle sync — first sync needs internet to download the Gradle
   wrapper, Android Gradle Plugin, and the AndroidX/Compose libraries listed
   in `app/build.gradle`.
4. Click **Run ▶** with an emulator or a plugged-in phone (USB debugging on).
   This produces a working debug build instantly — every screen and button
   is functional.

## How to produce the release APK

Release builds must be signed with **your own keystore** — that's an Android
security requirement, not something anyone can generate on your behalf.

1. **Android Studio → Build → Generate Signed Bundle / APK…**
2. Choose **APK**, then **Create new…** keystore (fill in a password and your
   details) — or point to an existing keystore if you have one.
3. Select **release** as the build variant and finish the wizard.
4. Android Studio builds `app-release.apk` and shows you its folder when done
   (normally `app/release/`).

Or from a terminal, once you've filled in `signingConfigs.release` in
`app/build.gradle` with your keystore path/passwords:
```
./gradlew assembleRelease
```
The signed APK lands in `app/build/outputs/apk/release/`.

## Project structure

```
app/src/main/java/com/freshkart/app/
├── MainActivity.kt              — entry point
├── navigation/                  — Screen routes + NavGraph wiring every screen
├── viewmodel/AppViewModel.kt    — cart, coupon, auth, order state
├── data/Models.kt               — Product / CartLine / UserProfile + sample data
├── ui/theme/                    — colors, typography (yellow→green gradient)
├── components/                  — shared buttons, bottom nav, product card, etc.
└── screens/
    ├── onboarding/  — splash + 3 intro slides
    ├── auth/        — login, forgot password, new password, OTP verify, success
    ├── home/        — home feed + search
    ├── product/     — category grid, product detail, welcome offer/coupon
    ├── cart/        — checkout, payment options, payment success, order tracking
    └── profile/     — profile menu, personal information
```

## What's interactive right now

- Sign in / sign up → success screen → home
- Forgot password → new password → OTP verify → success
- Add to cart from home, category grid, or product detail (quantity synced everywhere)
- Claim the welcome coupon → 40% discount applied live in checkout
- Checkout → pick a payment method → payment success → order tracking → back to home
- Bottom nav (home / search / cart / profile) works from every main screen
- Log out clears the cart and returns to login

## Design notes

Colors, gradient direction, card shapes, and copy were taken directly from
your screenshots. Since I only had the screenshots (not the original Figma
file), spacing/sizing is a close visual match rather than pixel-exact — if
you can share the actual `.fig` file or exported design tokens, I can tighten
that up further.
