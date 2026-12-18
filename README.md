<div align="center">

# Anro BD Pay

**Shop smart. Pay easy.**

A fashion e-commerce app with a built-in digital wallet, plus the Agent and Admin apps that run the marketplace behind it.

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/language-Java-007396?logo=openjdk&logoColor=white)
![Backend](https://img.shields.io/badge/backend-Firebase-FFCA28?logo=firebase&logoColor=black)
![Apps](https://img.shields.io/badge/apps-3-16a34a)
![Status](https://img.shields.io/badge/status-active-16a34a)

[Download](#download) · [Features](#features) · [Architecture](#architecture) · [Data model](#data-model) · [Build](#build-from-source) · [Roadmap](#roadmap)

</div>

---

## Overview

Anro BD Pay is a three-app system on one Firebase project:

| App | Package | Audience | Purpose |
|---|---|---|---|
| **Anro BD Pay** | `com.anro.bikreta` | Customers | Browse, buy, pay with wallet, track orders |
| **Anro Agent** | `com.anro.bikreta.agent` | Sellers | Post products, wait for approval, sell through the shop |
| **Anro Admin** | `com.anro.bikreta.admin` | Operators | Orders, money, agents, offers, app updates |

Everything is built as native Android: the layout shell comes from Sketchware, and the product itself (screens, animations, logic) is hand-written Java.

| | Shop | Agent | Admin |
|---|---|---|---|
| Java files | 39 | 6 | 17 |
| Lines of Java | ~14,500 | ~1,600 | ~6,600 |

## Features

### Shop app (customers)

- **Storefront**: live greeting and balance, category row, search with sort and filter, 3-per-row product grid, and a special-offers banner.
- **Offers page**: only discounted products, biggest discount first, with the original price struck through.
- **Cart and checkout**: per-user cart, size and variant options, quantity, delivery details, saved address, and coupon codes (percent or flat, with min, max, expiry and one-time use).
- **Product pages**: gallery, ratings and reviews (one per user), recently viewed, "you may also like", and share through any app.
- **Wallet**:
  - live balance
  - add money with bKash, Nagad and international methods (amount plus transaction ID)
  - withdraw requests
  - full history for withdrawals, deposits and transfers
- **QR payments**: show *My QR* or scan another user's code and send money wallet-to-wallet. The QR encoder and decoder are written from scratch in pure Java, with no QR library, and handle rotation and perspective.
- **Order tracking**: Placed, Confirmed, Shipped, Delivered, updated live from the admin side.
- **Bonus and offer cards**: a popup opens when the admin sends a bonus. A counting amount, Claim button and coupon copy. Claiming is transactional, so it can only happen once and only before expiry.
- **In-app notifications** for orders, withdrawals and deposits, with no push service needed.
- **In-app updates**: checks the published version and offers a download, with an option to force an update.
- **Offline handling**, maintenance mode, saved login accounts and profile pictures assigned by the admin.

### Agent app (sellers)

- Sign up, pay the agent fee, wait for approval.
- Gate screen reacts live to status: unpaid, pending, active, blocked.
- Post products with multiple images, choosing from admin-defined categories only.
- Images upload straight to the shop's GitHub repository, with credentials supplied remotely by the admin.
- Track each post: pending, published or rejected.

### Admin app (operators)

- **Order desk**: confirm, ship, deliver, cancel and return. Profit is credited to the seller on delivery.
- **Money**: approve or reject deposits, add or deduct balances, full payment ledger and per-seller statements.
- **Agents**: approve fees, activate, block or delete agents, publish or reject their posts.
- **Marketing**: bonus and offer cards to one user or everyone, coupons, notices and banners.
- **Catalog**: categories with images, payment numbers, delivery charges.
- **Settings as data**: maintenance mode, minimum version, deposit rules and support contacts, all editable without shipping a new build.
- **Release tool**: upload a new APK as a GitHub release and publish the version info for in-app updates.

## Architecture

```mermaid
flowchart LR
    subgraph Android
        S[Anro BD Pay<br/>customers]
        G[Anro Agent<br/>sellers]
        A[Anro Admin<br/>operators]
    end
    subgraph Firebase
        AU[Authentication]
        DB[(Realtime Database)]
    end
    GH[(GitHub<br/>images + APK releases)]

    S --> AU
    G --> AU
    A --> AU
    S <--> DB
    G <--> DB
    A <--> DB
    G -- product images --> GH
    A -- APK release --> GH
    S -- update check --> DB
    S -. download .-> GH
```

**Design principles**

- **One database, three clients.** The apps share a single Firebase project, so an admin action (confirming an order, publishing a post, sending a bonus) appears in the user's app within a moment.
- **Config over code.** Behaviour such as maintenance mode, deposit rules and delivery charges lives under `Settings/*` and is read at runtime.
- **Transactions for money.** Balance changes use Firebase transactions, never read-modify-write. Bonus claims also flip a status flag first, so a card cannot be claimed twice.
- **No heavy dependencies.** The QR stack, avatar rendering, update flow and UI kit are in-house classes.

### Source layout (shop app)

```
data/files/java/
├── BikretaApp.java        application class
├── AppGate.java           maintenance, version gate, notices
├── HomeUi / HomeFilter    storefront and search
├── ProductUi / OrderUi    product page and checkout
├── CartUi / CouponUi      cart and promo codes
├── WalletUi / AddMoneyUi  wallet and deposits
├── QrPay / QrCode / QrDecoder / ScanActivity   QR payments
├── BonusOffer             bonus and offer popup
├── InAppNotify            live order notifications
├── UpdateChecker          in-app updates
└── Kit / AppUi            shared UI building blocks
```

## Data model

Realtime Database top-level nodes:

| Node | Holds |
|---|---|
| `User/{uid}` | profile, balance, address, avatar, ban flag |
| `Add/{id}` | shop products |
| `Order/{id}` | orders and their status |
| `Deposit/{id}` | add-money requests |
| `Request/{id}` | withdraw requests |
| `Transfer/{id}` | QR wallet-to-wallet records |
| `Bonus/{uid}/{id}` | bonus and offer cards |
| `Coupon/{id}` | promo codes |
| `Review/{product}/{uid}` | ratings and reviews |
| `Agents`, `AgentPosts` | seller accounts and their pending posts |
| `Categories` | admin-managed categories |
| `Settings/*` | app, payment and delivery configuration |
| `AppUpdate` | latest published version for in-app updates |

## Download

Get the latest builds from the project's releases or download page:

- **Anro BD Pay**: `[SHOP APK LINK]`
- **Anro Agent**: `[AGENT APK LINK]`

Requires Android `[MIN VERSION]`+. Enable *Install unknown apps* for your browser, open the file and install.

## Build from source

Each folder is a Sketchware Pro project export.

1. Install [Sketchware Pro](https://github.com/Sketchware-Pro/Sketchware-Pro) on an Android device.
2. Restore the project zip: `AnroBdPay`, `AnroAgent` and `AnroAdmin`.
3. Create a Firebase project and add the three package names listed above.
4. Enable **Authentication** (Email/Password and Google) and **Realtime Database**.
5. Put each app's `google-services.json` in its project.
6. Create `Settings/*` nodes from the Admin app's settings screens.
7. Build and sign all three apps. Releases must use the same signing key, otherwise in-app updates are refused by Android.

> Keep keystores, Firebase config and GitHub tokens out of version control.

## Roadmap

- [ ] Move balance-changing operations (deposit approval, bonus claim, transfers) into server-side Cloud Functions
- [ ] Route product image uploads through a backend instead of a client-held token
- [ ] Pagination for the product list as the catalog grows
- [ ] Push notifications for order updates
- [ ] Automated tests for the pure-Java modules (QR codec, coupon rules)
- [ ] Migrate the Sketchware shell to Gradle for CI builds

## Author

Built and maintained by **[Zahirul Islam Zohir]**.
Contact: `[jibonmahmud630@gmail.com / @zohir630]`

## License

`[Anro Bd Pay - Bikreta]`. All rights reserved unless stated otherwise.
