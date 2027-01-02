# Android Apps & Google Play (TWA)

> **Availability:** **Settings → Mobile App** is available in Project Settings for packaging live `PROD` sites into signed Android apps, and `window.SiteMillsMobile` is served on every SiteMills app via `pwa-client.js` with automatic web browser fallbacks across all environments (`Working Draft`, `DEV`, `STAGING`, `PROD`).

SiteMills can package any live web app into a signed Android app (Trusted Web Activity, or TWA) directly from **Settings → Mobile App** — no Android Studio or local build toolchain required. Once Digital Asset Links verify, your app opens full-screen without a browser URL bar and can call opt-in native Android capabilities through `window.SiteMillsMobile`.

---

## 1. Resumable Setup Wizard (Settings → Mobile App)

Open your project in the SiteMills Dashboard and go to **Settings → Mobile App**. Progress saves automatically in your browser so you can resume where you left off. In Step 1, choose **Test on my Android phone** (`.apk`, 3 steps: `1. Goal & Site`, `2. App Style`, `3. Build & Install`) for quick QR side-loading, or **Publish to Google Play** (`.aab`, 4 steps: `1. Goal & Site`, `2. App & Features`, `3. Build Bundle`, `4. Play Launch Kit`) for a full store release:

### 1. Goal & Site
Pick your goal, confirm your live HTTPS URL, and run 6 live preflight checks against your site (probing up to `256 KiB` per page or manifest):
- **HTTPS Site Live** (`httpsLive`): Confirms `https://<host>/` is reachable over HTTPS.
- **Custom Domain** (`customDomain`): Recommends connecting your own domain before publishing to Google Play (a `*.sitemills.com` subdomain works for testing).
- **Mobile Viewport** (`viewportMeta`): Verifies `<meta name="viewport">` is present on the homepage.
- **Web App Manifest** (`manifest`): Checks for a valid same-origin manifest linked from the homepage (or standard manifest path).
- **App Icon (512×512)** (`icon512`): Checks that the manifest declares a `512×512` icon.
- **Privacy Policy** (`privacyPolicy`): Checks that `/privacy` is reachable over HTTPS.

*(Live `/.well-known/assetlinks.json` verification runs in **4. Play Launch Kit**, after you have build fingerprints or your Google Play App Signing SHA-256 fingerprint.)*

### 2. App Style / App & Features
Set your Android app identity and optional device capabilities:
- **App Name** and **Short Name** (launcher icon label).
- **Theme Color** and **Background Color** (toolbar and splash screen colors).
- **Version overrides** (optional, in the Google Play flow): `versionCode` increments automatically on each build, and `versionName` defaults to `1.0.<versionCode>`.
- **Package Name**: generated automatically for your production app from your project identifier (reverse-DNS format, e.g., `com.example.myapp`).
- **App Icon**: APK and AAB builds fetch your site's PNG icon when available and bake it into adaptive Android launcher icons (with safe-zone padding), falling back to a generated monogram badge if no usable PNG icon is found.
- **Native Capabilities** (all 5 are opt-in in the build configuration; `haptics` and `share` are pre-selected in the dashboard UI, and `play-billing` is shown in the Google Play flow — enable only what your app uses):
  | Capability ID | Label | Notes |
  | --- | --- | --- |
  | `haptics` | Haptic Feedback | Opt-in (pre-selected in UI). Adds `VIBRATE` permission for tactile feedback. |
  | `share` | Native Share Sheet | Opt-in (pre-selected in UI). Opens the Android system share sheet from `window.SiteMillsMobile.share()`. No dangerous Android permissions required. |
  | `play-billing` | Google Play Billing | Opt-in. Enables Digital Goods API / Play Billing delegation inside the TWA. Play Console setup required. |
  | `notifications` | Push Notifications | Opt-in. Delegates web notifications to the Android notification tray. Adds `POST_NOTIFICATIONS` runtime permission. |
  | `location` | Geolocation Delegation | Opt-in. Shares device location through TWA location delegation. Adds `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` (disclose in Data Safety). |

### 3. Build & Install / Build Bundle
Build and verify signed Android artifacts for your project:
- **APK (`apk`)**: For direct side-load testing on an Android phone.
- **AAB (`aab`)**: Android App Bundle required for Google Play Console uploads.
- **Isolated Signing Keys**: Your project's Android upload signing keystore is generated automatically and stored in an encrypted project vault, completely separate from your app's runtime `ctx.env` variables. Deleting the project deletes it for good, along with the builds, install links and Google Play service account key.
- **Shareable QR & Link Test Install**: For completed APK builds, generate a QR code and copyable install link to scan on an Android phone or send to remote testers without manual file transfers. Opening the link shows a Tap-to-Download page (so chat link previews do not use up downloads) with two modes: **Share link** (default: **24 hours**, up to **10 downloads**) and **Quick QR** (**10 minutes**, up to **3 downloads**).

Build progress moves through **Queued → Configuring → Assets & Keystore → Gradle Build → Signing → Ready**.

### 4. Play Launch Kit (Google Play goal)
Everything needed to submit your app to Google Play Console:
- **Play Store Graphics Pack (ZIP)**: One-click download bundling:
  - `512×512` opaque Play Store icon (generated monogram badge styled from your App Name and Theme Color)
  - `1024×500` feature graphic
  - `450×800` phone screenshots (automated capture runs only for single-label `*.sitemills.com` hosts when capture is configured; automated screenshots are skipped on custom domains, where you should supply your own screenshots)
  - `store-listing-draft.txt` (pre-filled listing copy) and `README.txt`
- **Play Store Checklist & Copy-Ready Metadata**: Reminders for Data Safety declarations, Privacy Policy URL, account deletion web URL (required if users can create accounts), and copy-ready app metadata.
- **Digital Asset Links Fingerprints**: Paste your Google Play App Signing SHA-256 certificate fingerprint after your first Play Console upload (alongside your upload key fingerprint) and run live `/.well-known/assetlinks.json` verification here so Play Store installs open without a browser URL bar.
- **Direct Google Play Upload**: Upload the **very first `.aab` manually in Google Play Console** and invite your Google Cloud service account in Play Console with **Release manager** access for the app. Then connect the service account JSON key in SiteMills (stored encrypted, isolated from app runtime `ctx.env` variables) to push completed **`PROD`** `.aab` builds directly to **Internal testing**, **Closed (Alpha)**, **Open (Beta)**, or **Production** tracks as **Draft** (recommended) or **Completed** releases.

---

## 2. Native Android API (`window.SiteMillsMobile`)

Every SiteMills app loads `pwa-client.js`, which exposes `window.SiteMillsMobile` automatically. Inside an installed Android TWA, calls invoke native Android features; in standard web browsers, each method falls back cleanly so the same React code runs everywhere.

| Method | Signature | Behavior & Web Fallback |
| --- | --- | --- |
| `isTwa` | `isTwa(): boolean` | Returns `true` when connected to the Android TWA session or launched from an `android-app://` referrer. |
| `isNativeApp` | `isNativeApp(): boolean` | Returns `true` inside an Android TWA or native web-message container. |
| `getCapabilities` | `getCapabilities(): Promise<string[]>` | Resolves to the list of enabled mobile capabilities. Web fallback checks `navigator.share` and `navigator.vibrate`. |
| `getDeviceInfo` | `getDeviceInfo(): Promise<Record<string, unknown>>` | Resolves to device details inside the Android app. Web fallback returns `{ platform: 'web', userAgent, isTwa, isNativeApp }`. |
| `share` | `share(payload: { title?: string; text?: string; url?: string }): Promise<unknown>` | Opens the native Android share sheet. Web fallback calls `navigator.share({ title, text, url })` or rejects if unavailable. |
| `haptic` | `haptic(style?: 'light' \| 'medium' \| 'heavy'): Promise<unknown>` | Triggers tactile feedback (`style` defaults to `'light'`). Web fallback calls `navigator.vibrate(...)` or resolves `{ triggered: false }`. |
| `openExternalUrl` | `openExternalUrl(url: string \| { url: string }): Promise<unknown>` | Opens an external URL outside the Android app (rejects if empty; Android TWA rejects non-`https://` URLs with `UNSAFE_URL`). Web fallback uses `window.open(url, '_blank', 'noopener,noreferrer')`. |

### TypeScript Helper Example

Use a typed accessor so strict TypeScript does not emit `TS2339`:

```ts
type SiteMillsMobileApi = {
  isTwa: () => boolean;
  isNativeApp: () => boolean;
  getCapabilities: () => Promise<string[]>;
  getDeviceInfo: () => Promise<Record<string, unknown>>;
  share: (payload: { title?: string; text?: string; url?: string }) => Promise<unknown>;
  haptic: (style?: 'light' | 'medium' | 'heavy') => Promise<unknown>;
  openExternalUrl: (url: string | { url: string }) => Promise<unknown>;
};

function mobileApi(): SiteMillsMobileApi | undefined {
  return (window as unknown as { SiteMillsMobile?: SiteMillsMobileApi }).SiteMillsMobile;
}

export async function shareItem(title: string, url: string) {
  const mobile = mobileApi();
  if (mobile?.share) {
    try {
      await mobile.share({ title, url });
      return;
    } catch {
      // Fall through to clipboard when share is unavailable or cancelled
    }
  }
  await navigator.clipboard?.writeText(url);
}
```

---

## 3. Limits, Error Codes & Environment Behavior

- **Error codes & timeout**: Inside an Android TWA, `window.SiteMillsMobile` calls reject with `CAPABILITY_DISABLED` when the requested capability is not enabled for that build, reject with `UNSAFE_URL` if `openExternalUrl` receives a non-`https://` URL, and time out after `10s`.
- **Environments**: `window.SiteMillsMobile` loads across `Working Draft`, `DEV`, `STAGING`, and `PROD` with browser fallbacks. **Settings → Mobile App** packages live `PROD` sites, and Direct Google Play Upload sends completed `PROD` `.aab` builds only.
- **Build limits & timeouts**: Each project may run **1 active build at a time** (a second concurrent trigger returns HTTP `409`). Build triggers are rate-limited to **5 builds per hour per project** and **10 builds per hour per user** (HTTP `429` with `Retry-After`). Pending builds use a bounded shared queue (HTTP `503` with `Retry-After` when full). Each Android build has a **5-minute (`300s`) timeout**, and Direct Google Play Upload accepts `.aab` artifacts up to **`150 MiB`**.
- **Preflight & install limits**: Step 1 preflight checks read up to `256 KiB` per probed page or manifest. APK test install links open a Tap-to-Download page (link previews do not consume downloads) and allow up to **10 downloads within 24 hours** for **Share link** (default) or up to **3 downloads within 10 minutes** for **Quick QR**.
- **Graphics Pack screenshots**: Automated `450×800` captures run only for single-label `*.sitemills.com` hosts when capture is available; custom domains skip automated capture.
