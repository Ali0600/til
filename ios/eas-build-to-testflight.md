# EAS Build → TestFlight (mobile CI/CD)

EAS (Expo Application Services) builds your app in the cloud and can ship it to Apple.
`eas build` produces a signed `.ipa` (handling Apple certs/provisioning for you);
`eas submit` uploads it to App Store Connect; **TestFlight** then distributes that
build to testers before any public App Store release.

**Why it came up:** Getting grocery-helper onto an iPhone for testing without local
Xcode ceremony. Config lives in `eas.json` (build + submit profiles) and `app.json`
(bundle id); the production profile injects `EXPO_PUBLIC_API_URL` so the build points
at the hosted backend.

**Takeaway:** EAS = managed mobile CI/CD; TestFlight = Apple's beta channel (requires
a paid Apple Developer account). Test there before submitting to the App Store.
