[README (1).md](https://github.com/user-attachments/files/36607655/README.1.md)
# Khan IELTS — Native Android App + Hardened WordPress REST API

Complete full-stack starter implementation for **Khan IELTS (`online.khanielts.app`)**:
- **Backend:** `khan-ielts-backend/khan-ielts-api/khan-ielts-api.php` (v2.0.0)
- **Android App:** `khan-ielts-android/` (Kotlin + Jetpack Compose + Material 3 + Retrofit 2 + DataStore + MVVM, **zero WebView**)
- **Cloud APK Builder:** `.github/workflows/build-apk.yml`

---

## 1. Deploy the Hardened WordPress Plugin
1. Zip the `khan-ielts-backend/khan-ielts-api/` folder (or upload `khan-ielts-api.php` into `wp-content/plugins/khan-ielts-api/khan-ielts-api.php`).
2. In WordPress Admin → **Plugins**, activate **Khan IELTS Native App API**.
3. Permalinks: ensure **Settings → Permalinks** is set to **Post name** so `/wp-json/khanielts/v1/*` routes resolve cleanly.

### Key Security Upgrade (v2.0.0)
Replaced Deliverable 1's Base64 `username:password` Basic Auth with **expiring opaque Bearer tokens**:
- Tokens are generated with `random_bytes(32)`, stored **SHA-256 hashed** in user meta (`_khanielts_api_tokens`), capped at 5 active device sessions, and expire after 30 days.
- All protected routes validate `Authorization: Bearer <token>` and enforce `manage_options` on `/admin/*`.

---

## 2. Build the Ready-Made APK (1-Click Cloud Build)
Because this sandbox environment does not have the Android SDK installed, you can generate the installable `.apk` using either:
- **GitHub Actions (recommended):** Push this workspace to a GitHub repository, open the **Actions** tab, run **Build Khan IELTS Android APK**, and download the **`Khan-IELTS-debug-apk`** artifact (`app-debug.apk`).
- **Android Studio:** Open `khan-ielts-android/`, let Gradle sync, and click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
