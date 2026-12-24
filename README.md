# T3 Code Nitro IPA

Unofficial, unsigned IPA builds of the Nitro UI trial app (`apps/mobile-nitro`) from [pingdotgg/t3code](https://github.com/pingdotgg/t3code).

An hourly workflow checks upstream for commits that change the iOS app (the same paths upstream's own Nitro CD watches), builds a Release archive on a GitHub-hosted Xcode 27 runner, publishes the IPA as a release and updates `source.json`.

Feather / AltStore source:

```
https://raw.githubusercontent.com/Nichokas/t3code-nitro-ipa/main/source.json
```

The IPA is unsigned: sign it with your own certificate (Feather, Sideloadly). Push notifications and universal links depend on T3 Tools' Apple team and won't work under another signature.
