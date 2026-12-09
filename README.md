# Mintly — Android APK Build Kit (Admin + Household Real-Time Sync)

Minimal frosted expense & income manager with **Admin Mode** (Personal + Household + All Combined) and **Household Member Mode** (Pappa: Household-only access, zero visibility into Personal), plus instant two-phone sync via Firebase Realtime Database (free Spark tier).

## 1. Build the Android APK (No Android Studio Needed)
1. Unzip this folder and push it to a private GitHub repository.
2. Open the **Actions** tab → `Build Android APK` runs automatically (~2 minutes).
3. Download **Mintly-debug-apk** from **Artifacts** and install `app-debug.apk` on both your phone and Pappa's phone.

*(Or locally with Node 18+ & Android Studio: `npm install && npx cap add android && npx cap sync android && npx cap open android`.)*

## 2. Set Up Free Instant Sync (3 Minutes)
1. Go to [Firebase Console](https://console.firebase.google.com/) → **Add project** (free Spark plan).
2. In the left menu, open **Build → Realtime Database → Create Database** (pick `asia-southeast1` / Singapore for fastest sync in India).
3. Under **Rules**, paste the contents of `firebase-database-rules.json` and click **Publish**.
4. Open **Project Settings** (gear icon) → copy your **Web API Key** and your **Realtime Database URL** (e.g., `https://your-app-default-rtdb.asia-southeast1.firebasedatabase.app`).

## 3. Connect Your Phone (Admin) & Pappa's Phone (Household-Only)
1. **Your Phone (Admin):** Open **Settings → Security & Privacy** and set a **4-digit Admin PIN**. Then open **Settings → Family Access & Real-Time Sync → Connect Real-Time Sync**, paste your Firebase Database URL, Web API Key, and choose a secret **Family Sync Room ID** (e.g. `rahill_home_9482`).
2. **Invite Pappa:** Tap **Copy Pappa's Invite Code** and send it to Pappa.
3. **Pappa's Phone:** Open **Settings → Family Access & Real-Time Sync → Join via Invite Code** and paste the code.
   - Pappa's app immediately locks to **Household only** (Personal profile is never downloaded or shown).
   - Every add, edit, or delete in Household syncs immediately between both phones.
   - When you transfer ₹15,000 from Personal → Household, Pappa sees the incoming `+₹15,000` in Household without ever seeing your Personal wallet or balance.
