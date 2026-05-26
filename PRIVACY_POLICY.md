# Privacy Policy for Supa Dashboard

**Last updated: May 26, 2026**

## Overview

Supa Dashboard ("the App") is a mobile application for managing Supabase projects. This Privacy Policy describes how we handle your information.

## Data We Collect

**We do not collect any personal data.** The App operates entirely on your device.

### What is stored locally on your device:

- **Supabase Personal Access Tokens (PATs)**: Your tokens are stored using the device's secure AsyncStorage. They never leave your device and are never transmitted to our servers (we have none).
- **App preferences**: Language settings and onboarding state are stored locally.
- **Query history**: SQL queries you execute are stored locally for your convenience.

### What we do NOT collect:

- We do not have any servers or backends.
- We do not collect usage analytics.
- We do not use tracking pixels, cookies, or advertising SDKs.
- We do not transmit any data to third parties.
- We do not store any data remotely.

## How Your Data Is Used

Your Supabase Personal Access Token is used **solely** to make API calls directly from your device to Supabase's official API (`api.supabase.com`). This is functionally equivalent to using the Supabase dashboard in a browser — your token is sent directly to Supabase, not through any intermediary.

## Third-Party Services

The App communicates directly with:

- **Supabase** (`api.supabase.com`): To list your projects, query databases, and manage storage. This communication is governed by [Supabase's Privacy Policy](https://supabase.com/privacy).

No other third-party services receive your data.

## Security

- Your tokens are stored using AsyncStorage on your device.
- All communication with Supabase uses HTTPS (TLS encryption).
- We recommend using a Supabase Personal Access Token with the minimum required permissions.
- You can delete all stored data at any time via **Settings → Clear All Data**.

## Your Rights

Since we store no data on our end, there is no personal data for us to provide, correct, or delete. To remove all locally stored data, use **Settings → Clear All Data** in the App, which will remove all tokens and preferences from your device.

## Children's Privacy

The App is intended for software developers and is not directed at children under 13. We do not knowingly collect data from children.

## Changes to This Policy

We may update this policy. Any changes will be reflected in the "Last updated" date above. We will not make this policy more permissive without notifying users.

## Contact

If you have questions about this Privacy Policy, please open an issue on our [GitHub repository](https://github.com/slymnaltunakar/app-privacy).
