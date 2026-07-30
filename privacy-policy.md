# CampAssist Privacy Policy

_Last updated: 2026-07-26_

CampAssist watches campgrounds for you — on recreation.gov and at Washington
State Parks — and sends a push notification with a booking link the moment a
matching site opens. This policy explains exactly what the app stores and why.
**CampAssist collects no personal information** — no name, email, contacts,
location, advertising ID, or analytics.

## What we store

| Data | Where | Why | Retention |
|---|---|---|---|
| **APNs device token** | Backend (Supabase) | The only way to deliver a push alert to your device | Removed automatically when Apple reports the token is no longer valid (app deleted), or when you delete your watches |
| **Watch configurations** (campground ID and the booking platform's own identifiers for it, date range, optional site IDs, and whether the watch includes sites reserved for campers with disabilities) | On device (SwiftData) and backend (Supabase) | So the centralized monitor knows what to watch and can alert you. The accessibility opt-in is off by default and is a property of the watch, not a profile: it exists only so the monitor knows whether those sites may trigger an alert | Deleted when you delete the watch |
| **Anonymous account ID** | Backend (Supabase Anonymous Sign-In) | Groups your watches without any login or personal identifier | Deleted when the anonymous session is cleared |
| **Onboarding flag** | On device (`UserDefaults`) | Remembers that onboarding is done. Campground name-search uses a built-in shared key that ships with the app — you no longer supply a search key | Stays on device only; cleared on app deletion |

The backend keys everything on an **anonymous** Supabase identity — there is no
account, login, or personal identifier tying watches to a real person.

## What we do NOT do

- **No tracking.** The app declares `NSPrivacyTracking = false`; there are no
  tracking domains and no third-party analytics or advertising SDKs.
- **No third-party data sharing.** Data is exchanged only with the booking
  platforms that publish the campgrounds you watch — recreation.gov and
  `washington.goingtocamp.com` (to read public availability) — and our own
  Supabase backend (to run the watch and send the push).
- **No PII.** We never ask for or store your name, email, phone, or location.

## Notifications

Alerts are delivered through Apple Push Notification service (APNs). You can
disable notifications at any time in iOS Settings; the app remains usable, and
no alerts will be delivered while they are off.

## Data deletion

Deleting a watch removes its configuration from the device and backend.
Deleting the app removes all on-device data; the backend drops your APNs token
on the next delivery attempt (Apple reports it as invalid) and prunes watches
tied to the cleared anonymous identity.

## Required-reason API use

CampAssist accesses `UserDefaults` (Apple required-reason API category
`NSPrivacyAccessedAPICategoryUserDefaults`, reason `CA92.1`) solely to read and
write data stored by the app itself — the onboarding flag and, if present, a
locally stored RIDB search-key override. See
`CampAssist/Resources/PrivacyInfo.xcprivacy` for the machine-readable manifest.

## Contact

Questions about this policy or your data can be sent to the app maintainer via
the project repository.
