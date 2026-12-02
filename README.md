# Frame for iPhone

Frame is an iPhone photo coach prototype based on the user-provided Pose Coach web reference. It runs locally inside a Capacitor iOS app. The bundled MediaPipe pose model provides live body landmarks, illustrated ghost poses, alignment feedback, and framing suggestions. The app includes 25 illustrated poses across portrait, selfie, couples, and creative shooting. It has front and rear camera switching, a grid, a timer, manual capture, and a native iOS share sheet for saving a captured image to Photos or sharing it.

This is a source project, not an IPA. The iOS app has **not** been compiled or tested on an iPhone. Camera permission, WebKit MediaPipe performance, and the iOS share action require testing on a physical iPhone.

## Build on a Mac

Install Xcode, Xcode command line tools, CocoaPods, Node 22+, and pnpm. From this folder:

```sh
pnpm install
pnpm run build
pnpm exec cap sync ios
cd ios/App
pod install
open App.xcworkspace
```

In Xcode, select the **App** target. Under **Signing & Capabilities**, set your Apple team and a unique bundle identifier. Select an iPhone and use **Product > Run** for device testing. After validating on device, use **Product > Archive**, then **Distribute App** to export an IPA with an appropriate Apple signing profile. A free Personal Team can install to your own iPhone through Xcode; distribution IPA export generally needs the applicable Apple Developer signing setup.

After any web code change, run `pnpm run ios:sync`, then rebuild in Xcode.

## Verification here

- TypeScript check and Vite production build passed.
- 14 geometry, framing, and pose comparison tests passed.
- Capacitor generated the iOS Xcode project and copied the local web assets.

## Current scope

- The 25 references are illustrations, not licensed reference photographs.
- Couples mode detects up to two people for framing; its pose alignment score compares the primary person to one template. It does not yet match two bodies as a coordinated pair.
- The guidance estimates 2D framing and pose. It does not measure exact distance, analyze lighting, or assess anyone's appearance.
- Captures are held in memory until the user chooses Save or Share. Favorites use local storage. The app has no account or upload endpoint.

## Included assets

The bundled MediaPipe Pose Landmarker Lite model and WebAssembly runtime come from the user-provided Pose Coach project. MediaPipe Tasks Vision is Apache 2.0 licensed. Review all upstream asset and code licenses before public release.
