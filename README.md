# SMART MD Wellness — iOS build (Capacitor + Codemagic, no Mac needed)

This wraps the live Base44 PWA (https://smart-md-flow.com) in a Capacitor iOS shell and builds a signed .ipa on Codemagic's cloud Macs (free tier), publishing to App Store Connect. Resubmission to existing app record **Apple App ID 6760337149** (Victor Gonzalez account).

## ⚠️ Confirm BEFORE building
1. **Exact bundle ID.** `capacitor.config.json` + `codemagic.yaml` use `com.smartmd.wellness` as a placeholder. It MUST match the bundle id of the existing App Store record 6760337149. Get it from App Store Connect → the app → App Information → Bundle ID, and replace everywhere if different. (Wrong bundle id = build won't attach to the app.)
2. **Paid Apps / Program License Agreement must be ACCEPTED** (developer.apple.com → Agreements) or the upload/submit is blocked.

## One-time setup (Moe)
1. **App Store Connect API key:** App Store Connect → Users and Access → Integrations → App Store Connect API → generate key (Admin/App Manager). Download the **.p8** (store LOCAL only), note **Key ID** + **Issuer ID**.
2. **Codemagic:** sign up (free), Teams → Integrations → App Store Connect → add the .p8 + Key ID + Issuer ID, name it `SMARTMD_ASC_KEY` (matches `codemagic.yaml`).
3. Push this folder to a **private Git repo** (GitHub/GitLab/Bitbucket) → connect it in Codemagic → it auto-detects `codemagic.yaml`.

## Build
- Codemagic → Start new build → workflow `ios-capacitor`. ~6–8 min → signed .ipa → auto-uploaded to App Store Connect → TestFlight.

## Then in App Store Connect (Moe, ~15 min)
- Select the new build for the version.
- App Review Information → paste the 5-question answers + reviewer creds from `vault/smartmd-wellness/app-store-resubmission-package.md` §3 (reviewer `reviewer@smart-md-flow.com` / `ResearchReviewer2026!`).
- Upload the 24 screenshots (URLs in `vault/smartmd-wellness/app-store-screenshot-urls.md`).
- Paste Description / keywords / promo text (§8.5–8.7).
- Submit for review.

## iOS Info.plist usage strings (Capacitor adds Info.plist on `cap add ios`; add these in ios/App/App/Info.plist before build)
```xml
<key>NSCameraUsageDescription</key><string>Take a photo for your profile.</string>
<key>NSPhotoLibraryUsageDescription</key><string>Upload a photo from your library.</string>
<key>NSUserNotificationsUsageDescription</key><string>Get dose reminders at your chosen times.</string>
```
(No location/tracking — keep them omitted to match the privacy label.)

## 4.2 (minimum functionality) note
This is a remote-URL wrapper of a PWA. The app passed to review before, and it has native auth (Sign in with Apple), push reminders, and a reconstitution calculator — these reduce 4.2 "just a website" risk. If Apple flags 4.2, the fallback is to bundle a static export + enable more native plugins (push via @capacitor/push-notifications). Keep this README's risk note with the submission.
