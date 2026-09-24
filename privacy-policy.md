# Privacy Policy — PhotoSearch

**Effective date:** September 24, 2026

## Summary

PhotoSearch runs **entirely on your device**. Your photos are never uploaded,
shared, sold, or sent anywhere. The app has no servers, no accounts, no
analytics, and no advertising. It works fully offline.

## What the app accesses

| Data | Why | Where it goes |
|---|---|---|
| Your photo library (read-only) | To index your photos and find visually similar ones | **Nowhere.** Photos are processed on-device by a machine-learning model (DINOv2) and never leave your phone. |
| Images you share *into* the app via the Android share sheet | To search your library for visually similar photos | **Nowhere.** The shared image is analyzed once, in memory, and is never stored. |
| Notifications permission | To show indexing progress while the app works in the background | Not applicable — used only to display a local progress notification. |

## What the app stores

- **On-device only:** a numeric embedding (a 384-number vector) per photo,
  stored in a local database on your phone. These vectors are mathematical
  descriptions used for similarity search; they never leave the device and are
  deleted when you uninstall the app or clear its data.

## Data collection, sharing, and third parties

- **Data collected off-device:** none.
- **Data shared with third parties:** none.
- **Third-party SDKs that transmit data:** none. The app bundles the ONNX
  Runtime inference engine, which runs locally.
- **Network usage:** the app itself performs no network communication. Its
  photo search works fully offline. (Bundled libraries such as the image
  loader and WorkManager merge an unused `INTERNET` permission into the final
  manifest; no photo, embedding, or personal data is ever transmitted.)

## Children's privacy

The app does not collect any personal information from anyone, including
children.

## Changes to this policy

If this policy changes, the updated version will be posted at this URL with a
new effective date.

## Contact

If you have questions about this policy, contact the developer at:
**usmanmemon791@proton.me**
