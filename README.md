# Bunker Radio for Android

The Android companion app for a Bunker Radio station: the radio's face on your phone, with its
presets, display, spectrum and keys, plus listening to the receiver's audio on the phone.

It talks to the bunker machine's web bridge (port 8092) on your own home network. It doesn't
connect anywhere else.

## Install

1. Open the [latest release](../../releases/latest) on your phone and tap **BunkerRadio-x.y.apk**.
2. When Android says it can't install apps from this source, tap **Settings**, turn on
   **Allow from this source**, and go back.
3. Tap **Install**. If Google Play Protect warns about an unknown app, tap **More details**, then
   **Install anyway**. It warns because the app isn't from the Play Store.
4. Open **Bunker Radio**. It looks for bunkers on your Wi-Fi and lists them. Tap yours.

Your bunker shows up only after phone access is turned on there (once, on the bunker machine):

```
bash deploy/phone-access.sh on
```

You can also type its address (like `192.168.1.50`) under ⚙ → Address.

## Listening away from home (optional)

Install [Tailscale](https://tailscale.com) on the bunker and on the phone, using your own
account. Then put the bunker's Tailscale `100.x` address under ⚙ → **Away from home**. The app
switches to it by itself whenever your home network isn't reachable. Never forward port 8092 on
your router: the bridge has no password.

## Updating

Install the newer file from the releases page over the old app. Your settings are kept.
