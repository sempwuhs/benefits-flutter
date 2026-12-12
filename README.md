# A Flutter take on benefits claim check

A small Flutter project (Dart) for this. Verifies a claimant when a benefit is first requested.

The claimant uploads an ID and selfie once, and the match is filed with the claim.

All the heavy lifting is the FaceOnLive engine. This code just feeds it images and reads the score.

## Running it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Gotchas

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## See also

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

This is example code, not production. Tune the thresholds before shipping.
