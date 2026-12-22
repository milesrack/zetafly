# ZetaFly Mobile

A fruit fly playing Zetamac, embedded on mobile.

Before building the app, set the WebView URL in [lib/main.dart](lib/main.dart) to the HTTPS address of your Zetafly instance.

### Android Release Signing

Copy `android/key.properties.example` to `android/key.properties`
and configure your local signing credentials.

The keystore and `key.properties` must never be committed.
