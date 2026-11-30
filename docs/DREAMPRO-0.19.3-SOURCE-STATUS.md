# Dream Pro 0.19.3 source status

This branch contains the Dream Pro adaptation based on upstream commit `f837401c9d1094dcc566253f88c1602d1150fc31` and tree `c37b88e7abb4ed3e7ac449323f43cc15cdb0250e`.

## Included adaptation

- Select the eye-buffer projection path for the Dream Pro menu during XR initialization.
- Publish the owned opaque copy in GL command order when the EGL context owner matches, while retaining cross-context, retirement, reuse, and texture-lifetime synchronization.
- Submit a GPU server wait for a producer-ready fence that has already been flushed, limited to the MPV acquire JNI TLS scope.
- Keep the automatic, original-size, 8K, 6K, 5K, and 4K decoded-output-width choices.
- Keep the upstream SMB implementation. The v17 custom SMB keyboard and tests, subtitle cache, and PC subtitle tool are outside this adaptation.

## Correspondence boundary

The source tree matches most of the public files checked against the desktop APK `Thru3D-OpenXR-0.19.3-release-20261129.apk`, whose SHA-256 is `9aca700dc0432704ac1a0a0c43f53c45bed16ccd69621c74e12449866760126e`.

The APK also contains debug capture and diagnostic differences in `main.gd` and `library_menu.gd` that are not present in the public baseline. A local package was rebuilt by applying an exact local overlay to the APK-related inputs. That package is evidence for local testing and is not a claim that this public branch alone reproduces the signed APK byte for byte.

## What is required before publishing the APK

The corresponding source and build record still need the exact script overlay, Godot export template, Android toolchain, OpenXR Vendors inputs, native MPV and FFmpeg source and patches, external model and scene inventory, generated-resource recipes, third-party notices, and applicable installation information. Signing keys and private media remain local materials.

Until those inputs are available and the rebuilt output is checked against the target APK, an APK release should remain labeled as a local test build. The project source remains GPL-3.0-only, together with the licenses and source obligations of the third-party components listed in `docs/LICENSING.md` and `third_party/`.
