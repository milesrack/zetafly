# ZetaFly Mobile

A fruit fly playing Zetamac, embedded on mobile.

The published builds load the retired hosted demo. To build your own copy, replace the URL in [lib/main.dart](lib/main.dart) with the HTTPS address of your Zetafly instance.

### Android Release Signing

Copy `android/key.properties.example` to `android/key.properties`
and configure your local signing credentials.

The keystore and `key.properties` must never be committed.
