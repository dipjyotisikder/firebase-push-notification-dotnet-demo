<div align="center">

# Push Notifications for .NET

**An ASP.NET Core API that sends push notifications two ways, through Firebase Cloud Messaging directly and through Azure Notification Hubs, with users stored in Firestore and every endpoint ready to try in Swagger.**

[![Build](https://github.com/dipjyotisikder/firebase-push-notification-dotnet-demo/actions/workflows/dotnet.yml/badge.svg)](https://github.com/dipjyotisikder/firebase-push-notification-dotnet-demo/actions/workflows/dotnet.yml)
[![.NET 6](https://img.shields.io/badge/.NET-6-512BD4)](https://dotnet.microsoft.com)
[![Firebase Admin SDK](https://img.shields.io/badge/Firebase-Admin%20SDK-FFCA28)](https://firebase.google.com/docs/admin/setup)
[![Azure Notification Hubs](https://img.shields.io/badge/Azure-Notification%20Hubs-0078D4)](https://learn.microsoft.com/azure/notification-hubs/)
[![License: MIT](https://img.shields.io/badge/license-MIT-0f766e)](LICENSE.md)

[Features](#features) · [Quick start](#quick-start) · [Endpoints](#endpoints) · [Project structure](#project-structure) · [Contributing](CONTRIBUTING.md) · [Changelog](CHANGELOG.md)

</div>

---

## Why this project

Push notifications in .NET usually start with a choice: talk to Firebase Cloud Messaging yourself, or put Azure Notification Hubs in front of it. This project does both side by side in one small API, so you can compare them, copy the one you need, and see how device registration, tags and token cleanup work in each.

Use it as a starter: click **Use this template** to get your own copy.

## Features

- **FCM direct.** Send to a device token with the Firebase Admin SDK, and get back which tokens failed.
- **Azure Notification Hubs.** Register and remove device installations, then send to devices by tag. FCM is wired up; APNs and WNS are ready to switch on in `AzurePushNotificationService`.
- **Firestore users.** A generic `IFirebaseRepository<T>` plus a `UserRepository` for create, read and delete.
- **Reusable library.** The Notification Hubs client lives in `PN.Library`, separate from the API, so you can lift it into your own app.
- **Swagger UI** for every endpoint.
- **StyleCop analyzers** keep the code consistent.

## Quick start

You need:

- the [.NET 6 SDK](https://dotnet.microsoft.com/download) or later,
- a Firebase project with a **service account key** (Firebase console → Project settings → Service accounts → Generate new private key),
- for the Azure endpoints, a **Notification Hub** with FCM configured, and its connection string.

```bash
git clone https://github.com/dipjyotisikder/firebase-push-notification-dotnet-demo.git
cd firebase-push-notification-dotnet-demo/PN
```

Keep the keys out of source control with user secrets. Copy each value from your service account JSON:

```bash
dotnet user-secrets set "GoogleCredential:Type" "service_account"
dotnet user-secrets set "GoogleCredential:ProjectId" "<project_id>"
dotnet user-secrets set "GoogleCredential:PrivateKeyId" "<private_key_id>"
dotnet user-secrets set "GoogleCredential:PrivateKey" "<private_key>"
dotnet user-secrets set "GoogleCredential:ClientEmail" "<client_email>"
dotnet user-secrets set "GoogleCredential:ClientId" "<client_id>"
dotnet user-secrets set "GoogleCredential:TokenUri" "https://oauth2.googleapis.com/token"

dotnet user-secrets set "NotificationHubOptions:Name" "<hub name>"
dotnet user-secrets set "NotificationHubOptions:ConnectionString" "<DefaultFullSharedAccessSignature connection string>"
```

Then run it. Swagger opens at https://localhost:7001/swagger:

```bash
dotnet run
```

The app reads the Firebase credentials at startup, so it stops with an error until they are set.

## Endpoints

### Firebase Cloud Messaging

| Method | Route | Body |
|---|---|---|
| `POST` | `/api/FirebaseNotifications/sendNotification` | `{ "fcmToken": "...", "title": "Hello", "body": "From .NET" }` |

### Azure Notification Hubs

| Method | Route | Body |
|---|---|---|
| `PUT` | `/api/AzureNotifications/deviceInstallations` | `{ "installationId": "...", "platform": "fcm", "pushChannel": "<FCM token>", "tags": ["news"] }` |
| `DELETE` | `/api/AzureNotifications/deviceInstallations/{installationId}` | |
| `POST` | `/api/AzureNotifications/sendNotification` | `{ "title": "Hello", "body": "From .NET", "tags": ["news"] }` |

### Firestore users

| Method | Route | Body |
|---|---|---|
| `GET` | `/api/Firestore/all` | |
| `GET` | `/api/Firestore/{id}` | |
| `POST` | `/api/Firestore/create` | `{ "firstName": "Ada", "lastName": "Lovelace", "email": "ada@example.com" }` |
| `DELETE` | `/api/Firestore/delete/{id}` | |

## Project structure

```text
PN.sln
├── PN/                         ASP.NET Core API
│   ├── Controllers/            FirebaseNotifications, AzureNotifications, Firestore
│   ├── Repositories/           IFirebaseRepository<T>, UserRepository
│   ├── Entities/ Models/       Firestore entities and request models
│   └── Program.cs              Firebase app, Firestore client, Notification Hubs, Swagger
└── PN.Library/                 reusable Notification Hubs client
    ├── Services/               IAzurePushNotificationService
    └── Models/                 installation, notification and hub option models
```

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE.md) © Dipjyoti Sikder
