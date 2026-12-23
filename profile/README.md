# iKawn Mirror · Virtual try-on API and SDKs for web, iOS, Android, Flutter and React Native

[**Try the live demo**](https://ikawn.com/mirror/live-demo/) · [**Developer quickstart**](https://platform.ikawn.com/documentation/quickstart) · [**API reference**](https://platform.ikawn.com/documentation/api-reference)

[![iKawn Mirror virtual try-on on a mobile product page, a scarf preview and a full-length retail mirror](./mirror-virtual-try-on.jpg)](https://ikawn.com/mirror/live-demo/)

With [iKawn Mirror](https://ikawn.com/mirror/), shoppers can see how a garment looks as they move, turn and switch styles. Add live video or photo try-on to an online store, a mobile web app or an in-store kiosk.

## Start with a working example

- [Run the React starter](https://github.com/ikawn/virtual-try-on-react) to switch between two garments, check the first video frame and keep your API key on the server. [Read the React guide](https://ikawn.com/guides/live-virtual-try-on-react/).
- [Open the native iOS SDK and Xcode sample](https://github.com/ikawn/mirror-ios-sdk) to integrate Mirror with Swift Package Manager.
- [Open the native Android SDK and sample](https://github.com/ikawn/mirror-android-sdk) to add live try-on in Kotlin.
- [Use the Flutter SDK](https://github.com/ikawn/mirror-flutter-sdk) on Android and iOS. Release candidate.
- [Use the React Native SDK](https://github.com/ikawn/mirror-react-native-sdk) with Expo on Android and iOS. Release candidate.
- [Start from the kiosk sample](https://github.com/ikawn/mirror-kiosk-starter) to build your own try-on kiosk in Kotlin.
- [Read the Mirror Kiosk setup guide](https://github.com/ikawn/mirror-kiosk) for store tablets. The app has not been released yet.

You can browse the samples for free. Live API sessions use [Platform credits](https://platform.ikawn.com/documentation/usage-billing).

## Build a virtual fitting room

- **Live video** · [Create a session on your server](https://platform.ikawn.com/documentation/quickstart), then connect the shopper’s camera with the [browser SDK](https://platform.ikawn.com/documentation/browser-sdk). Keep your API key on the server.
- **Photo try-on** · Send a shopper photo and a product image to the [photo try-on API](https://platform.ikawn.com/documentation/photo-try-on) to generate a still preview.
- **Retail mirrors** · Follow the [portrait camera and kiosk guide](https://platform.ikawn.com/documentation/mobile#portrait-camera-and-kiosk-display) to frame a full-length display.

## Switch garments without restarting the camera

When a shopper selects another product, pass its image file to the active session.

```js
await live.set({ referenceImage: nextGarmentFile })
```

[Explore live updates](https://platform.ikawn.com/documentation/updates) · [Compare Standard and Mirror Pro](https://platform.ikawn.com/documentation/mirror-pro) · [Open the developer platform](https://platform.ikawn.com/)

## FAQ

**Can I try iKawn Mirror without an API key?**
Yes. You can browse the sample garments without a key. Live try-on needs a Platform account and credits. Eligible verified accounts receive 300 free test credits.

**Does the virtual try-on API support live video and photos?**
Yes. Use [live video](https://platform.ikawn.com/documentation/quickstart) for a moving camera view, or the [photo API](https://platform.ikawn.com/documentation/photo-try-on) for a still preview.

**Can shoppers switch garments without restarting the camera?**
Yes. Pass the next garment image to the [active session](https://platform.ikawn.com/documentation/updates).

**Which platforms are supported?**
Web, iOS 16 or later and Android 8.0 or later. Flutter and React Native are available as release candidates.

**How is usage charged?**
Try-ons use Platform credits. See [usage and billing](https://platform.ikawn.com/documentation/usage-billing).
