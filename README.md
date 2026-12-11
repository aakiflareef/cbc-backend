# VisualSoft Distribution Pro (v3) — Native C# .NET MAUI + SQLite + Universal SQL Express Sync Bridge

**Developed for VisualSoft Systems (53C Akuressa Road, Katugoda, Galle, Sri Lanka)**

## What's Inside This Package
1. **`VisualSoft.Mobile/`** — Native Android **.NET 9 MAUI (C# / XAML) + Offline SQLite** app:
   - **Strict Device-Dependent Lock:** Hardware `AndroidId` hashed with SHA-256 + HMAC-SHA256 activation key stored in Android `SecureStorage`.
   - **White-Label ERP Client Branding:** Change any client's Distribution Name, Invoice Header, Address, Phone, and Invoice Prefix without rebuilding the APK. Protected by VisualSoft Admin PIN (default: `2026`) + **Stealth Mode** (5-tap VisualSoft logo unlock).
   - **Field Invoicing:** Multi-price tiers (`Wholesale`, `Retail`, `Dealer`), **Free Issues / Bonus Qty**, **Sales Returns**, live stock deduction, credit limit alerts, and Cash/Partial/Credit billing.
   - **Items & Stock Manager:** Add, Edit, Quick Restock (`+10/+50`), and Search products directly in SQLite.
   - **Reports & Collections:** Outstanding Invoices aging, Customer Ledger running balances, **PDC Cheque Tracking** (Cleared/Bounced with automatic ledger reversal), and **Van Stock Reconciliation**.
   - **End-of-Day (EOD) File Downloads:** Daily Sales `.CSV`, Branded Outstanding & Customer Ledger Report `.HTML` (Print to PDF), Full SQLite `.ZIP` Backup, plus **1-Tap SQL Express Sync**.
2. **`VisualSoft.SyncBridge/`** — Universal **ASP.NET Core 9 Web API** that connects the mobile app to **any ERP client's SQL Server Express** database without changing C# code.
3. **`SQL_Adapters/Universal_SQLExpress_Adapter.sql`** — Drop-in SQL Views + Staging Tables + Stored Procedure template (takes 5 minutes to map to any client's ERP database).
4. **`.github/workflows/build-android-apk.yml`** — Cloud APK Auto-Builder (Zero Visual Studio required!).

---

## How to Get Your Ready-to-Install `.APK` in 5 Minutes (GitHub Cloud Build)

1. Create a **Private** repository on [github.com](https://github.com/new) (e.g., `visualsoft-distribution-mobile`).
2. Extract this ZIP file on your PC.
3. Upload all extracted files (make sure the `.github` folder is included!) to your private GitHub repo using GitHub Desktop or Git CLI:
   ```bash
   git init
   git add .
   git commit -m "Initial VisualSoft Distribution Pro v3"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/visualsoft-distribution-mobile.git
   git push -u origin main
   ```
4. Open your repo on GitHub → click the **Actions** tab → click **Build VisualSoft Distribution Android APK**.
5. Wait ~4–6 minutes until the green checkmark appears.
6. Scroll down to **Artifacts** → download **`VisualSoft-Distribution-Android-APK`**, extract the `.zip`, and install **`VisualSoft-Distribution-Release.apk`** directly on your Android phone!

### Production Signing Key (Optional — Recommended Before Client Rollout)
By default, the first cloud build generates a valid release keystore automatically so you can test right away. Before deploying to real ERP clients (so future app updates install smoothly over older versions), generate one permanent keystore on your PC and add 4 GitHub Repository Secrets (**Settings → Secrets and variables → Actions**):
- `ANDROID_KEYSTORE_BASE64` (Base64 encoded `.keystore` file)
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

---

## First Launch & Admin PIN
- **First Launch Activation:** Tap **Generate Offline Trial Key (Demo)** → **Verify & Unlock Device** (in production, issue keys via `VisualSoft.SyncBridge` `/api/license/issue`).
- **VisualSoft Admin PIN:** `2026` (changeable inside **Branding** tab).
- **Stealth Mode:** When enabled in Branding, the Branding tab is hidden from field reps—simply tap the **VisualSoft** logo badge **5 times** on the Home screen to open Admin Settings.
