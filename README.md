<h1 align="center">ChoiceX — Admin Application</h1>

<p align="center">
  <img src="assets/images/new_One-removebg-preview.png" width="180" alt="ChoiceX Logo">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-active-brightgreen">
  <img src="https://img.shields.io/badge/platform-Web%20Only-blue">
  <img src="https://img.shields.io/badge/language-Dart-0175C2">
  <img src="https://img.shields.io/badge/backend-Firebase-FFCA28">
  <img src="https://img.shields.io/badge/license-private-lightgrey">
</p>

A Flutter web application for the admin side of the ChoiceX electronics e-commerce platform — featuring secure authentication, a platform-wide overview dashboard, seller and user management, order oversight, return and refund handling, and promotions management (brands, categories, and coupons).

## Overview

ChoiceX Admin is the control-center counterpart to the ChoiceX user and seller applications. It is built with Flutter Web and backed by Firebase, sharing the same underlying data model as the customer and seller apps.

This repository contains the admin (platform) application — the console used to oversee the entire marketplace: monitor sellers, users, orders, and revenue; manage returns and refunds; and control promotional content such as brands, categories, and coupons. It does not include any customer-facing shopping or seller-facing catalog/order-fulfillment functionality — those live in their respective apps.

Like the ChoiceX Seller app, this admin console is a web-only Flutter application (not built for mobile/desktop targets).

Admins authenticate securely, land on a dashboard summarizing total sellers, total users, revenue, and orders, and from there manage sellers, users, orders, returns/refunds, and promotions (brand, categories, coupon).

See the platform. Govern the marketplace. Empower buyers and sellers alike.

## The Admin Experience

```
Secure Authentication
        ↓
   Admin Dashboard
   (Total Sellers + Total Users + Revenue + Orders Overview)
        ↓
   ┌─────────┬─────────┬──────────┬──────────────┬─────────────┐
   ↓         ↓         ↓          ↓              ↓
Seller     User      Order     Return &      Promotions
Management Management Oversight Refund        (Brand,
                                 Handling      Categories,
                                               Coupon)
```

Firebase keeps seller, user, order, return/refund, and promotions data in sync in real time with the customer and seller apps.

## Product Capabilities

| Area | What ChoiceX Admin provides |
|---|---|
| Authentication | Secure email/password sign-in for admins |
| Dashboard | Total sellers, total users, revenue, and orders at a glance (charts via `fl_chart`) |
| Seller management | View and manage sellers on the platform |
| User management | View and manage buyers/users on the platform |
| Orders | Platform-wide view of orders |
| Returns & Refunds | Review return requests and process refunds |
| Promotions | Manage brands, categories, and coupons |

## Architecture

ChoiceX Admin follows a layered Flutter structure that separates configuration, core utilities, data access, application state, and UI — mirroring the architectural approach of the ChoiceX user and seller apps.

```
Flutter Web App (Dart)
  ├── config              App configuration
  ├── core                App-wide constants, utilities, shared widgets
  ├── model               Data models
  ├── screen
  │   ├── admin_access    Admin sign-in
  │   ├── brand           Brand management
  │   ├── categories      Category management
  │   ├── common          Shared screen-level widgets
  │   ├── coupon          Coupon management
  │   ├── dashboard       Platform overview (sellers, users, revenue, orders)
  │   ├── orders          Order oversight
  │   ├── seller          Seller management
  │   ├── user            User management
  │   └── welcome_screen  Landing/entry screen
  ├── services            Business/platform services
  ├── state
  │   ├── db              Data/repository access layer
  │   └── provider        App state management (Provider)
  ├── firebase_options.dart
  └── main.dart
                  │
                  ▼
      Firebase (Auth, Firestore)
```

### Data Layer

Data access is centralized behind the `state/db` layer so screens never talk to Firebase directly, consistent with the pattern used in the ChoiceX user and seller apps.

### Screens

Each admin-facing feature is isolated under its own folder in `screen/`:

```
screen/
├── admin_access/    Admin sign-in
├── brand/           Brand management (promotions)
├── categories/      Category management (promotions)
├── common/          Shared screen-level widgets
├── coupon/          Coupon management (promotions)
├── dashboard/        Platform overview
├── orders/          Order oversight
├── seller/          Seller management
├── user/            User management
└── welcome_screen/  Landing/entry screen
```

### Architectural Principles

- Configuration, core utilities, and theming are isolated from feature screens.
- All Firebase access is routed through the `state/db` layer — screens consume this layer, not the SDKs directly.
- State is managed with `provider` for shared/app-level state.
- Reusable UI (buttons, dialogs, loaders, form fields) lives in `core` and is shared across every screen.
- Each admin workflow — dashboard, seller management, user management, orders, returns/refunds, promotions — is its own screen module rather than a single monolithic flow.

## Technology Stack

| Technology | Purpose |
|---|---|
| Flutter (Web) | Web application development |
| Dart | Application programming language |
| Firebase Core / Auth | App initialization and secure admin authentication |
| Cloud Firestore | Seller, user, order, return/refund, and promotions data |
| provider | Shared/app-level state management |
| fl_chart | Revenue and order analytics charts on the dashboard |
| file_picker | File/image selection (e.g. brand/category assets) |
| google_fonts | Custom typography |
| shared_preferences | Local key-value storage |
| intl | Date/number formatting |
| cupertino_icons | iOS-style icon set |

## Getting Started

### Prerequisites

- Flutter SDK (with web support enabled)
- Dart SDK
- Chrome or another supported browser for `flutter run -d chrome`
- Android Studio or VS Code
- A configured Firebase project (`firebase_options.dart`)

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to the project
cd choice_x_admin

# Install dependencies
flutter pub get

# Run the application on web
flutter run -d chrome
```

### Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter

  # The following adds the Cupertino Icons font to your application.
  # Use with the CupertinoIcons class for iOS style icons.
  cupertino_icons: ^1.0.8
  provider: ^6.1.5+1
  google_fonts: ^6.1.0
  firebase_core: ^4.6.0
  cloud_firestore: ^6.0.3
  file_picker: ^10.3.3
  intl: ^0.20.2
  fl_chart: ^1.1.1
  firebase_auth: ^6.3.0
  shared_preferences: ^2.5.5
```

### Demo Access

For testing/development purposes, use the following admin credentials to sign in:

| Field | Value |
|---|---|
| Email | `admin@gmail.com` |
| Password | `123456789` |

### Useful Commands

| Command | Purpose |
|---|---|
| `flutter pub get` | Install project dependencies |
| `flutter run -d chrome` | Run the app in a browser |
| `flutter build web` | Build a release web bundle |
| `flutter analyze` | Static analysis and lint checks |
| `flutter test` | Run automated tests |

## Project Status

ChoiceX (Admin Application) is an actively developed Flutter web application covering the full admin workflow: authentication, platform-wide dashboard, seller management, user management, order oversight, return and refund handling, and promotions management (brand, categories, coupon).

This is a private repository. All rights are reserved.