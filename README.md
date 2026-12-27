<img src="https://dynamicxrpbot.com/assets/dxb.jpg" alt="Dynamic XRP Bot logo" width="112">

# Dynamic XRP Bot (DXB)

[Official website](https://dynamicxrpbot.com/) · [Installation guide](https://dynamicxrpbot.com/install) · [Security](https://dynamicxrpbot.com/security) · [DXB Support](https://t.me/DynamicXRPbotSupport)

## Public Alpha — Now Available

DynamicXRPbot is now available for public Android testing.

[Download Latest APK](https://dynamicxrpbot.com/download?utm_source=github) · [GitHub Releases](https://github.com/cchung677-bit/DynamicXRPbot-Releases/releases) · [Facebook](https://www.facebook.com/DynamicXRPbot) · [Telegram](https://t.me/DynamicXRPbot)

DXB is a non-custodial XRP/RLUSD grid trading assistant for the XRP Ledger. Sign in with Google to register. Before trading, confirm your age and eligibility, accept the [terms](https://dynamicxrpbot.com/terms) and verify your wallet in Xaman. See the [privacy notice](https://dynamicxrpbot.com/privacy) and [changelog](https://dynamicxrpbot.com/changelog).

## What you can do

- Plan a grid with variable order sizes and preview orders before signing.
- Check open orders, review gaps and move an eligible grid when its protection rules allow.
- Keep control of your keys. Review each transaction and sign manually in Xaman. Signing may submit it immediately.

**Alpha software may contain bugs.** Trading can lose money. Open orders may fill while the app is closed. The APK is free to download. Network fees and [performance fees](https://dynamicxrpbot.com/fees) may apply. This repository distributes releases only and grants no source-code license.

## Verify before installing

Use the download link above or open GitHub Releases. Save the APK and its matching `.sha256` file from the same release in one folder. In that folder, replace the example filename below with the exact APK filename and run the checks before installing.

```sh
apk='YOUR_DOWNLOADED_FILE.apk'
sha256sum -c "$apk.sha256"
apksigner verify --print-certs "$apk"
```

Expected package `app.dynamicxrp.mobile`. The signing certificate SHA-256 must match `1243F97FE5E5B66CA81BEFF0623067544B3E28424701E1618E15FA3F0D6B7F23`.

If either check fails, stop and contact [DXB Support](https://t.me/DynamicXRPbotSupport). Never share recovery phrases, private keys or sign-in tokens.
