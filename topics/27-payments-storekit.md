# Payments & Subscriptions (StoreKit)

[⬅ Back to index](../README.md)

Covers: when In-App Purchase is required, product types, external purchase rules (US court ruling, EU and other regions), the StoreKit 2 purchase flow, JWS verification, transaction updates and finishing, entitlements, restore, Ask to Buy, Family Sharing, StoreKit views, subscription groups and upgrades, offers, billing retry and grace period, price increases, refunds, App Store Server API and Server Notifications V2, account linking, cross-platform entitlements, testing, and senior design and debugging scenarios.

---

## Policy & Product Types

### 1. When must an app use In-App Purchase, and when can it use Apple Pay or its own payment gateway?

<details>
<summary>Answer</summary>

**In short:** The rule follows **what is being sold, and where it is consumed**. Digital content or features used inside the app (premium features, subscriptions, game currency, levels, ad-free mode) must be sold with **In-App Purchase** (App Review Guideline 3.1.1). Physical goods and real-world services consumed outside the app (a taxi ride, groceries, a hotel room, a concert ticket) **must not** use In-App Purchase; you use **Apple Pay** or a normal card/payment gateway (Guideline 3.1.3(e)). There are a few named exceptions, and region-specific rules for links to outside purchases, which change over time.

#### The decision table

| What the user buys | Payment method | Guideline |
|---|---|---|
| Unlocking features, subscriptions, coins, levels, premium content | In-App Purchase | 3.1.1 |
| Digital gift cards or vouchers redeemable for digital content | In-App Purchase | 3.1.1 |
| Physical goods, or services used outside the app (food delivery, rides, travel, physical gift cards) | Apple Pay or other payment methods, **not** IAP | 3.1.3(e) |
| Real-time one-to-one services between two people (tutoring, a medical consultation, a personal trainer session) | May use other payment methods | 3.1.3(d) |
| One-to-few or one-to-many live services (a live group class) | In-App Purchase | 3.1.3(d) |
| "Reader" apps (magazines, books, music, video) showing content bought elsewhere | No purchase required in app; optional link entitlement for account management | 3.1.3(a) |
| Content bought on another platform or your website | Can be unlocked in the app, provided it is **also** available as IAP in the app | 3.1.3(b) |
| Ad campaign management apps (buying ads shown elsewhere) | May use other methods; buying "boosts" shown in the same app still needs IAP | 3.1.3(g) |

#### What "your own mechanism" means

Guideline 3.1.1 also forbids unlocking digital features with license keys, QR codes, AR markers or crypto. A common rejection is a "Pro" unlock that checks a promo code against your own server: that must be an **offer code** configured in App Store Connect instead.

#### Physical goods: Apple Pay vs card entry

```swift
import PassKit

func makePaymentRequest(total: Decimal) -> PKPaymentRequest {
    let request = PKPaymentRequest()
    request.merchantIdentifier = "merchant.com.example.grocer"   // from your Apple Pay merchant ID
    request.supportedNetworks = [.visa, .masterCard, .amex]
    request.merchantCapabilities = .threeDSecure
    request.countryCode = "US"
    request.currencyCode = "USD"
    request.paymentSummaryItems = [
        PKPaymentSummaryItem(label: "Example Grocer", amount: NSDecimalNumber(decimal: total))
    ]
    return request
}
// The encrypted payment token goes to your payment processor via your backend,
// never processed on the device alone.
```

With Apple Pay you still need a **payment processor** (the token is decrypted and charged by your provider). Apple takes no commission on Apple Pay for physical goods, which is why commerce apps use it.

#### Why interviewers ask this

Getting this wrong is expensive either way: selling digital goods through a gateway gets the app rejected, and selling physical goods through IAP is not allowed and would cost a commission on low-margin sales.

**Pitfalls**
- Treating "it's a service" as enough. A recorded video course is digital content; a live one-to-one lesson is a person-to-person service.
- Forgetting the 3.1.3(b) condition: you can honour web purchases in the app, but the same item must be purchasable as IAP too.
- Building flows around a regional exception (such as US external links) without a fallback for other storefronts.

**Likely follow-ups**
- *Can an app sell both?* Yes. A food app can sell meals with Apple Pay and a delivery-pass subscription that unlocks in-app perks, which needs careful review against 3.1.1.
- *Who decides the storefront?* The user's App Store storefront (`Storefront.current`), not the device's location or language.

</details>

### 2. What are the in-app purchase product types and how do you choose between them?

<details>
<summary>Answer</summary>

**In short:** There are four types. **Consumables** are used up and can be bought again (coins, extra lives, credits). **Non-consumables** are bought once and owned forever (remove ads, a filter pack). **Auto-renewable subscriptions** renew automatically until cancelled and come with groups, offers, billing retry and server notifications. **Non-renewing subscriptions** give access for a fixed period with no renewal, and your app or server must track their expiry. Choose based on whether the value is one-off, permanent or ongoing.

#### Comparison

| | Consumable | Non-consumable | Auto-renewable | Non-renewing |
|---|---|---|---|---|
| Can buy again | Yes, many times | No, once | Renews automatically | Yes, manually |
| Restorable / synced across devices | No (you must store balances yourself) | Yes | Yes | Yes (transaction history), but expiry is your job |
| In `Transaction.currentEntitlements` | No | Yes | Yes (while subscribed or in grace period) | Latest transaction appears |
| Family Sharing | No | Optional | Optional | No |
| Offers (intro, promo, win-back) | Offer codes only | Offer codes only | All offer types | Offer codes only |
| Typical use | Game currency, AI credits, a single report | Pro unlock, level packs | Streaming, SaaS, cloud storage | A season pass, a course with fixed access |

#### Checking the type in code

```swift
func describe(_ product: Product) -> String {
    switch product.type {
    case .consumable:          return "\(product.displayName) – one-off"
    case .nonConsumable:       return "\(product.displayName) – yours forever"
    case .autoRenewable:
        let period = product.subscription?.subscriptionPeriod
        return "\(product.displayName) – renews every \(period.map(String.init(describing:)) ?? "period")"
    case .nonRenewable:        return "\(product.displayName) – fixed-term access"
    default:                   return product.displayName
    }
}
```

#### Practical rules of thumb

- **Consumables need a ledger.** Apple does not keep a balance for you. Credit the user's balance on your server (or in local storage for offline-only apps) when you process the transaction, and only then call `finish()`. If you lose the balance, the user loses what they paid for.
- **Prefer auto-renewable over non-renewing** for ongoing access. Non-renewing subscriptions get no grace period, no renewal notifications and no upgrade paths; you compute expiry from purchase date yourself and must make it available on all the user's devices (usually via your account system).
- **Non-consumable vs subscription** is a product decision. A one-time unlock is simpler for users; a subscription needs to deliver ongoing value (Guideline 3.1.2(a) requires ongoing value and a minimum period of seven days).
- **Changing models**: if you move from a paid unlock to a subscription, existing buyers must keep what they paid for (3.1.2(a)). Use `AppTransaction` (original app version or the non-consumable transaction) to grandfather them.

**Pitfalls**
- Modelling AI credits as a non-consumable "pack" so they restore, then letting users get free credits on every reinstall.
- Expecting consumables to show up in `currentEntitlements`; they don't. Use `Transaction.unfinished` or your own records.
- Choosing non-renewing subscriptions to avoid "subscription complexity", then rebuilding renewal reminders by hand.

**Likely follow-ups**
- *How do you grandfather paid-app users after going free with subscriptions?* Read `AppTransaction.shared`, check `originalAppVersion` (or the original purchase date), and grant the legacy entitlement.
- *Can consumables be refunded?* Yes; you get a refund notification and should claw back the unused balance where your terms allow.

</details>

### 3. How do external purchase links work now: the US court ruling, the EU and other regions?

<details>
<summary>Answer</summary>

**In short:** It depends on the **storefront**. In the **United States** storefront, after a court ruling in Epic Games v. Apple, apps may include buttons, links and other calls to action that send users to buy digital goods on the web, without a special entitlement (App Review Guidelines 3.1.1, 3.1.1(a), 3.1.3 and 3.1.3(a), updated 1 May 2025). In the **EU and several other regions**, apps use Apple's **StoreKit External Purchase** entitlements and APIs, which show a system notice and report transactions to Apple with tokens. Everywhere else, apps may not steer users to other purchase methods. The legal situation is still moving, so always check the current guidelines before you design a flow.

#### US timeline (as of late 2026)

| Date | Event |
|---|---|
| Sept 2021 | District court injunction requires Apple to allow apps to link users to other ways of paying |
| Jan 2024 | Apple's compliance plan: a link-out entitlement with a commission on linked purchases and restrictions on how links look |
| 30 Apr 2025 | The district court finds Apple in civil contempt of the 2021 injunction and orders it to stop restricting buttons and links and to stop charging a commission on purchases made through them |
| 1 May 2025 | Apple updates the guidelines for the US storefront: no entitlement needed for buttons, external links or calls to action |
| Dec 2025 | The Ninth Circuit upholds the contempt finding but sends back the part that banned **any** commission on linked purchases, so the district court must reconsider what Apple may charge |
| June 2026 | The US Supreme Court agrees to hear Apple's appeal on one question (No. 25-1311); oral argument is scheduled for January 2027 and no decision has been made yet |

What developers should take from this: in the US storefront you can link to web checkout today, but **whether and how much Apple may charge on those purchases is still being decided**. Build the flow so the commercial terms can change without a rewrite.

#### Other regions use StoreKit External Purchase APIs

| Region | What is available |
|---|---|
| EU / EEA | External purchase link entitlements (single or multiple links, or a custom link flow), alternative payment providers, a music-streaming entitlement |
| South Korea | Alternative in-app payment providers |
| Netherlands | Dating apps: external link or alternative payment |
| Japan, Brazil | Custom purchase link APIs (Japan from iOS 26.2, Brazil from iOS 26.5) |
| Russia | External purchase link |

```swift
import StoreKit

// EU-style single external link (requires the entitlement and the
// SKExternalPurchaseLink Info.plist key for each permitted country)
@MainActor
func openWebCheckout() async {
    guard await ExternalPurchaseLink.canOpen else {
        showInAppPurchaseOptions()   // not eligible in this storefront: use IAP
        return
    }
    do {
        try await ExternalPurchaseLink.open()   // system notice, then your URL with a token appended
    } catch {
        showInAppPurchaseOptions()
    }
}
```

The external purchase token appended to your URL (or returned by the notice API) must be recorded on your server and reported to Apple with the **External Purchase Server API**, because commissions in those regions are based on those reports.

#### Designing a storefront-aware paywall

```swift
func purchaseOptions() async -> [PurchaseOption] {
    guard let storefront = await Storefront.current else { return [.inAppPurchase] }
    switch storefront.countryCode {               // ISO 3166-1 alpha-3, e.g. "USA"
    case "USA":
        return [.inAppPurchase, .webCheckoutLink]  // plain link allowed in the US storefront
    default:
        return await ExternalPurchaseLink.canOpen ? [.inAppPurchase, .externalLinkEntitlement]
                                                  : [.inAppPurchase]
    }
}
```

Keep the decision on the **server** (a remote config keyed by storefront), so a court ruling or a guideline change is a config change, not an App Store release.

**Pitfalls**
- Using the device region or IP address instead of the App Store storefront.
- Hard-coding "US means link out" in the binary.
- Forgetting that web purchases still need to unlock the app: your backend must grant the same entitlement as an IAP (see question 16).
- Showing a link in the EU without the entitlement, which is a rejection.
- Treating this as settled. For the wider list of policy changes, see [What's New Q13](21-whats-new-trending.md).

**Likely follow-ups**
- *Should you remove IAP in the US now?* Usually not. IAP converts better for many apps (one tap, trusted, Apple handles refunds and family sharing); test both.
- *Do you still need IAP alongside the link?* In the regions with entitlements, the app generally keeps offering IAP as well; check the entitlement's terms.

</details>

---

## StoreKit 2 on the Device

### 4. Walk through a StoreKit 2 purchase in detail. What can `purchase(options:)` return, and how do you handle each case?

<details>
<summary>Answer</summary>

**In short:** Load the `Product`, then start the purchase with the API that matches your UI layer (`PurchaseAction` in SwiftUI, `purchase(confirmIn:options:)` in UIKit), passing options such as an **`appAccountToken`** that ties the purchase to your user. The result is `.success(VerificationResult<Transaction>)`, `.userCancelled` or `.pending`; the call can also **throw**. On success: verify, deliver the content (ideally recorded on your server), then `finish()`. Pending means the purchase may complete later and arrive through `Transaction.updates`, so the UI must not treat it as a failure.

For the basic `Store` class (loading products, a simple `buy`, the listener), see [Build & Release Q16](19-xcode-build-release.md); this answer covers the details interviewers probe next.

#### Choosing the purchase API

| UI | API | Why |
|---|---|---|
| SwiftUI | `@Environment(\.purchase) private var purchase` then `try await purchase(product, options:)` | The system finds the right scene to show the confirmation sheet (important for multi-window iPad and visionOS) |
| UIKit | `product.purchase(confirmIn: scene, options:)` | You pass the `UIWindowScene` explicitly |
| watchOS | `product.purchase(options:)` | No scene concept |
| StoreKit views | Nothing to call | `ProductView`, `StoreView`, `SubscriptionStoreView` run the purchase themselves |

#### A purchase service that handles every outcome

```swift
import StoreKit

enum PurchaseOutcome: Equatable {
    case purchased(productID: String)
    case pending            // Ask to Buy, Strong Customer Authentication, etc.
    case cancelled
    case failed(String)
}

@MainActor
final class PurchaseService {
    private let entitlements: EntitlementStore      // your source of truth for unlocks
    private let backend: PurchasesAPI               // records the transaction server-side

    init(entitlements: EntitlementStore, backend: PurchasesAPI) {
        self.entitlements = entitlements
        self.backend = backend
    }

    func buy(_ product: Product, userToken: UUID, in scene: UIWindowScene) async -> PurchaseOutcome {
        do {
            let result = try await product.purchase(
                confirmIn: scene,
                options: [.appAccountToken(userToken)]   // comes back in transaction.appAccountToken
            )
            switch result {
            case .success(let verification):
                guard case .verified(let transaction) = verification else {
                    return .failed("Purchase could not be verified")
                }
                try await backend.record(jws: verification.jwsRepresentation)  // server verifies again
                await entitlements.refresh()
                await transaction.finish()            // only after the content is delivered
                return .purchased(productID: transaction.productID)
            case .pending:
                return .pending                       // show "waiting for approval", not an error
            case .userCancelled:
                return .cancelled                     // silent: no alert
            @unknown default:
                return .failed("Unknown purchase result")
            }
        } catch let error as Product.PurchaseError {
            return .failed(error.localizedDescription) // e.g. invalid offer, product unavailable
        } catch let error as StoreKitError {
            return .failed(error.localizedDescription) // network, system, not entitled
        } catch {
            return .failed(error.localizedDescription) // your backend call failed
        }
    }
}
```

Note the order: if `backend.record` throws, the transaction is **not** finished, so StoreKit will deliver it again through `Transaction.updates` on next launch and you can retry. That is what makes delivery reliable.

#### The `appAccountToken`

- It is a **UUID** you choose, stored in the signed transaction and echoed back in server notifications.
- Generate one per user account and store it on your server (not a raw user ID or email; it should not reveal personal data).
- It lets the backend map an App Store transaction to *your* account even when the notification arrives before the app calls you.
- For purchases made outside the app (for example an offer code redeemed in the App Store), the server can set or update it later with the App Store Server API's **Set App Account Token** endpoint.

#### Other useful purchase options

| Option | Use |
|---|---|
| `.quantity(n)` | Buy several consumables at once |
| `.promotionalOffer(...)` | Apply a server-signed promotional offer (question 11) |
| `.winBackOffer(offer)` | Apply a win-back offer |
| `.onStorefrontChange(shouldContinuePurchase:)` | Decide whether to continue if the user's storefront changes mid-purchase (prices and currency differ) |
| `.simulatesAskToBuyInSandbox(true)` | Test Ask to Buy in sandbox |

**Pitfalls**
- Showing an error alert on `.userCancelled` or `.pending`.
- Finishing the transaction before your server has recorded it.
- Disabling the buy button permanently after `.pending`; the user may be approved hours later.
- Calling `purchase` from a background context without a scene on iPad, so the sheet appears on the wrong window.

**Likely follow-ups**
- *What if the app is killed right after payment?* The transaction stays unfinished and is delivered through `Transaction.updates` at next launch.
- *Is `appAccountToken` verified by Apple?* No, it is just stored. Your server must check that the token belongs to the user who sends the transaction.

</details>

### 5. How does StoreKit 2 verify transactions? What is a JWS, and when should you verify it yourself?

<details>
<summary>Answer</summary>

**In short:** Every StoreKit 2 transaction, renewal info and app transaction is a **JWS** (JSON Web Signature) signed by the App Store with an ECDSA (P-256) key, with Apple's certificate chain in the header. StoreKit checks the signature for you and wraps the value in `VerificationResult`: `.verified(value)` or `.unverified(value, error)`. For low-value, offline features, trusting `.verified` on the device is often enough. For anything valuable (server-side content, consumable balances, accounts shared across platforms) send `jwsRepresentation` to your **server** and verify it there with Apple's **App Store Server Library**.

#### What a JWS looks like

```
<header>.<payload>.<signature>          // each part base64url-encoded
header:  { "alg": "ES256", "x5c": [leaf, intermediate, root] }
payload: { "transactionId": "2000000123456789", "originalTransactionId": "...",
           "productId": "pro.yearly", "purchaseDate": 1767000000000,
           "expiresDate": 1798536000000, "appAccountToken": "6F9619FF-...",
           "environment": "Production", "bundleId": "com.example.app", ... }
```

Verification means: the certificate chain leads to **Apple's root CA**, the leaf certificate is Apple's, the signature over `header.payload` is valid, and the `bundleId` and `environment` match your app.

#### On the device

```swift
func handle(_ result: VerificationResult<Transaction>) async {
    switch result {
    case .verified(let transaction):
        await grant(transaction)
        await transaction.finish()
    case .unverified(let transaction, let error):
        // Signature or device check failed: could be tampering, a jailbroken
        // device or a corrupted cache. Do not unlock; log for investigation.
        logger.error("Unverified \(transaction.productID): \(error.localizedDescription)")
    }
}
```

`VerificationResult` also gives you `jwsRepresentation` (to send to your server), `signedDate`, and `deviceVerification` / `deviceVerificationNonce`, which let you check that the transaction was issued to **this device** (compare with `AppStore.deviceVerificationID`), so a copied JWS from another device can be spotted.

#### On the server

Apple's App Store Server Library (Swift, Java, Python, Node) provides `verifyAndDecodeTransaction`, `verifyAndDecodeRenewalInfo` and `verifyAndDecodeAppTransaction`. The same JWS format is used by StoreKit, the App Store Server API and Server Notifications V2, so one verification path covers all three.

```swift
// Server-side Swift (Vapor or similar), using app-store-server-library-swift
let verifier = try SignedDataVerifier(
    rootCertificates: [appleRootCAG3],     // downloaded from Apple PKI, bundled with the server
    bundleId: "com.example.app",
    appAppleId: 1234567890,                // required for production
    environment: .production,
    enableOnlineChecks: true
)
let result = await verifier.verifyAndDecodeTransaction(signedTransaction: jws)
switch result {
case .valid(let payload):
    try await ledger.recordIfNew(transactionId: payload.transactionId!, payload: payload)
case .invalid(let error):
    throw PurchaseError.invalidSignature(error)
}
```

#### Device vs server verification

| | Device (`VerificationResult`) | Server (Server Library) |
|---|---|---|
| Works offline | Yes | No |
| Can be bypassed on a compromised device | Yes, in principle | No |
| Needed for server-side content or cross-platform access | Not enough | Yes |
| Extra checks | Device verification ID | Bundle ID, environment, your own account mapping, replay detection |

**Pitfalls**
- Decoding the JWS payload on the server **without** verifying the signature (anyone can base64-encode JSON).
- Mixing price units: the JWS payload's `price` is in **milliunits** of the currency, while StoreKit's `Transaction.price` is in normal units.
- Accepting sandbox transactions in production; check `environment`.
- Treating `.unverified` as a reason to revoke something already granted by your server.

**Likely follow-ups**
- *Is the old app receipt still used?* Only by the original StoreKit API. StoreKit 2 apps don't need it, and the server-side `verifyReceipt` endpoint is deprecated (question 15).
- *Why ES256 and certificates in the header?* So anyone can verify with Apple's public root certificate, with no shared secret.

</details>

### 6. Why must you listen to `Transaction.updates` from launch, and what does `finish()` actually do?

<details>
<summary>Answer</summary>

**In short:** Many transactions don't come back from your `purchase()` call: **Ask to Buy** approvals, **interrupted purchases** (the user had to accept new terms or fix a card), **offer code** redemptions and purchases in the App Store, **renewals**, **refunds**, and purchases on the user's **other devices**. They arrive on `Transaction.updates`, and any **unfinished** transactions are delivered there **once, right after launch**, so the listener must start immediately or you miss them. `finish()` tells the App Store you have **delivered** the content; until you call it, the transaction keeps coming back.

#### Start the listener at app launch

```swift
@main
struct ExampleApp: App {
    @State private var store = StoreModel()   // owns the listener task for the app's lifetime

    var body: some Scene {
        WindowGroup { RootView().environment(store) }
    }
}

@MainActor @Observable
final class StoreModel {
    private(set) var unlockedProductIDs: Set<String> = []
    private var updatesTask: Task<Void, Never>?

    init() {
        updatesTask = Task(priority: .background) { [weak self] in
            for await result in Transaction.updates {
                await self?.process(result)
            }
        }
    }

    private func process(_ result: VerificationResult<Transaction>) async {
        guard case .verified(let transaction) = result else { return }
        if transaction.revocationDate != nil {
            unlockedProductIDs.remove(transaction.productID)       // refunded or family access removed
        } else if let expiry = transaction.expirationDate, expiry < .now {
            unlockedProductIDs.remove(transaction.productID)       // expired renewal update
        } else if !transaction.isUpgraded {
            unlockedProductIDs.insert(transaction.productID)       // ignore the lower plan after an upgrade
        }
        await transaction.finish()
    }
}
```

This extends the basic listener (see [Build & Release Q16](19-xcode-build-release.md)) with revocation, expiry and upgrade handling. Creating the store in a view's `.task` is too late if that view isn't shown at launch (for example behind onboarding).

#### What `finish()` means for each type

| Type | When to finish | What happens if you never finish |
|---|---|---|
| Consumable | After crediting the balance (on your server if you have one) | It is redelivered on every launch; the user may get credits again if your code isn't idempotent |
| Non-consumable / subscription | After unlocking | It keeps appearing in `Transaction.unfinished` and `updates`; entitlement still works, but your processing runs repeatedly |
| Content delivered by your server | After the server confirms | The server can also finish it with the App Store Server API's **Finish Transaction** endpoint |

Finishing does not affect entitlement: a finished non-consumable is still in `currentEntitlements`. Finishing only says "delivered".

#### `updates` vs `unfinished` vs `all`

| Sequence | Emits |
|---|---|
| `Transaction.updates` | New and changed transactions while the app runs, plus unfinished ones once at launch |
| `Transaction.unfinished` | All unfinished transactions, any time you ask |
| `Transaction.all` | The full history; finished consumables are left out unless refunded, or unless you set the `SKIncludeConsumableInAppPurchaseHistory` Info.plist key to `true` |
| `Transaction.currentEntitlements` | What the user is entitled to now (question 7) |

**Pitfalls**
- Starting the listener late or in a screen that may not appear.
- Forgetting `finish()` for consumables, which is the most common cause of "double coins".
- Using `updates` as the only source of truth; after a reinstall, read `currentEntitlements`.
- Doing heavy work on the main actor inside the loop; hand off to a background service.

**Likely follow-ups**
- *Does the purchasing device also get the transaction on `updates`?* No, for a successful in-app purchase on the same device it comes back in `PurchaseResult.success`; `updates` covers everything else.
- *What about a transaction you can't process yet (server down)?* Leave it unfinished and retry; on next launch it is delivered again.

</details>

### 7. How do you decide what the user is entitled to on the device?

<details>
<summary>Answer</summary>

**In short:** Use **`Transaction.currentEntitlements`** for "what does this Apple account own now": it returns the latest transaction for each non-consumable, each auto-renewable subscription that is **subscribed or in its billing grace period**, and each non-renewing subscription, and it excludes refunded and revoked items and consumables. For subscription detail (renewal state, auto-renew, billing retry, the plan the user will move to) use **`Product.SubscriptionInfo.Status`**. Derive a small set of app-level entitlements ("pro", "ad-free") from both, cache them for offline use, and refresh on launch, on foreground and on every transaction update.

#### Map products to features, not features to products

```swift
enum Feature: Hashable { case pro, adFree, extraStorage }

struct EntitlementMap {
    // Several products can unlock the same feature (monthly, yearly, lifetime, old SKUs)
    static let features: [String: Set<Feature>] = [
        "pro.monthly":   [.pro, .adFree],
        "pro.yearly":    [.pro, .adFree],
        "pro.lifetime":  [.pro, .adFree],
        "storage.200gb": [.extraStorage]
    ]
}

@MainActor @Observable
final class EntitlementStore {
    private(set) var features: Set<Feature> = []

    func refresh() async {
        var unlocked: Set<Feature> = []
        for await result in Transaction.currentEntitlements {
            guard case .verified(let tx) = result, tx.revocationDate == nil else { continue }
            if tx.productType == .nonRenewable, !NonRenewingTerms.isActive(tx) {
                continue      // non-renewing: your own rule, e.g. purchaseDate + 1 year
            }
            unlocked.formUnion(EntitlementMap.features[tx.productID] ?? [])
        }
        features = unlocked
        EntitlementCache.save(unlocked)   // for instant UI on next cold start / offline
    }
}
```

Note: for non-renewing subscriptions the App Store does not manage expiry. The latest transaction stays in `currentEntitlements` even after its term is over, so you compute expiry from `purchaseDate` plus the term, ideally on the server.

#### Subscription status for richer UI

```swift
func subscriptionBanner(groupID: String) async -> String? {
    guard let statuses = try? await Product.SubscriptionInfo.status(for: groupID) else { return nil }
    for status in statuses {
        guard case .verified(let renewal) = status.renewalInfo else { continue }
        switch status.state {
        case .inGracePeriod:        return "Payment problem: update your payment method to keep Pro"
        case .inBillingRetryPeriod: return "Your subscription is paused until payment succeeds"
        case .subscribed where !renewal.willAutoRenew:
                                    return "Pro ends on your renewal date"
        default: continue
        }
    }
    return nil
}
```

A user can have **several statuses** in one group (for example their own expired subscription and an active one shared by a family member). They are entitled if **any** status grants access.

#### Where truth lives

| Situation | Best source |
|---|---|
| Offline, Apple-only app | `currentEntitlements` plus a local cache |
| Content served by your backend | Your server's entitlement record (from Server API and notifications) |
| Same account on iOS, Android, web | Your server (question 16) |

Even with a server, keep reading `currentEntitlements` on the device: it is instant, works offline, and catches a purchase your server hasn't processed yet.

**Pitfalls**
- Hard-coding `productID == "pro.monthly"` checks across the codebase, which breaks when you add a yearly plan or a new price.
- Ignoring `isUpgraded`: after an upgrade the old plan's transaction is marked upgraded and should not grant its level.
- Locking content during the billing grace period; Apple expects you to keep access.
- Only refreshing at launch, so a refund or expiry isn't reflected until the next cold start.

**Likely follow-ups**
- *Is `currentEntitlements` fast enough to call often?* It reads a local, synced cache, so yes; still avoid calling it in a view body.
- *How do you show who owns a shared subscription?* `transaction.ownershipType` is `.purchased` or `.familyShared`.

</details>

### 8. How do restore, Ask to Buy, pending purchases and Family Sharing work in StoreKit 2?

<details>
<summary>Answer</summary>

**In short:** With StoreKit 2, purchases **sync automatically** to every device signed in to the same Apple account, so a reinstall doesn't need a restore. You still provide a **Restore Purchases** button (App Review expects it for restorable products) that calls **`AppStore.sync()`**, which may ask the user to sign in, so only call it on a tap. **Ask to Buy** and other approvals return **`.pending`**; the approved transaction arrives later on `Transaction.updates`. **Family Sharing**, when you enable it for a product, gives up to five family members access; their transactions have `ownershipType == .familyShared` and are revoked if they leave the family.

#### Restore

```swift
@MainActor
func restoreTapped() async {
    isRestoring = true
    defer { isRestoring = false }
    do {
        try await AppStore.sync()                 // forces a refresh from the App Store
        await entitlements.refresh()
        message = entitlements.features.isEmpty
            ? "No purchases found for this Apple Account"
            : "Purchases restored"
    } catch StoreKitError.userCancelled {
        // user closed the sign-in prompt: say nothing
    } catch {
        message = "Couldn't restore. Check your connection and try again."
    }
}
```

| | Original StoreKit | StoreKit 2 |
|---|---|---|
| Reinstall | Needed `restoreCompletedTransactions()` | Entitlements available on first launch |
| Restore button | Required | Still expected; calls `AppStore.sync()` |
| Consumables restored | No | No |

If your app has accounts, explain the difference between **"Restore"** (Apple account purchases) and **"Sign in"** (your account). Users often expect signing in on a new device to bring back a subscription bought under another Apple account; it won't, unless your server links it.

#### Ask to Buy and other pending states

```mermaid
sequenceDiagram
    participant Child as Child device
    participant AppStore as App Store
    participant Parent as Parent's device
    Child->>AppStore: purchase()
    AppStore-->>Child: .pending
    AppStore->>Parent: approval request
    Parent->>AppStore: approve
    AppStore-->>Child: Transaction.updates emits verified transaction
    Child->>Child: unlock, finish()
```

A purchase can also be pending for **Strong Customer Authentication** (payment confirmation with the bank) or an **interrupted purchase**. In all cases: show a neutral "Waiting for approval" state, allow the user to leave the screen, and unlock when the update arrives. If the parent declines, you get nothing, so don't wait forever.

#### Family Sharing

- Enabled per product in App Store Connect (non-consumables and auto-renewable subscriptions). **It can't be turned off** once enabled.
- Family members see the purchase in `currentEntitlements` with `ownershipType == .familyShared`.
- On the server, a family member's transactions have `inAppOwnershipType` set to `FAMILY_SHARED` in the decoded payload, and when a purchase stops being available through sharing you get a `REVOKE` notification.
- Account-based apps must decide: does a family-shared subscription unlock **each family member's own account** in your service? Usually yes, which means your server must accept a family-shared transaction that doesn't carry the current user's `appAccountToken` (you set the token at purchase for the purchaser, and Set App Account Token doesn't support family transactions).

**Pitfalls**
- Calling `AppStore.sync()` on every launch, which shows sign-in prompts.
- Treating `.pending` as an error and inviting a second purchase.
- Enabling Family Sharing without thinking about per-seat business rules; it can't be undone.
- Rejecting family-shared transactions on the server because they don't carry the signed-in user's account token.

**Likely follow-ups**
- *How many family members?* The purchaser plus up to five others.
- *Can the app tell a parent declined?* No explicit callback; the pending purchase simply never completes.

</details>

### 9. What are StoreKit views (`SubscriptionStoreView`, `ProductView`, `StoreView`) and when would you use them over a custom paywall?

<details>
<summary>Answer</summary>

**In short:** StoreKit views are SwiftUI views (iOS 17+) that load products, show localized names, prices and offers, and run the whole purchase flow for you. **`ProductView`** shows one product, **`StoreView`** a collection of products, and **`SubscriptionStoreView`** the plans of one **subscription group**, with built-in handling of eligibility for introductory offers, the current plan, upgrade/downgrade, restore and policy links. Use them to ship a correct paywall fast and to reduce review risk; build a custom paywall when the design or experiments need full control, still using StoreKit's `Product` APIs underneath.

#### A subscription paywall in a few lines

```swift
import StoreKit
import SwiftUI

struct PaywallView: View {
    let groupID = "21345678"   // subscription group ID from App Store Connect

    var body: some View {
        SubscriptionStoreView(groupID: groupID) {
            VStack(spacing: 8) {                       // marketing header
                Image(systemName: "sparkles").font(.largeTitle)
                Text("Example Pro").font(.title.bold())
                Text("Unlimited projects, sync and export.")
            }
        }
        .subscriptionStoreControlStyle(.prominentPicker)
        .storeButton(.visible, for: .restorePurchases)
        .subscriptionStorePolicyDestination(url: termsURL, for: .termsOfService)
        .subscriptionStorePolicyDestination(url: privacyURL, for: .privacyPolicy)
        .onInAppPurchaseCompletion { product, result in
            if case .success(.success(let verification)) = result,
               case .verified(let tx) = verification {
                await tx.finish()
                await entitlements.refresh()
            }
        }
    }
}
```

By default, a successful purchase from a StoreKit view is emitted on `Transaction.updates`, so your existing listener (question 6) unlocks and finishes it, and errors show a system alert. Adding `onInAppPurchaseCompletion` replaces that default for purchases from this view, so if you add it, process and finish the transaction there. The view handles merchandising and the purchase sheet; entitlement logic stays yours.

#### Helper modifiers worth knowing

| Modifier | Use |
|---|---|
| `.subscriptionStatusTask(for: groupID)` | React to subscription status changes in any view |
| `.currentEntitlementTask(for: productID)` | Show "Owned" for a non-consumable |
| `.storeProductsTask(for:)` | Load products with loading and failure states |
| `.preferredSubscriptionOffer` | Choose which eligible offer (intro, promo, win-back) to show |
| `.offerCodeRedemption(isPresented:)` | Present the offer code redemption sheet |
| `.manageSubscriptionsSheet(isPresented:)` | Open Apple's manage subscription sheet in the app |

Newer SDKs add more building blocks (for example `SubscriptionOfferView` for showing a single offer); check the current StoreKit views documentation.

#### StoreKit views vs custom paywall

| | StoreKit views | Custom paywall |
|---|---|---|
| Time to build | Hours | Days to weeks |
| Localized prices, offer eligibility, current plan | Automatic | You implement and test each |
| Design freedom | Styles, backgrounds, marketing content | Complete |
| A/B testing layouts and copy | Limited | Full (often driven by remote config) |
| UIKit apps | Need a `UIHostingController` | Native |
| Review risk (missing terms, unclear pricing) | Lower | You must follow Guideline 3.1.2(c) yourself |

A common senior answer: start with `SubscriptionStoreView` to launch, then move to a custom paywall once you have the traffic to run pricing and layout experiments.

**Pitfalls**
- Forgetting the terms of use and privacy policy links, a frequent subscription rejection.
- Passing a group ID that mixes products from different groups (one view shows one group).
- Adding `onInAppPurchaseCompletion` for analytics and forgetting that it replaces the default delivery to `Transaction.updates`, so nothing unlocks or finishes the purchase.

**Likely follow-ups**
- *Can you use StoreKit views in UIKit?* Yes, host them in `UIHostingController`.
- *How do you preview them?* Attach a StoreKit configuration file to the scheme; Xcode Previews then show local products.

</details>

---

## Subscriptions

### 10. How do subscription groups and levels work? What happens on an upgrade, downgrade or crossgrade?

<details>
<summary>Answer</summary>

**In short:** Every auto-renewable subscription belongs to a **subscription group**, and a user can have only **one active subscription per group**, so plans that replace each other (Basic, Pro, Family; monthly and yearly) go in the same group. Within the group you rank plans by **level** (level 1 = the most features). Moving to a higher level is an **upgrade** and takes effect **immediately** with a prorated refund of the old plan; moving lower is a **downgrade** and takes effect at the **next renewal**; moving between plans of the **same level** is a **crossgrade**, which is immediate if the durations match and waits for renewal if they don't.

#### Example group

| Level | Product | Price |
|---|---|---|
| 1 | `pro.yearly`, `pro.monthly` | Pro |
| 2 | `basic.yearly`, `basic.monthly` | Basic |

| User changes from → to | Type | When it takes effect | Billing |
|---|---|---|---|
| Basic monthly → Pro monthly | Upgrade | Immediately | Prorated refund of Basic, Pro charged now |
| Pro yearly → Basic yearly | Downgrade | At next renewal | Pro continues until then |
| Pro monthly → Pro yearly | Crossgrade, different duration | At next renewal | Yearly charged at renewal |
| Pro monthly A → Pro monthly B (same level and duration) | Crossgrade | Immediately | |

Subscriptions in **different groups** are independent: a user can hold both, and both bill. Use separate groups only for truly independent products (for example "Cloud storage" and "Premium filters" in a photo app). Putting yearly and monthly Pro in different groups is a classic mistake that lets users pay twice (Guideline 3.1.2(b) asks that users can't accidentally subscribe to multiple variations of the same thing).

#### What your app sees

```swift
func describePlanChange(groupID: String) async -> String? {
    guard let status = try? await Product.SubscriptionInfo.status(for: groupID).first,
          case .verified(let renewal) = status.renewalInfo,
          case .verified(let current) = status.transaction else { return nil }

    // autoRenewPreference = the product that will renew next
    if let next = renewal.autoRenewPreference, next != current.productID {
        return "Your plan changes to \(next) on your renewal date"   // scheduled downgrade/crossgrade
    }
    return nil
}
```

- After an **upgrade**, the old transaction has `isUpgraded == true` and the new one is the entitlement. `currentEntitlements` already returns the right one.
- After a **downgrade**, the current transaction is still the higher plan; `renewalInfo.autoRenewPreference` shows the lower plan. Keep the higher features until the renewal.
- On the server, upgrades and downgrades arrive as `DID_CHANGE_RENEWAL_PREF` with subtype `UPGRADE` or `DOWNGRADE`; reverting a pending downgrade arrives with no subtype.

#### Changing plan from your UI

Purchasing another product of the same group with `purchase()` performs the change; the system sheet explains when it takes effect. You can also send users to Apple's sheet with `AppStore.showManageSubscriptions(in:)` or SwiftUI's `.manageSubscriptionsSheet(isPresented:)`. `SubscriptionStoreView` shows the current plan and the upgrade options automatically.

#### Business impact

- The user's **days of paid service** (relevant to the higher proceeds rate after a year of paid service) carry over across upgrades, downgrades and crossgrades in the same group, but **reset** when they cancel one group and buy another.
- Introductory offers are limited to **one per subscription group** per customer, which is another reason to keep related plans in one group.

**Pitfalls**
- Ranking monthly above yearly of the same tier, which turns "switch to yearly" into an immediate upgrade with proration instead of a renewal-time crossgrade (sometimes intended, often not).
- Removing the higher plan's features the moment a user chooses a downgrade.
- Building your own plan-switch logic that doesn't match the App Store's timing.

**Likely follow-ups**
- *Can you reorder levels later?* Yes, in App Store Connect, but it changes upgrade/downgrade behaviour for existing subscribers, so treat it as a migration.
- *How do you sell an add-on that stacks with any plan?* Put it in its own group, or model it as a non-consumable.

</details>

### 11. Explain introductory offers, promotional offers, offer codes and win-back offers. How do you choose and apply them?

<details>
<summary>Answer</summary>

**In short:** They target different people. **Introductory offers** (free trial, pay as you go, pay up front) are for **new** subscribers, configured per product and territory, and a customer gets **one per subscription group**. **Promotional offers** are for **existing or lapsed** subscribers, chosen by your own business logic and **signed by your server** before purchase. **Offer codes** are codes you distribute (one-time-use or custom like `SPRING`) that users redeem in the App Store, via a URL or in the app. **Win-back offers** are for **lapsed** subscribers whose eligibility Apple determines from rules you set (minimum paid duration, time since lapse), and Apple can show them in the App Store, in Settings and in your app.

#### Comparison

| | Introductory | Promotional | Offer codes | Win-back |
|---|---|---|---|---|
| Audience | New to the group | Current or past subscribers you choose | Anyone with a code | Lapsed subscribers matching rules |
| Who decides eligibility | Apple (one per group) | You | You (who gets the code) | Apple, from your rules |
| Needs server signature | No | Yes | No | No |
| Where shown | Your paywall, App Store | Your app only | App Store, URL, in-app sheet | App Store, Settings, in-app sheet, your paywall |
| Example | 7-day free trial | "Stay for 50% off for 3 months" in a cancel flow | Partner promotion, influencer campaign | "Come back: 6 months for the price of 3" |

#### Introductory offer eligibility

```swift
func trialLabel(for product: Product) async -> String {
    guard let subscription = product.subscription,
          let intro = subscription.introductoryOffer else { return "Subscribe" }
    let eligible = await subscription.isEligibleForIntroOffer   // false if already used in this group
    guard eligible else { return "Subscribe for \(product.displayPrice)" }
    switch intro.paymentMode {
    case .freeTrial: return "Start free trial"
    case .payAsYouGo, .payUpFront: return "Start for \(intro.displayPrice)"
    default: return "Subscribe"
    }
}
```

Show trial wording only when the user is eligible; showing "free trial" to someone who will be charged immediately is misleading and a review risk.

#### Promotional offers: server signs, app applies

```mermaid
sequenceDiagram
    participant App
    participant Server as Your server
    participant StoreKit
    App->>Server: user opens cancel flow (account, productID, offerID)
    Server->>Server: business rules: offer allowed for this user?
    Server-->>App: signature (JWS, or legacy keyID/nonce/timestamp/signature)
    App->>StoreKit: purchase(options: promotional offer + signature)
    StoreKit-->>App: verified transaction with offer applied
```

The signature is created with a key from App Store Connect that **must stay on the server**; the App Store Server Library can generate it. Recent SDKs accept a compact JWS (`Product.PurchaseOption.promotionalOffer(_:compactJWS:)`); the older API takes the offer ID, key ID, nonce, timestamp and signature separately.

#### Offer codes and win-back offers in the app

- **Offer codes:** present Apple's redemption sheet with `.offerCodeRedemption(isPresented:)` in SwiftUI (or `AppStore.presentOfferCodeRedeemSheet(in:)` in UIKit). The resulting transaction arrives on `Transaction.updates`, not as a purchase result. Offer codes now also work for consumables, non-consumables and non-renewing subscriptions.
- **Win-back offers** (iOS 18+ for the in-app sheet): when a lapsed user is eligible, StoreKit may deliver a **StoreKit message** with reason `.winBackOffer`; you can let it display or show your own paywall and apply the offer with `.winBackOffer(offer)`. In App Store Connect you set eligibility (minimum paid duration, time since the last subscription, optional wait between offers) and priority.

#### Choosing

1. Acquisition → introductory offer (A/B test trial length vs pay-up-front).
2. Cancellation or downgrade flow → promotional offer, with server-side rules and limits.
3. Marketing, partners, support goodwill → offer codes.
4. Re-engaging lapsed users at scale → win-back offers (Apple also promotes them outside your app).

**Pitfalls**
- Putting the promotional offer signing key in the app.
- Showing an introductory offer without checking `isEligibleForIntroOffer`.
- Handling offer code redemptions only in the purchase result path; they come through `Transaction.updates`.
- Offering discounts so often that users learn to cancel to get them.

**Likely follow-ups**
- *How do you know which offer a transaction used?* The transaction carries offer information (type, ID, payment mode); on the server it's in the decoded payload, and `OFFER_REDEEMED` notifications report redemptions by existing subscribers.
- *Can the server decide intro eligibility?* Yes, recent SDKs accept a signed eligibility override (`introductoryOfferEligibility(compactJWS:)`), useful when users can subscribe on several platforms.

</details>

### 12. What are billing retry and the billing grace period? How should the app react to payment failures and price increases?

<details>
<summary>Answer</summary>

**In short:** When a renewal fails (expired card, insufficient funds), the subscription enters **billing retry**: Apple keeps trying to charge for up to **60 days**, and the user is **not** entitled during retry. If you enable **Billing Grace Period** in App Store Connect (3, 16 or 28 days), the user **keeps access** during the first part of that window, and if payment recovers in time there's no interruption in service or revenue. Your app should detect these states (`inGracePeriod`, `inBillingRetryPeriod`), tell the user how to fix payment, and let StoreKit show its **billing issue** message. For **price increases**, Apple notifies subscribers; some increases need **consent**, and if a user who must consent doesn't, the subscription expires at the end of the current period.

#### Timeline of a failed renewal

```mermaid
flowchart LR
    A["Renewal date: charge fails"] --> B{"Grace period enabled?"}
    B -- yes --> C["In grace period: user keeps access"]
    C -- payment fixed --> R["Renewed, no gap"]
    C -- grace period ends --> D["Billing retry: access paused"]
    B -- no --> D
    D -- payment fixed within 60 days --> R2["Renewed from recovery date"]
    D -- 60 days pass --> E["Expired: BILLING_RETRY"]
```

| State | `RenewalState` | Server notification | Entitled? |
|---|---|---|---|
| Renewal failed, grace on | `.inGracePeriod` | `DID_FAIL_TO_RENEW` / `GRACE_PERIOD` | Yes |
| Grace ended | `.inBillingRetryPeriod` | `GRACE_PERIOD_EXPIRED` | No |
| Renewal failed, no grace | `.inBillingRetryPeriod` | `DID_FAIL_TO_RENEW` | No |
| Recovered | `.subscribed` | `DID_RENEW` / `BILLING_RECOVERY` | Yes |
| Gave up | `.expired` | `EXPIRED` / `BILLING_RETRY` | No |

#### Handling it in the app

```swift
@MainActor
func checkBilling(groupID: String) async {
    guard let statuses = try? await Product.SubscriptionInfo.status(for: groupID) else { return }
    for status in statuses {
        guard case .verified(let renewal) = status.renewalInfo else { continue }
        switch status.state {
        case .inGracePeriod:
            let deadline = renewal.gracePeriodExpirationDate
            banner = .paymentIssue(keepAccessUntil: deadline)   // soft warning, features still on
        case .inBillingRetryPeriod:
            banner = .paymentIssueLocked                         // explain, offer "Update payment"
        default:
            break
        }
    }
}

// StoreKit messages: billing issues, price consent, win-back offers
func observeStoreMessages(in scene: UIWindowScene) {
    Task {
        for await message in StoreKit.Message.messages {
            if message.reason == .priceIncreaseConsent && isInCriticalFlow {
                pendingMessages.append(message)       // defer, show later
            } else {
                try? message.display(in: scene)
            }
        }
    }
}
```

The "Update payment" button can open Apple's manage subscriptions sheet (`AppStore.showManageSubscriptions(in:)`); the app never collects card details for IAP.

#### Price increases

- You schedule price changes per country or region in App Store Connect and choose whether existing subscribers keep their current price.
- Apple notifies affected subscribers by email, push and in-app message. Increases that need consent show a consent sheet; smaller, infrequent increases may not need consent (Apple sets the limits, so check the current rules).
- Server notifications: `PRICE_INCREASE` with `PENDING` (waiting for consent) or `ACCEPTED`; `EXPIRED` with subtype `PRICE_INCREASE` if the user never agreed.
- Price **decreases** apply automatically to existing subscribers.

**Pitfalls**
- Not enabling the grace period and locking paying users out over a temporary card problem; it's one of the cheapest retention wins.
- Locking content during grace period, or keeping it unlocked during billing retry.
- Swallowing StoreKit messages (never reading `Message.messages`) or displaying a price-consent sheet in the middle of checkout or onboarding.
- Sending the user to a custom "update card" screen; for IAP, payment details live in their Apple account.

**Likely follow-ups**
- *Does a recovered subscription keep the same renewal date?* If recovered during the grace period, yes (no gap); if recovered during billing retry after access lapsed, paid service resumes from the recovery date.
- *How do you measure involuntary churn?* Count `DID_FAIL_TO_RENEW` vs `BILLING_RECOVERY` vs `EXPIRED`/`BILLING_RETRY` on the server.

</details>

### 13. How do refunds work? How does the app learn about them, and what is a `CONSUMPTION_REQUEST`?

<details>
<summary>Answer</summary>

**In short:** **Apple** handles refunds for In-App Purchases, not the developer. A user can request one on Apple's website or **inside your app** with `beginRefundRequest(in:)` (or SwiftUI's `.refundRequestSheet`); Apple decides, usually within **48 hours**. When a refund is granted, the transaction gets a **`revocationDate`** and **`revocationReason`**, it disappears from `currentEntitlements`, the app receives it on `Transaction.updates`, and the server gets a **`REFUND`** notification. For some requests Apple sends a **`CONSUMPTION_REQUEST`** notification, and if the customer consented, your server can reply with **Send Consumption Information** (how much was used, delivery status) to inform Apple's decision.

#### Refund flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant Apple as App Store
    participant Server as Your server
    User->>App: Help → Request a refund
    App->>Apple: transaction.beginRefundRequest(in: scene)
    Apple-->>App: .success (request submitted) or .userCancelled
    Apple->>Server: CONSUMPTION_REQUEST (some requests)
    Server->>Apple: Send Consumption Information (only with customer consent)
    Apple->>Server: REFUND or REFUND_DECLINED
    Apple-->>App: Transaction.updates (revocationDate set)
    App->>App: remove access / claw back balance
```

#### In-app refund request

```swift
struct PurchaseHistoryRow: View {
    let transaction: Transaction
    @State private var showRefund = false
    @State private var toast: String?

    var body: some View {
        Button("Request a refund") { showRefund = true }
            .refundRequestSheet(for: transaction.id, isPresented: $showRefund) { result in
                switch result {
                case .success(.success): toast = "Request sent. Apple will email you the outcome."
                case .success(.userCancelled): break
                default: toast = "Couldn't open the refund request."
                }
            }
    }
}
```

Put it in **help or account settings**, not next to the buy button. The result only means the request was **submitted**; the outcome comes later.

#### Reacting to a granted refund

| Product | Typical reaction |
|---|---|
| Non-consumable / subscription | Remove access (it is gone from `currentEntitlements`); show a neutral message, not an accusation |
| Consumable | Deduct the unused balance where your terms allow; don't drive balances below zero in a way that blocks the account |
| Server-side content | Server revokes on the `REFUND` notification, even if the app is never opened again |

`revocationReason` tells you if it was an app issue (`.developerIssue`) or something else (`.other`). Many refunds for "app didn't work" after a release is a quality signal. A refund can also be **reversed** (`REFUND_REVERSED`) after a dispute, so re-grant in that case.

#### Consumption information

- Only send it if the customer **consented** to share data (the request indicates this; check the current API fields).
- Include facts like whether the content was delivered and how much was consumed; recent API versions also accept a refund preference and consumption percentage.
- Respond within **12 hours** of the `CONSUMPTION_REQUEST` (in sandbox, within five minutes for your answer to affect the test refund).

**Pitfalls**
- Never handling revocation, so refunded users keep premium features forever.
- Handling refunds only in the app; if the user never opens the app again, your server still shows them as paid.
- Sending consumption data without consent or with personal data the API doesn't ask for.
- Placing "request refund" prominently, which increases refund rates.

**Likely follow-ups**
- *How do you test refunds?* In Xcode's transaction manager, or in sandbox by submitting the refund sheet (any reason approves; typing specific keywords tests declined and prorated refunds).
- *Can the developer issue a refund?* Not for IAP in general; Apple decides. You can compensate in other ways, for example extend a subscription's renewal date with the App Store Server API.

</details>

---

## Server Side

### 14. What does the backend do with the App Store Server API and App Store Server Notifications V2?

<details>
<summary>Answer</summary>

**In short:** The **App Store Server API** is a REST API your server **calls** (authenticated with a **JWT**, a JSON Web Token, signed by an App Store Connect key) to get signed transaction history, current subscription statuses, refund history and notification history, and to take actions such as extending renewal dates, finishing transactions and sending consumption information. **App Store Server Notifications V2** are **pushed** to your HTTPS endpoint whenever something changes (purchase, renewal, failed renewal, upgrade, refund, revoke, price increase). Every payload is a signed **JWS**. Together they let the server keep an accurate entitlement record even for users who never open the app again.

#### The two directions

```mermaid
flowchart LR
    subgraph Apple
      N["Server Notifications V2"]
      API["App Store Server API"]
    end
    subgraph Backend
      H["Webhook handler"] --> Q[("Queue")] --> W["Entitlement worker"] --> DB[("Entitlements DB")]
      W -->|reconcile and history| API
    end
    App["iOS app"] -->|signed transaction JWS| Backend
    N -->|POST signedPayload| H
```

#### Endpoints you will actually use

| Need | Endpoint |
|---|---|
| Everything a customer bought | **Get Transaction History** (paged, filterable) |
| Current state of each subscription | **Get All Subscription Statuses** |
| One transaction | **Get Transaction Info** |
| Missed webhooks | **Get Notification History** (up to 180 days in production) |
| Test your webhook | **Request a Test Notification** |
| Refunds | **Get Refund History**, **Send Consumption Information** |
| Compensate an outage | **Extend a Subscription Renewal Date** (single or all subscribers) |
| Customer support | **Look Up Order ID** (from the user's Apple receipt email) |
| Link a purchase to an account | **Set App Account Token** |
| Server-delivered content | **Finish Transaction** |

Sandbox uses a separate base URL (`api.storekit-sandbox.apple.com`). Call an endpoint in the environment that created the transaction; the decoded payload's `environment` tells you which.

#### Handling a notification

```swift
// Server-side Swift sketch
func handleNotification(_ body: NotificationBody) async throws -> HTTPStatus {
    // 1. Verify the outer JWS and decode
    let result = await verifier.verifyAndDecodeNotification(signedPayload: body.signedPayload)
    guard case .valid(let notification) = result else { return .badRequest }

    // 2. Deduplicate: the same notification can be delivered more than once
    guard try await db.insertIfAbsent(notificationUUID: notification.notificationUUID!) else {
        return .ok
    }

    // 3. Enqueue and acknowledge fast; process asynchronously
    try await queue.publish(.appStoreNotification(notification))
    return .ok    // 200–206 = success; 4xx/5xx = Apple retries
}
```

- The notification's `data` holds `signedTransactionInfo` and `signedRenewalInfo` (both JWS) plus `environment`, `bundleId` and `appAppleId`.
- Important types: `SUBSCRIBED`, `DID_RENEW`, `DID_FAIL_TO_RENEW`, `GRACE_PERIOD_EXPIRED`, `EXPIRED`, `DID_CHANGE_RENEWAL_PREF`, `DID_CHANGE_RENEWAL_STATUS`, `OFFER_REDEEMED`, `PRICE_INCREASE`, `REFUND`, `REFUND_REVERSED`, `REVOKE`, `CONSUMPTION_REQUEST`, `ONE_TIME_CHARGE`, `RENEWAL_EXTENDED`.
- If you don't return success, Apple retries V2 notifications **five times** (1, 12, 24, 48 and 72 hours after the previous attempt) in production; sandbox sends once.

#### Don't apply notifications blindly

Notifications can arrive **out of order** or be **missed**. A robust worker treats a notification as a *hint*: it verifies the payload, then either applies the signed transaction and renewal info only if they are newer than what's stored (compare `signedDate` or the transaction's dates), or simply calls **Get All Subscription Statuses** for that `originalTransactionId` and stores the result. A nightly or on-demand **reconciliation** job using the Server API catches anything missed.

**Pitfalls**
- Doing the full processing inside the webhook request and timing out, which triggers retries and duplicates.
- Trusting the JSON without verifying the signature.
- Using one hard-coded environment and rejecting App Review's sandbox purchases (App Review tests production builds against the sandbox).
- Storing only the latest notification instead of an entitlement record derived from signed data.

**Likely follow-ups**
- *How do you authenticate to the API?* Create an In-App Purchase key in App Store Connect, sign a short-lived JWT (ES256) with issuer ID, key ID and bundle ID, and send it as a bearer token; the Server Library does this for you.
- *V1 or V2 notifications?* Use V2: signed payloads, more types and subtypes, test notifications and history.

</details>

### 15. Why is the `verifyReceipt` endpoint deprecated, and how do you migrate from the original StoreKit and receipts?

<details>
<summary>Answer</summary>

**In short:** The old model was one opaque, encrypted **app receipt** that the server posted to Apple's **`verifyReceipt`** endpoint (production first, then sandbox on status 21007) to get readable JSON. Apple has **deprecated** that endpoint, and the original StoreKit API (`SKPaymentQueue` and friends) is deprecated as of iOS 18. The replacement is **StoreKit 2** on the device (per-transaction JWS) plus the **App Store Server API** and **Server Notifications V2** on the server. Migration is incremental: switch the server first, keep old app versions working, then move the client.

#### Old vs new

| | Original StoreKit + receipts | StoreKit 2 + Server API |
|---|---|---|
| Client API | Delegate-based `SKPaymentQueue`, `SKProductsRequest` | `async` `Product`, `Transaction` |
| Proof of purchase | One receipt file for all purchases | A signed JWS per transaction |
| Server validation | POST receipt to `verifyReceipt` (deprecated) | Verify JWS locally; query Server API by transaction ID |
| Subscription state | Parse `latest_receipt_info` and `pending_renewal_info` | Get All Subscription Statuses, signed renewal info |
| Event updates | V1 notifications | V2 notifications with signed payloads |
| Shared secret | App-specific shared secret | JWT from an API key; no shared secret |

#### Migration plan

1. **Server first.** Add JWS verification (App Store Server Library) and Server API calls alongside the existing receipt path.
2. **Bridge old receipts.** For users on old app versions, the Server Library's receipt utility extracts a **transaction ID** from a receipt; call **Get Transaction History** with it instead of `verifyReceipt`.
3. **Switch notifications to V2** in App Store Connect, after the handler supports them.
4. **Client.** Replace `SKPaymentQueue` with StoreKit 2. Both APIs see the same purchases, so existing users keep their entitlements. Avoid running both purchase observers in one build, or make processing idempotent so a purchase isn't handled twice.
5. **Key by `originalTransactionId`.** It stays the same across renewals and is the stable ID of a subscription in both worlds.
6. **Retire the old path** when the minimum supported app version uses StoreKit 2.

```swift
// Client: from receipt upload to transaction upload
// Before: send Bundle.main.appStoreReceiptURL contents to /validate-receipt
// After:
for await result in Transaction.currentEntitlements {
    if case .verified = result {
        try await api.sync(signedTransaction: result.jwsRepresentation)
    }
}
```

#### Paid-app-to-subscription migrations

`AppTransaction` (StoreKit 2) replaces reading the receipt's original app version: `try await AppTransaction.shared` returns a signed record with `originalAppVersion` and `originalPurchaseDate`, so you can grandfather users who bought the app before you introduced subscriptions.

**Pitfalls**
- Migrating the client first and shipping an app that sends JWS to a server that only understands receipts.
- Keying subscriptions by `transactionId`, which changes every renewal.
- Leaving the shared-secret receipt path in place "just in case" and never removing it.
- Forgetting older app versions still in use; keep the bridge until they are below your support threshold.

**Likely follow-ups**
- *Does StoreKit 2 have a receipt at all?* The app receipt still exists for the original API, but StoreKit 2 apps don't need it.
- *Can you validate receipts on the server without `verifyReceipt`?* Apple's guidance is to verify the receipt yourself following its on-device validation steps, or better, stop using receipts and use the Server API.

</details>

### 16. How do you link App Store purchases to your own user accounts and share entitlements across iOS, Android and web?

<details>
<summary>Answer</summary>

**In short:** Make your **server the source of truth** for entitlements and give each user one record regardless of where they paid. Link App Store purchases to accounts with the **`appAccountToken`** (set at purchase, or later with Set App Account Token) and the **`originalTransactionId`**; link Google Play purchases with their purchase token and obfuscated account ID; link web purchases through your payment provider's customer ID. The client asks the server "what can this user access?" and falls back to StoreKit's local entitlements when offline. Make every write **idempotent**, because the same purchase reaches you from the app, from notifications and from reconciliation.

#### Data model

```mermaid
erDiagram
    USER ||--o{ PURCHASE : owns
    USER ||--o{ ENTITLEMENT : has
    PURCHASE {
        string store "app_store, play or web"
        string externalId "originalTransactionId / purchaseToken / subscriptionId"
        string productId
        datetime expiresAt
        string state "active, grace, billing_retry, expired or revoked"
        datetime lastSignedDate
    }
    ENTITLEMENT {
        string feature "pro or ad_free"
        datetime validUntil
        string source "purchase id"
    }
```

Unique constraint on `(store, externalId)`. Entitlements are **derived** from purchases (recomputed whenever a purchase changes), so features never depend on which store sold them.

#### Linking flow for the App Store

1. User signs in; your server returns (or creates) a random **`appAccountToken`** UUID for that user.
2. App purchases with `.appAccountToken(token)`.
3. App sends the transaction JWS to `POST /purchases/apple`. Server verifies it, checks the token belongs to the authenticated user, upserts by `originalTransactionId`.
4. Later notifications for the same `originalTransactionId` update that record, even if the app is never opened.

#### Conflicts you must decide on

| Case | Common rule |
|---|---|
| Same Apple account, two app accounts | First linked account keeps it; the second sees "This subscription belongs to another account" with a support path. Or allow transfer explicitly. |
| User subscribed on Android, opens iOS | Server says entitled; iOS paywall shows "Manage your subscription on Google Play" instead of selling again |
| Subscribed on both | Warn before purchase; you can't cancel the other store's subscription for them |
| Family-shared App Store subscription | The family member's transaction doesn't carry their own account token; decide whether it unlocks their account in your service (question 8) |
| Signed out user buys | Usually allow it (Apple's guidelines discourage requiring an account when the feature isn't account-based; check the current 5.1.1 wording); link when they sign in |

#### Idempotency

```swift
// Server-side sketch: safe to call any number of times with the same data
func apply(_ tx: JWSTransactionDecodedPayload, userID: UserID?) async throws {
    try await db.transaction { conn in
        let existing = try await conn.purchase(store: .appStore, externalId: tx.originalTransactionId!)
        if let existing, existing.lastSignedDate >= tx.signedDate! { return }   // older or duplicate
        try await conn.upsertPurchase(from: tx, userID: userID ?? existing?.userID)
        try await conn.recomputeEntitlements(for: userID ?? existing?.userID)
    }
}
```

The same principle as client-generated idempotency keys for card payments (see [Coding Scenarios Q16](22-coding-scenarios.md)), except here Apple's IDs are the keys. For consumables, idempotency is per `transactionId` (credit once per transaction), which also protects against the client resending after a crash.

**Pitfalls**
- Using an email or internal user ID as the `appAccountToken`.
- Letting the client tell the server "I'm premium" without a signed transaction.
- Selling a second subscription on iOS to someone already paying on the web.
- Different feature lists per platform for the same plan.

**Likely follow-ups**
- *What does the app show when the server is down?* The cached server entitlement plus StoreKit's `currentEntitlements`; never lock a paying user because your API failed.
- *Can a web subscription be managed from iOS?* Show its status and link to your web account page where your storefront rules allow (question 3).

</details>

---

## Testing & Senior Scenarios

### 17. How do you test in-app purchases and subscriptions?

<details>
<summary>Answer</summary>

**In short:** Use three layers. **StoreKit Testing in Xcode**: a local **StoreKit configuration file** (no App Store Connect setup, works offline and in Simulator), the **Transaction Manager** to inspect, refund, expire or approve transactions, and **`SKTestSession`** in unit and UI tests for automated scenarios. The **sandbox**: real App Store Connect products, sandbox Apple Accounts, accelerated renewals and real signed JWS, so you can test your server and notifications end to end. **TestFlight**, which also uses the sandbox, for testers on real builds (see [Build & Release Q7](19-xcode-build-release.md)). Each catches different bugs.

#### What each environment is for

| | StoreKit config in Xcode | Sandbox | TestFlight |
|---|---|---|---|
| Needs App Store Connect products | No | Yes | Yes |
| Signed by | Xcode (local certificate) | App Store | App Store |
| Server Notifications V2 | No | Yes (sandbox URL) | Yes (sandbox) |
| Speed up renewals | Yes (time rate) | Yes (renewal rate setting) | Accelerated (check current docs for the rate) |
| Force errors | Yes | No | No |
| Price increase consent | Yes | No | No |
| Billing retry / grace period | Yes | Yes | Yes |
| Best for | Daily development, CI | Server integration, real products | Beta testers, release candidates |

Sandbox details worth knowing: you create **Sandbox Apple Accounts** in App Store Connect, each tied to a storefront you can change; the renewal rate is configurable (by default a monthly subscription renews every 5 minutes) and a sandbox subscription renews up to 12 times; you can **clear purchase history** and turn on **interrupted purchases** per tester.

#### Automated tests with `SKTestSession`

```swift
import StoreKitTest
import Testing
@testable import ExampleApp

@MainActor
struct EntitlementTests {
    let session: SKTestSession

    init() throws {
        session = try SKTestSession(configurationFileNamed: "Products")
        session.resetToDefaultState()
        session.clearTransactions()
        session.disableDialogs = true                   // no confirmation sheets in tests
    }

    @Test func refundedPurchaseRemovesPro() async throws {
        let store = EntitlementStore()

        let tx = try await session.buyProduct(identifier: "pro.lifetime", options: [])
        await store.refresh()
        #expect(store.features.contains(.pro))

        try session.refundTransaction(identifier: Int(tx.id))
        await store.refresh()
        #expect(!store.features.contains(.pro))
    }

    @Test func gracePeriodKeepsAccess() async throws {
        session.billingGracePeriodIsEnabled = true
        session.shouldEnterBillingRetryOnRenewal = true
        _ = try await session.buyProduct(identifier: "pro.monthly", options: [])
        try session.forceRenewalOfSubscription(productIdentifier: "pro.monthly")

        let store = EntitlementStore()
        await store.refresh()
        #expect(store.features.contains(.pro))           // in grace period: still entitled
    }
}
```

Other useful controls: `askToBuyEnabled` with `approveAskToBuyTransaction`, `interruptedPurchasesEnabled`, `failTransactionsEnabled`, `expireSubscription`, `requestPriceIncreaseConsentForTransaction`, `timeRate`, `storefront`, and simulated errors for specific StoreKit APIs. Run StoreKit tests **serially**: all sessions share one test environment.

#### A test matrix worth having

1. New purchase of each product type; cancel; pending (Ask to Buy) then approve and decline.
2. Upgrade, downgrade, crossgrade; cancel auto-renew; expiry.
3. Billing retry with and without grace period; recovery.
4. Refund (granted, declined); revoke from Family Sharing.
5. Restore on a fresh install and a second device; offer code redemption outside the app.
6. Server: each notification type in sandbox, duplicate and out-of-order delivery, missed notifications recovered by history.

**Pitfalls**
- Testing only with the StoreKit configuration file and then finding server verification fails in sandbox (local transactions are signed by Xcode, not Apple).
- Signing in to sandbox with a real Apple Account, or testing with production accounts on TestFlight expecting real charges.
- Forgetting to remove the StoreKit configuration from the scheme used for release testing.
- Tests that depend on each other's StoreKit state.

**Likely follow-ups**
- *How do you get local transactions to verify?* Export Xcode's StoreKit test certificate and trust it in your test setup, or verify only in sandbox.
- *Can you sync the local config with App Store Connect?* Yes, Xcode can create a synced StoreKit configuration from your App Store Connect products.

</details>

### 18. Design the architecture for subscriptions across the iOS client and backend.

<details>
<summary>Answer</summary>

**In short:** Split it into a thin **client store layer** (load products, purchase, listen to `Transaction.updates`, compute local entitlements, show paywalls) and a **backend entitlement service** (verify JWS, ingest Server Notifications V2 through a queue, reconcile with the App Store Server API, store purchases and derived entitlements per user, expose one "what can this user access" API to every platform). The client trusts the server when online and StoreKit's local entitlements when offline. Paywall content and offers come from **remote config**, so pricing experiments and policy changes don't need a release.

#### Components

```mermaid
flowchart TB
    subgraph app["iOS app"]
      PW["Paywall UI or StoreKit views"] --> PS["PurchaseService"]
      PS --> SK["StoreKit 2"]
      TL["Transaction listener at launch"] --> ES["EntitlementStore"]
      SK --> TL
      ES --> UI["Feature gates"]
      RC["Remote config: plans, copy, offers per storefront"] --> PW
    end
    subgraph backend["Backend"]
      PAPI["Purchases API"] --> V["JWS verifier"]
      WH["Notifications V2 webhook"] --> Q[("Queue")]
      Q --> W["Entitlement worker"]
      V --> W
      W --> DB[("Purchases + entitlements")]
      W <--> ASAPI["App Store Server API"]
      REC["Reconciliation job"] --> ASAPI
      REC --> DB
      ENT["Entitlements API"] --> DB
      W --> EV["Events: analytics, CRM, push"]
    end
    PS -->|signed transaction| PAPI
    ES <-->|GET entitlements| ENT
    Apple[("App Store")] -->|notifications| WH
```

#### Key flows

| Flow | Steps |
|---|---|
| Purchase | App gets `appAccountToken` → purchase → JWS to Purchases API → verify, upsert, recompute → app refreshes entitlements → `finish()` |
| Renewal / expiry / refund | Notification → queue → worker verifies, fetches status if unsure, updates record → optional silent push so open apps refresh |
| New device | App reads `currentEntitlements` locally and `GET /me/entitlements`; merges (union while the server is catching up) |
| Missed webhooks | Reconciliation by `originalTransactionId` with Get All Subscription Statuses; Get Notification History after outages |
| Other platforms | Play and web webhooks feed the same worker and tables |

#### Non-functional points to raise

- **Reliability:** webhook returns 200 quickly; processing is idempotent by `notificationUUID` and `originalTransactionId`; out-of-order safe by comparing signed dates.
- **Security:** keys for the Server API and promotional offer signing live only on the server; verify bundle ID and environment; never trust a client "isPremium" flag.
- **Offline and latency:** cache entitlements on device with a sensible expiry; never block app launch on the entitlements API.
- **Observability:** dashboards for purchases, renewals, billing retry recoveries, refund rate, webhook lag and verification failures; alerts when notifications stop arriving.
- **Experimentation:** paywall variants and offers via remote config, with exposure events, analysed per storefront and currency.
- **Compliance:** storefront-aware purchase options (question 3), clear subscription terms on the paywall (Guideline 3.1.2(c)), account deletion that also explains how to cancel the subscription with Apple.

#### Build vs buy

Many teams use a subscription platform (a third-party service that wraps StoreKit and Play Billing and provides the backend). It is faster to start; the trade-offs are cost per revenue, data ownership and another dependency in the purchase path. A senior answer names that option and explains when you'd own the backend instead (multi-platform accounts, server-side content, custom billing on the web).

**Pitfalls**
- Making the client the only place that knows about purchases, so web and Android can't see them.
- One giant "premium" boolean instead of features derived from products.
- No reconciliation, so a single missed notification leaves a user wrongly locked or unlocked forever.

**Likely follow-ups**
- *How would you handle 10x traffic at a big launch?* Webhooks only enqueue; workers scale horizontally; the Server API has rate limits, so reconcile lazily and cache statuses.
- *How do you support a lifetime plan next to subscriptions?* A non-consumable that maps to the same features, with entitlement `validUntil = nil`.

</details>

### 19. A user says "I paid but the app still shows the content as locked." How do you debug it?

<details>
<summary>Answer</summary>

**In short:** Work from **facts to code**. First establish what Apple says: get the user's **order ID** from their Apple receipt email and use **Look Up Order ID** (or Get Transaction History) to see the transaction, its product, environment, revocation and expiry. Then check your **server** (did it receive and link the purchase?) and the **client** (did it see the transaction, verify it, map it to a feature, and refresh the UI?). Unblock the user quickly (ask them to tap Restore, or grant access manually while you investigate), then fix the root cause and add monitoring so it's caught before users report it.

#### Step by step

| Step | Question | How to check |
|---|---|---|
| 1 | Did the purchase really happen, for this app, in production? | Look Up Order ID; check `bundleId`, `environment`, `productId` |
| 2 | Is it still valid? | `revocationDate`, `expiresDate`, subscription status (billing retry is not entitled) |
| 3 | Same Apple account? | User may be signed in to the App Store with a different Apple Account on this device, or bought on a family member's account without Family Sharing enabled |
| 4 | Did the server get it? | Purchases API logs, webhook logs by `originalTransactionId`, notification history |
| 5 | Is it linked to the right user? | `appAccountToken` vs the signed-in account; the user may have two app accounts |
| 6 | Does the client see it? | `Transaction.currentEntitlements` on the device (debug menu or diagnostics screen) |
| 7 | Does the client map it? | New or renamed product ID not in the feature map; feature flag; stale cache |
| 8 | Does the UI refresh? | Entitlement store updated but the view model never re-reads it |

#### Common root causes

```mermaid
flowchart TD
    A["Paid but locked"] --> B{"Apple shows an active transaction?"}
    B -- no --> C["Refunded, expired, billing retry, or bought elsewhere"]
    B -- yes --> D{"Server has it linked to this user?"}
    D -- no --> E["Webhook failed, app never sent the JWS, token mismatch or another account"]
    D -- yes --> F{"Device currentEntitlements has it?"}
    F -- no --> G["Different Apple Account on the device: ask them to tap Restore, which calls AppStore.sync"]
    F -- yes --> H["Client bug: product map, cache, UI not refreshing, listener not started"]
```

Typical examples of each branch:
- **Listener started late**: an Ask to Buy approval arrived while the app was running but the listener lived in a screen that wasn't open; fixed by starting it at launch.
- **New product ID**: marketing added `pro.yearly.2026` in App Store Connect; the app's feature map didn't include it. Fix: map from server config, or key features by subscription group.
- **Server outage**: webhooks returned 500 for an hour; Apple retried hours later. Fix: queue-based handler and reconciliation job.
- **Verification failure**: the server rejected sandbox transactions from App Review or TestFlight because it only accepted production.
- **Account mix-up**: user bought while signed in to an old app account; the new account shows locked. Fix: a clear "subscription linked to another account" message and a support transfer tool.

#### Tools that make this fast

- A hidden **diagnostics screen** (support builds or behind a support code) that lists `currentEntitlements`, subscription statuses, the storefront and the app account token.
- Support tooling that takes an order ID and shows Apple's data next to yours.
- Metrics: purchases received in the app vs recorded on the server; webhook failures; verification errors by environment.

**Pitfalls**
- Asking the user for their card or bank statement; you need the Apple order ID, nothing more.
- Telling the user to reinstall, which rarely helps and loses local data.
- Manually granting access without fixing the cause, so it recurs for others.
- Treating it as user error before checking the server logs.

**Likely follow-ups**
- *How would you prevent it?* Start the listener at launch, process idempotently, reconcile daily, alert on webhook failures, and test new product IDs before marketing ships them.
- *What do you tell the user meanwhile?* Acknowledge, give temporary access if policy allows, and explain they won't be charged twice.

</details>

---

[⬅ Previous: Senior Behavioral & Leadership](26-senior-behavioral-leadership.md) · [⬅ Back to index](../README.md) · [Next: Product Sense & Metrics ➡](28-product-sense-metrics.md)
