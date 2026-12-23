# iKawn Mirror · Virtual try-on API and SDKs for web, iOS, Android, Flutter and React Native

[iKawn Mirror](https://ikawn.com/mirror/) lets shoppers try on clothes in a live camera view or preview an outfit in a photo. [iKawn Platform](https://platform.ikawn.com/) provides the APIs and manages your API keys, usage and credits.

[**Try the live demo**](https://ikawn.com/mirror/live-demo/) · [**Developer quickstart**](https://platform.ikawn.com/documentation/quickstart) · [**API reference**](https://platform.ikawn.com/documentation/api-reference)

[![iKawn Mirror virtual try-on on a mobile product page, a scarf preview and a full-length retail mirror](./mirror-virtual-try-on.jpg)](https://ikawn.com/mirror/live-demo/)

## Start with a working example

- **Web · JavaScript** — [Run the React starter](https://github.com/ikawn/virtual-try-on-react) to switch garments on camera. Use the [browser SDK](https://platform.ikawn.com/documentation/browser-sdk) on your site or follow the [React guide](https://ikawn.com/guides/live-virtual-try-on-react/).
- **iOS · Swift** — [Open the iOS SDK and Xcode sample](https://github.com/ikawn/mirror-ios-sdk). Follow the [Swift Package Manager setup](https://platform.ikawn.com/documentation/ios-sdk).
- **Android · Kotlin** — [Run the Android sample](https://github.com/ikawn/mirror-android-sdk) and follow the [Kotlin SDK guide](https://platform.ikawn.com/documentation/android-sdk).
- **Flutter · Release candidate** — [Try the Flutter SDK](https://github.com/ikawn/mirror-flutter-sdk) for Android and iOS. [Flutter setup](https://platform.ikawn.com/documentation/mobile#flutter-sdk).
- **React Native · Release candidate** — [Try the React Native SDK](https://github.com/ikawn/mirror-react-native-sdk) for Android and iOS with [Expo Modules](https://platform.ikawn.com/documentation/mobile#react-native-sdk). Use a development build. Expo Go cannot load the native view.
- **Retail kiosk · Kotlin** — [Build a kiosk from the Android starter](https://github.com/ikawn/mirror-kiosk-starter) with an offline preview and sample session server.
- **Store tablets** — [Read the Mirror Kiosk setup guide](https://github.com/ikawn/mirror-kiosk). The kiosk app has not been released yet.

## Build a virtual fitting room with iKawn Platform

Try your product in [Playground](https://platform.ikawn.com/playground/live), then create an API key in [iKawn Platform](https://platform.ikawn.com/keys). Keep the key on your server.

- **Live video** — Your server creates a session with `POST https://api.ikawn.com/v1/sessions`. Return the scoped session response to the authenticated client. The SDK connects the camera. See the [session lifecycle](https://platform.ikawn.com/documentation/session-lifecycle).
- **Photo try-on** — Your server sends a person photo and a product image to `POST https://platform.ikawn.com/v1/images/try-on`. Follow the [photo API guide](https://platform.ikawn.com/documentation/photo-try-on) to retrieve the result.
- **Retail mirrors** — Follow the [portrait camera and kiosk guide](https://platform.ikawn.com/documentation/mobile#portrait-camera-and-kiosk-display) to frame a full-length display.

### Switch garments without restarting the camera

<p align="center">
  <a href="https://github.com/ikawn/virtual-try-on-react"><img src="./garment-switch.gif" width="480" alt="Garment changing from a blue shirt to a beige jacket during a live iKawn Mirror try-on"></a>
  <br>
  <em>The presenter is AI-generated. Try-on footage was filmed with iKawn, then sharpened for video.</em>
</p>

When a shopper selects another product, pass its image to the active JavaScript SDK session.

```js
await live.set({ referenceImage: nextGarmentFile })
```

[Explore live updates](https://platform.ikawn.com/documentation/updates) · [Compare Standard and Mirror Pro](https://platform.ikawn.com/documentation/mirror-pro) · [Recording controls and privacy](https://platform.ikawn.com/documentation/recording-privacy)

## API documentation for developers and AI agents

- **Find a guide** — [Documentation index for agents (llms.txt)](https://platform.ikawn.com/llms.txt) · [Full documentation in Markdown](https://platform.ikawn.com/llms-full.txt) · [Quickstart in Markdown](https://platform.ikawn.com/documentation/quickstart.md)
- **Inspect requests and responses** — [OpenAPI specification](https://platform.ikawn.com/openapi.json) · [Public Postman workspace](https://www.postman.com/ikawn-mirror/ikawn-mirror-api) · [Importable Postman collection](https://platform.ikawn.com/postman.json)
- **Maintain an integration** — [Errors and support](https://platform.ikawn.com/documentation/errors) · [Release notes](https://platform.ikawn.com/documentation/releases)
- **Read the guides** — [English](https://platform.ikawn.com/documentation) · [Português do Brasil](https://platform.ikawn.com/pt-br/documentation) · [Español](https://platform.ikawn.com/es/documentation)

## FAQ

**Q: Can I try iKawn Mirror without an API key?**

> **A:** Yes. You can browse sample garments without a key. Live API sessions require a Platform account and credits. Eligible verified accounts receive 300 free test credits.

**Q: Does the virtual try-on API support live video and photos?**

> **A:** Yes. Use [live video](https://platform.ikawn.com/documentation/quickstart) for a moving camera view or the [photo API](https://platform.ikawn.com/documentation/photo-try-on) for a still preview.

**Q: Can shoppers switch garments without restarting the camera?**

> **A:** Yes. Send the next garment image to the [active session](https://platform.ikawn.com/documentation/updates).

**Q: Which platforms are supported?**

> **A:** Use JavaScript for browsers, Swift for iOS 16 or later, or Kotlin for Android 8.0 or later. Flutter and React Native with Expo Modules are available as release candidates for Android and iOS.

**Q: How is usage charged?**

> **A:** Live try-on uses credits by connected time, including idle time while connected. Photo try-on uses credits per successful image. See [usage and billing](https://platform.ikawn.com/documentation/usage-billing) for current rates.
