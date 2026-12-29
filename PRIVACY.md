# Privacy

SDK Keeper collects no usage data and sends nothing about you or your projects anywhere.

## Network requests

The plugin makes two kinds of requests, both without cookies, accounts or identifiers (the user agent is `sdk-keeper`):

| Service | Request | Why |
|---|---|---|
| [foojay Disco API](https://api.foojay.io) | the list of maintained Java versions | to know which versions are LTS |
| [SDKMAN API](https://sdkman.io) | the Java releases available for your platform (e.g. `darwinarm64`) | update notifications and `.sdkmanrc` checks |

Both services see your IP address, as with any web request.
Installing a JDK runs your local `sdk` command, which talks to SDKMAN as it always does.

## Files outside the IDE

By default the plugin maintains symbolic links in `~/.jdks-lts` (one per Java version).
It changes Maven's `~/.m2/toolchains.xml` only if you turn that on.
Both can be switched off under *Settings | Tools | SDK Keeper*.

## Error reports

When the IDE shows an error from SDK Keeper, you can send a report from its error dialog.
Nothing is sent unless you click *Report*.
The report goes through the JetBrains Marketplace to the plugin author and contains the stack trace, the IDE and plugin versions and any text you add.
JetBrains' [privacy policy](https://www.jetbrains.com/legal/docs/privacy/privacy/) applies to that transfer.
