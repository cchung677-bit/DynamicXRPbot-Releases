<img src="https://dynamicxrpbot.com/assets/dxb.jpg" alt="Dynamic XRP Bot logo" width="112">

# Dynamic XRP Bot (DXB)

[Official website](https://dynamicxrpbot.com/) · [Installation guide](https://dynamicxrpbot.com/install) · [Security](https://dynamicxrpbot.com/security) · [DXB Support](https://t.me/DynamicXRPbotSupport)

## Public Alpha — Coming Soon

**Public APK downloads and registration are not open.** This repository is reserved for official Android releases. DXB is a non-custodial grid trading assistant for XRP/RLUSD on the XRP Ledger.

The [official website](https://dynamicxrpbot.com/) is the source for product documentation and policies. See the [changelog](https://dynamicxrpbot.com/changelog) and [fees](https://dynamicxrpbot.com/fees) for details. The [privacy notice](https://dynamicxrpbot.com/privacy) and [terms](https://dynamicxrpbot.com/terms) are under review and are not yet in effect.

## Seven features

1. **Robot planning.** Compare grid settings and estimated APY before trading. The [19.7% example](https://dynamicxrpbot.com/#apy) is a simple annualized estimate before costs. It excludes network and performance fees and does not guarantee a return.
2. **Grid preview.** See how a new center would change your orders. Prices can leave the grid. Live Move Grid is unavailable.
3. **Variable order sizes.** Plan larger XRP purchases at lower levels and smaller sales at higher levels.
4. **24-hour protection.** Pause and observe price movements before reconsidering the grid. You can end the pause early.
5. **Flexible capital.** No fixed-term deposit is required. Ledger reserves, fees and open orders limit your available balance.
6. **Self-custody.** You control your keys. Review each transaction and sign it manually in Xaman. Signing may submit it immediately.
7. **Next-order suggestions.** Check Orders compares quotes with open orders and suggests gaps to refill, skipping occupied and reserved levels.

Trading can lose money. Open orders may fill while the app is closed. The planned APK download is free. Network fees and [performance fees](https://dynamicxrpbot.com/fees) may apply. This repository distributes releases only and grants no source-code license.

## Verify before installing

Once a release is available, use only the official release page linked from the website. Download the APK and matching SHA-256 checksum. Compare the file hash with the published checksum and verify the Android signature before opening the APK.

```sh
sha256sum -c DynamicXRPbot-Android-V1-alpha.75.apk.sha256
apksigner verify --print-certs DynamicXRPbot-Android-V1-alpha.75.apk
```

Expected package `app.dynamicxrp.mobile`. The signing certificate SHA-256 must match `1243F97FE5E5B66CA81BEFF0623067544B3E28424701E1618E15FA3F0D6B7F23`.

If either check fails, stop and contact [DXB Support](https://t.me/DynamicXRPbotSupport). Never share recovery phrases, private keys or sign-in tokens.
