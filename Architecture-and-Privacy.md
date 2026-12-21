STTV-M3E is a fork of [SmartTwitchTV](https://github.com/fgl27/SmartTwitchTV), adapted for Android TV. The app combines a web-based interface in an Android WebView with native Android playback. The interface and native player communicate through a bridge; the fork bundles its interface rather than loading the upstream hosted interface during normal startup.

## Network services

Twitch remains central to the app: authentication and API/GraphQL requests support account and browsing features, HLS hosts deliver streams, IRC supports chat, and Twitch/CDN hosts deliver assets. Playback hostnames can be dynamic. Twitch-side watch/history behavior remains; this is not an offline or tracking-free client.

Depending on features and settings, the app can also contact BTTV, FFZ and 7TV for emotes, recent-message services, ping-monitoring targets, launcher integration or configured playback proxies. Google Drive backup is user-enabled. See the [source-based endpoint inventory](https://github.com/Paowee/STTV-M3E/blob/main/docs/NETWORK_ENDPOINTS.md) for hosts, purposes and qualifications.

## Privacy scope

The repository inventory describes removal of normal-startup Firebase/Google analytics and telemetry, upstream version/APK requests and the hosted interface. That does not mean the app makes no network requests, nor does it prevent Twitch or optional services from recording activity. The inventory is based on source inspection, not a packet capture; hosts can change and runtime destinations can be dynamic. Review the linked document and the services you enable for current details.