# Pesalyzer

An Android app that turns your M-Pesa transaction history into clear spending analytics, processed on your device.

> **This repository hosts downloadable builds only.**

## Download

Get **Pesalyzer Demo** from the [latest release](https://github.com/Rowalewa/pesalyzer/releases/latest). The demo runs on fictional sample data. It asks for no SMS access and no sign-in, so you can explore every screen without sharing anything.

Sample data is generated when you first open the app and covers the 180 days before that day. The screenshots below were taken on 30 November 2026.

<p>
  <img src="screenshots/01-home.jpg" width="220" alt="Home: financial health and balance gap" />
  <img src="screenshots/02-insights.jpg" width="220" alt="Insights: balance over time and recurring payments" />
  <img src="screenshots/03-report.jpg" width="220" alt="Report: summary, categories and top recipients" />
</p>

## What it does

- **Ledger from M-Pesa messages:** the full app reads M-Pesa confirmation SMS on the device and builds a clean transaction history.
- **Balance-chain reconciliation:** every message states a balance, so Pesalyzer checks that the chain adds up and flags a gap when a message is missing (deleted, never received, or from another SIM).
- **Financial Health score:** cash-flow consistency, savings rate and spend stability, plus budget adherence once a budget is set.
- **Insights:** balance over time, recurring payments, spending by category and by day of week, top recipients, and inflow by sender.
- **Worth a second look:** highlights transactions that stand out from your usual pattern.
- **Reports:** plain-language summaries for any period.
- **Categorise:** teach the app your merchants. Try it on Campus Sacco and Mama Mboga in the demo.
- **Also:** budget, CSV export and dual-SIM handling. The full app adds app lock and optional backup to your own Google Drive.

## Demo vs full app

| | Demo (this repo) | Full app |
|---|---|---|
| Data | Fictional sample data | Your own M-Pesa messages |
| SMS permission | No | Yes |
| Google sign-in and Drive backup | No | Optional |
| Availability | Download here | Not publicly distributed |

**Why isn't the full app here?** It reads SMS. Android's Play Protect blocks apps that request SMS permissions when they are downloaded from the web in some regions, so I share the demo publicly and use the full app myself.

## Install the demo (Android)

1. Download `Pesalyzer-Demo-v1.0.0.apk` on your Android phone.
2. Open it. If Android asks, allow your browser or file manager to install unknown apps.
3. Play Protect may offer to scan the app. That is routine for apps installed outside Google Play, so follow its prompts to scan or continue.
4. Optional: check the file against the checksum in the release notes.
   ```
   shasum -a 256 Pesalyzer-Demo-v1.0.0.apk
   ```

## Built with

Kotlin · Jetpack Compose · Material 3 · Room · Google Sign-In and Drive app-data folder (full app)

## About

Built by **Leslie Wanjala** · [LinkedIn](https://www.linkedin.com/in/leslie-w-2a8344226/)
