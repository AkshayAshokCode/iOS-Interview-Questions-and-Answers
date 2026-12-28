# Cross-Platform: KMP & Android vs iOS

[⬅ Back to index](../README.md)

Covers: where to draw the shared-code line in Kotlin Multiplatform, source sets and the default hierarchy template, expect/actual vs interfaces and DI, the KMP library stack, Swift interop through the Objective-C header, SKIE and Swift export, coroutines and Flow from Swift, the Kotlin/Native memory manager and ARC, Compose Multiplatform on iOS, distributing the shared module, testing, build times and CI, adopting KMP in an existing team; Android vs iOS side by side: Compose vs SwiftUI, coroutines vs Swift concurrency, ViewModel vs `@Observable`, lifecycle and process death, background work and push, permissions, storage, DI, release and distribution, keeping two native apps aligned.

---

## Kotlin Multiplatform Foundations

### 1. In a KMP project, how do you decide what to share and where to draw the line?

<details>
<summary>Answer</summary>

**In short:** Share the code whose behaviour must be identical on both platforms and that doesn't touch the screen: models, validation and business rules, networking, caching and sync, and often the presentation logic (state machines, ViewModels). Keep anything that defines how the app feels on each platform native unless there's a clear reason to share it. Start with the layer that has the most duplicated bugs, not the layer that's easiest to move. (for the basics and the framework comparison, see [What's New Q12](21-whats-new-trending.md) and [What's New Q17](21-whats-new-trending.md))

#### The layers, from "always share" to "usually keep native"

| Layer | Typical decision | Why |
|---|---|---|
| Models, DTOs, mappers | Share | Pure Kotlin, no platform APIs, identical everywhere |
| Business rules, validation, pricing, formatting rules | Share | This is where platform drift causes real bugs ("Android rounds tax differently") |
| Networking (API client, auth refresh, retries) | Share | One implementation of headers, error mapping and token refresh |
| Persistence and sync (cache, offline queue) | Share, with care | Big win, but migrations and threading must work on both |
| Presentation logic (state, reducers, ViewModels) | Often share | Same screen states on both apps; needs a good Swift-facing API |
| UI | Native by default; share with Compose Multiplatform if the product allows | UI is where users notice platform differences |
| Platform integrations (push, payments, biometrics, widgets, HealthKit) | Native | Deep, fast-moving platform APIs; wrap behind an interface if shared code needs them |

#### A worked example

A grocery delivery app has a cart that applies promotions, a delivery slot picker and a checkout flow. The Android and iOS apps disagree on cart totals in about 1 in 500 orders, because the promotion rules were implemented twice.

- **Share first:** `Cart`, `Promotion`, `PriceCalculator`, the API client for `/cart` and `/checkout`, and the offline cart cache.
- **Share next:** a `CartStateMachine` that turns events (add item, apply code, slot expired) into states. Both UIs render the same states.
- **Keep native:** the cart screen itself, Apple Pay and Google Pay sheets, haptics, widgets.

```kotlin
// commonMain: one implementation of the rules both apps must agree on
class PriceCalculator(private val rules: List<PromotionRule>) {
    fun total(cart: Cart): Money {
        // fold, not sumOf: sumOf only works for built-in number types, not a Money class
        val subtotal = cart.lines.fold(Money.ZERO) { acc, line -> acc + line.unitPrice * line.quantity }
        // best single promotion wins (Money is Comparable)
        val discount = rules.filter { it.appliesTo(cart) }.maxOfOrNull { it.discount(cart) } ?: Money.ZERO
        return (subtotal - discount).roundHalfEven()   // one rounding rule for both apps
    }
}
```

#### Questions that move the line

- **How different should the two apps look and feel?** A brand-heavy app with custom design can share more UI than an app that should feel exactly like iOS.
- **Who owns the shared code?** If no one on the iOS side will read Kotlin, keep the shared surface small and stable.
- **How fast do the platform APIs change?** Wrapping a fast-moving API (notifications, payments) in shared code means the shared layer lags every platform release.
- **Can you measure the benefit?** Count duplicated bug reports, parity tickets and "Android has it, iOS doesn't yet" gaps before and after.

**Pitfalls**
- Sharing everything at once. A big-bang migration makes the iOS team feel the app was taken from them, and it's hard to back out.
- Sharing UI-shaped models (`isButtonVisible`) from the domain layer. Keep domain models free of screen concepts so each UI can map them.
- Leaking platform concepts into `commonMain` through "temporary" `expect` declarations until the shared module depends on everything.

**Likely follow-ups**
- *Should ViewModels be shared?* They can be: Jetpack ViewModel and Lifecycle support KMP. Share them when both UIs render the same states; keep them native when the flows differ a lot per platform.
- *How much code do teams usually share?* It varies widely; a logic-only setup often shares the data and domain layers fully and little else. Judge by duplicated behaviour removed, not by a percentage.

</details>

### 2. How are KMP source sets organised? When do you use expect/actual and when an interface with DI?

<details>
<summary>Answer</summary>

**In short:** Code lives in source sets. `commonMain` compiles for every target, platform source sets such as `androidMain` and `iosMain` see platform APIs, and the Kotlin Gradle plugin's **default hierarchy template** creates intermediate sets (`nativeMain`, `appleMain`, `iosMain`) automatically from the targets you declare. To reach platform code, prefer a plain **interface in common code with platform implementations injected by DI**; use `expect`/`actual` for small things like a factory function or a platform constant. Expected and actual **classes** are still Beta.

#### The default hierarchy

```mermaid
flowchart TD
    C["commonMain"] --> A["androidMain"]
    C --> N["nativeMain"]
    N --> AP["appleMain"]
    AP --> I["iosMain"]
    I --> I1["iosArm64Main (device)"]
    I --> I2["iosSimulatorArm64Main (simulator)"]
```

```kotlin
// shared/build.gradle.kts
plugins {
    alias(libs.plugins.kotlinMultiplatform)
    alias(libs.plugins.androidKotlinMultiplatformLibrary) // com.android.kotlin.multiplatform.library
}

kotlin {
    android {                      // Android target for a KMP library (AGP 8.12+ DSL)
        namespace = "com.example.shared"
        compileSdk = 36
        minSdk = 24
    }
    iosArm64()
    iosSimulatorArm64()

    sourceSets {
        commonMain.dependencies { implementation(libs.ktor.client.core) }
        androidMain.dependencies { implementation(libs.ktor.client.okhttp) }
        iosMain.dependencies { implementation(libs.ktor.client.darwin) }
        commonTest.dependencies { implementation(kotlin("test")) }
    }
}
```

You get `iosMain` without writing any `dependsOn` edges. If you add manual `dependsOn` calls, the template is switched off (Gradle warns you); to add your own group, call `applyDefaultHierarchyTemplate()` and add the extra source set on top. Google's Android-KMP library plugin uses a **single variant** (no build types or flavors), so variant-specific Android code belongs in a normal Android module that depends on the shared one.

#### Two ways to reach platform code

```kotlin
// Option A: expect/actual, good for small, one-implementation-per-platform things
// commonMain
expect fun platformName(): String
// androidMain
actual fun platformName(): String = "Android ${android.os.Build.VERSION.SDK_INT}"
// iosMain
actual fun platformName(): String =
    platform.UIKit.UIDevice.currentDevice.systemName + " " + platform.UIKit.UIDevice.currentDevice.systemVersion

// Option B: interface + DI, good for anything with behaviour
// commonMain
interface SecureStore {
    fun put(key: String, value: String)
    fun get(key: String): String?
}
class SessionRepository(private val store: SecureStore) { /* uses store */ }

// androidMain: backed by encrypted storage; iosMain: backed by the Keychain
// The DI setup (Koin module, or a manual factory) is the only place that knows which one.
```

| | `expect`/`actual` | Interface + DI |
|---|---|---|
| Implementations per platform | Exactly one | Any number (real, fake, test, feature-flagged) |
| Testing in `commonTest` | Hard to replace | Pass a fake |
| Implementation in Swift | No, must be Kotlin | Yes: Swift can implement the exported interface |
| Stability | Functions and properties fine; classes Beta | Plain Kotlin |
| Good for | Factories, constants, `typealias` to a platform type | Storage, analytics, crypto, location, anything with state |

The "implement it in Swift" row matters: an iOS engineer can write `final class KeychainStore: SecureStore` in Swift and pass it in at start-up, so platform code stays in the language its owners know.

**Pitfalls**
- Using `expect class` for things that are really services. You lose fakes and end up with one implementation per platform forever.
- Putting `actual` declarations in a different package from the `expect`. They must match.
- Declaring every iOS target by hand with manual `dependsOn` wiring, which turns the template off and confuses the IDE.

**Likely follow-ups**
- *Why both `iosArm64` and `iosSimulatorArm64`?* Device and Apple-silicon simulator are different binaries. Drop `iosX64` unless you still need Intel simulators.
- *Can `commonMain` use Java libraries?* No. Only multiplatform libraries; JVM-only code goes in `androidMain` or `jvmMain`.

</details>

### 3. What does a typical KMP library stack look like, and which Jetpack libraries support KMP?

<details>
<summary>Answer</summary>

**In short:** A common stack is **Ktor** for HTTP, **kotlinx.serialization** for JSON, **kotlinx.coroutines** for async, **Room** or **SQLDelight** for a database, **DataStore** for key-value data, and **Koin** or manual DI. Google publishes several Jetpack libraries with iOS as a first-class (Tier 1) target: Room, DataStore, ViewModel, Lifecycle, SavedState, Paging, SQLite, Collection and Annotation, while JetBrains publishes the multiplatform Compose, Navigation and ViewModel-Compose artifacts.

#### The stack

| Need | Library | Notes |
|---|---|---|
| HTTP | Ktor client | One API in common code, a platform engine per target (OkHttp on Android, Darwin on iOS) |
| JSON | kotlinx.serialization | Compile-time code generation, no reflection, works on every target |
| Async | kotlinx.coroutines | `Dispatchers.IO` exists on native targets too |
| Database | Room (KMP) or SQLDelight | See below |
| Key-value | DataStore (KMP) | Preferences or typed data, Flow-based |
| DI | Koin, or manual constructor injection | Hilt is Android-only, so it can't be used in `commonMain` |
| Presentation | Jetpack ViewModel, Lifecycle, SavedState | Same APIs Android developers already know |
| Paging | Paging (KMP) | Shared paging logic; UI adapters stay per platform |
| Date/time | kotlinx-datetime | Replaces `java.time` in common code |

#### Room vs SQLDelight in shared code

| | Room (KMP) | SQLDelight |
|---|---|---|
| You write | Kotlin entities and DAOs with annotated SQL | `.sq` files with SQL; Kotlin APIs are generated |
| Code generation | KSP, added per target (`kspAndroid`, `kspIosArm64`, ...) | Gradle plugin |
| Driver | `BundledSQLiteDriver` recommended (same SQLite version everywhere) | Platform drivers (Android, native) |
| Fit | Teams already on Room on Android | Teams who like writing SQL first |

For the iOS-only alternatives (SwiftData, Core Data, GRDB), see [Persistence Q14](14-data-persistence.md).

Room on KMP has rules worth knowing: DAO functions in common code must be `suspend` or return `Flow`, executors are replaced by a coroutine context, transactions use `useWriterConnection { it.immediateTransaction { } }` (Room 3 also offers `withWriteTransaction { }`), and some Android-only APIs (prepackaged database from assets, multi-instance invalidation) aren't available in common code. Room 2.7 added KMP support; **Room 3.0** (stable since mid-2026) moved to the `androidx.room3` package, is KSP and coroutines only, drops `SupportSQLite` for the `androidx.sqlite` driver APIs, and adds web targets. Room 2.x is in maintenance mode.

```kotlin
// commonMain: the database is declared once; the Room compiler generates the actual constructors
@Database(entities = [CartLineEntity::class], version = 1)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun cartDao(): CartDao
}

@Suppress("KotlinNoActualForExpect")
expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase> {
    override fun initialize(): AppDatabase
}

fun buildDatabase(builder: RoomDatabase.Builder<AppDatabase>): AppDatabase =
    builder.setDriver(BundledSQLiteDriver())
        .setQueryCoroutineContext(Dispatchers.IO)
        .build()
// androidMain and iosMain only provide the Builder with a platform file path.
```

#### Choosing libraries

- Check the library's **targets** before adopting it. A JVM-only library forces code into `androidMain`.
- Prefer libraries with a **Kotlin-first API**; their types will also be what Swift sees, so avoid exposing library types directly in the Swift-facing API.
- Pin versions in a **version catalog** and upgrade Kotlin, Compose Multiplatform, KSP and coroutines together: they're tightly coupled.

**Pitfalls**
- Exposing Ktor's `HttpResponse` or Room entities to Swift. Map to your own simple models at the module boundary.
- Forgetting KSP for one iOS target and getting a confusing "no actual" error only in the iOS build.
- Using `Dispatchers.Main` in common unit tests without `Dispatchers.setMain`: nothing processes the main queue in a test binary.

**Likely follow-ups**
- *Where do secrets go?* Not in shared code as constants. Inject a platform implementation backed by the Keychain and Android Keystore-based storage.
- *Navigation?* Keep it native if the UI is native. With Compose Multiplatform, the JetBrains Navigation artifacts work in common code.

</details>

---

## Swift Interop and the iOS Runtime

### 4. How does shared Kotlin code look from Swift through the Objective-C header, and what are its limits?

<details>
<summary>Answer</summary>

**In short:** By default Kotlin/Native builds an Apple framework with an **Objective-C header**, and Swift sees Kotlin through Objective-C bridging. Classes, functions and nullability come through well, but Kotlin features with no Objective-C equivalent are lost or weakened: generics only on classes, no default arguments, sealed classes and enums as plain class hierarchies, `suspend` functions as completion handlers, `Flow` as an untyped interface, and Kotlin exceptions that crash unless declared with `@Throws`. A senior answer names these limits and says how you design the Swift-facing API around them.

#### What survives the trip and what doesn't

| Kotlin | What Swift sees with the Objective-C header | Workaround |
|---|---|---|
| `class`, `interface` | Class, protocol | Works |
| Nullable types | Optionals | Works |
| Generic class `Box<T>` | Generic class, but with no variance, and `T` may become optional without a bound | Add `T : Any` bounds; keep generics simple |
| Generic interface or function | Generics erased (protocols and functions can't be generic in Objective-C) | Expose concrete types |
| Default arguments | Not available; every parameter is required | Add overloads, or a builder |
| `sealed class` / `sealed interface` | Ordinary class hierarchy; `switch` needs casts and a `default` | Helper libraries or Swift export (Q5) |
| `enum class` | A class with static members; `switch` needs `default` | Same |
| `suspend fun` | Completion-handler method; Swift `async` form is marked highly experimental | Wrappers (Q6) |
| `Flow<T>` | An interface with `collect(collector:)`; element type lost | Wrappers (Q6) |
| Exceptions | Crash the app unless the function has `@Throws` | `@Throws` on every API Swift calls, or return a result type |
| Top-level functions | Static methods on a `FileNameKt` class | `@ObjCName`, or put them in an `object` |
| `List`, `Set`, `Map` | Swift `Array`, `Set`, `Dictionary` (through `NSArray` and friends); Swift copies the whole collection on conversion, and primitives inside arrive boxed (`KotlinInt`) | Keep collections small and immutable at the boundary; prefer lists of your own model types |

#### Shaping the API with annotations

```kotlin
// commonMain
@file:OptIn(ExperimentalObjCName::class, ExperimentalObjCRefinement::class)   // these annotations need opt-in

@ObjCName(swiftName = "CartService")
class CartServiceImpl(private val repo: CartRepository) {

    // Swift sees: func addItem(sku: String, quantity: Int32) async throws
    @Throws(CartException::class, CancellationException::class)
    suspend fun addItem(sku: String, quantity: Int) = repo.add(sku, quantity)

    // Overload instead of a default argument
    @Throws(CartException::class, CancellationException::class)
    suspend fun addItem(sku: String) = addItem(sku, 1)

    // Kotlin-only helper: stays visible to other Kotlin modules, hidden from Swift
    @HiddenFromObjC
    fun debugDump(): String = repo.toString()
}
```

- `@ObjCName` renames classes, functions and parameters for Swift.
- `@HiddenFromObjC` hides a public declaration from the header without making it `internal`.
- `@ShouldRefineInSwift` exports a declaration with a `__` prefix so you can wrap it in a nicer hand-written Swift extension.

#### Design rules for the boundary

1. Expose a **small facade** (a few service or ViewModel classes), not the whole module.
2. Use **concrete, immutable models** at the edge. Map Kotlin `Int` carefully: it arrives as `Int32`.
3. Put `@Throws` on every function Swift calls that can fail, including `CancellationException` for `suspend` functions.
4. Review the generated header (or the Swift interface Xcode shows) in code review, just like a public API.

**Pitfalls**
- A Kotlin `IllegalStateException` escaping into Swift. Without `@Throws` it isn't turned into a Swift error; the app terminates.
- Exporting every module transitively. Each exported module makes the header bigger, builds slower and the binary larger.
- Name clashes: Kotlin classes with the same name in different packages get suffixes like `_` in Swift, which confuses iOS developers.

**Likely follow-ups**
- *Why Objective-C and not Swift?* Swift had no stable binary interface for this when Kotlin/Native was built; Objective-C was the stable bridge. Swift export is the replacement (Q5).
- *Can Kotlin call Swift?* Kotlin can call Objective-C APIs and `@objc`-exposed Swift; pure Swift APIs need an Objective-C-compatible wrapper, or Swift passes an implementation of a Kotlin interface in.

</details>

### 5. What are SKIE and Swift export? Where does Swift export stand today?

<details>
<summary>Answer</summary>

**In short:** **SKIE** is a widely used community compiler plugin that improves the Objective-C-based API for Swift: sealed classes become exhaustive Swift enums, `suspend` functions get proper `async` with cancellation, and `Flow` becomes `AsyncSequence`. **Swift export** is JetBrains' official replacement for the Objective-C layer: it generates a Swift API directly. It became **Beta in Kotlin 2.5.0** (December 2026): usable in real projects, though APIs can still change, with an iOS 18 minimum deployment target and no CocoaPods support.

#### Three ways Swift can see Kotlin

| | Objective-C header (default) | Objective-C header + SKIE | Swift export (Beta) |
|---|---|---|---|
| Who provides it | Kotlin compiler | Community plugin on top of the header | Kotlin compiler |
| Sealed types | Class hierarchy, casts | Exhaustive `switch` via `onEnum(of:)` | Exhaustive `switch` via `sealedType()` (not for generic sealed interfaces) |
| Enums | Class with static members | Swift enums | Swift enums |
| `suspend` | Completion handler | `async`, Swift cancellation cancels the coroutine | `try await`, cancellation propagates |
| `Flow<T>` | Untyped interface | Typed `AsyncSequence` | Typed `AsyncSequence` |
| Generics | Classes only | Same as header | Type parameters erased; user generic types need casts |
| Default arguments | No | Opt-in support | No (add overloads) |
| Callable from Objective-C | Yes | Yes | No, Swift only |
| Deployment target | Any supported | Any supported | iOS 18+ (macOS 15+, watchOS 11+) |
| Integration | Direct, SPM, CocoaPods | Same | Direct integration or a generated Swift package; not CocoaPods |

#### What Swift export changes at call sites

```swift
// Objective-C header: casts and a default branch
if let success = state as? CartUiStateSuccess { render(success.cart) }

// Swift export: exhaustive switch over the sealed hierarchy; each case wraps the Kotlin object in `value`
switch state.sealedType() {
case .success(let s): render(s.value.cart)
case .error(let e):   showError(e.value.message)
case .loading:        showSpinner()
}

// Flow as a typed AsyncSequence
for try await total in cartService.totals().asAsyncSequence() {
    totalLabel = total.formatted
}
```

Top-level functions also lose the `FileNameKt` prefix, each Gradle module becomes its own Swift module, and Swift can subclass open Kotlin classes and implement Kotlin interfaces.

#### Known Beta limits to mention

- **Generics are erased.** Your own generic types need `as!` casts in Swift; some generic signatures (reified functions, parameters like `Box<String>`) aren't exported, and generic sealed interfaces get no `sealedType()`. Expose non-generic wrappers.
- **Swift subclasses need care.** A Swift class that subclasses a Kotlin class or implements a Kotlin interface must inherit from `KotlinBase`, and a missing override of an abstract Kotlin member compiles but fails at runtime, so exercise every Swift subclass in tests.
- **Default argument values aren't exported.** Swift callers must pass every argument; add Kotlin overloads for shorter call shapes.
- **CocoaPods isn't supported**: move to direct integration or a Swift package first.
- Swift export and the Objective-C header can coexist in one Gradle module, but **don't link both into the same Xcode target**: that embeds two Kotlin runtimes.

```kotlin
// shared/build.gradle.kts (Kotlin 2.5 DSL)
import org.jetbrains.kotlin.gradle.swiftexport.ExperimentalSwiftExportDsl

kotlin {
    iosArm64()
    iosSimulatorArm64()
    export {
        @OptIn(ExperimentalSwiftExportDsl::class)
        swift {
            moduleName = "Shared"
            rootPackage = "com.example.shared"   // declarations in this package are unqualified in Swift
        }
    }
}
// Xcode build phase: ./gradlew :shared:embedSwiftExportForXcode (replaces embedAndSignAppleFrameworkForXcode)
```

#### How to answer "which would you pick?"

- **Existing app, iOS 18+ minimum, SPM or direct integration:** pilot Swift export on one module. JetBrains' migration guide covers removing SKIE and keeping KMP-NativeCoroutines in a compatibility mode until call sites move to the new API.
- **Need older iOS versions, CocoaPods, or Objective-C callers:** stay on the Objective-C header, add SKIE or wrappers, and plan the migration.
- Either way, keep the Swift-facing API small so a later switch touches few call sites.

**Pitfalls**
- Treating Beta as Experimental or as Stable. In Kotlin's stability levels, Beta means you can use it and JetBrains tries to minimise migration work, but APIs and generated names can still change before Stable.
- Switching export mode for all modules at once. Migrate one Apple target at a time.

**Likely follow-ups**
- *Is SKIE still needed with Swift export?* The migration guide says Swift export covers SKIE's main features natively, so the plan is to remove it after migrating.
- *What about Kotlin depending on Swift packages?* That's the separate **SwiftPM import** feature (Beta in 2.5.0), which lets shared code use iOS SDKs such as Firebase without CocoaPods.

</details>

### 6. How do you call coroutines and Flow from Swift, and how do you handle cancellation?

<details>
<summary>Answer</summary>

**In short:** With the plain Objective-C header, a `suspend` function becomes a completion handler (and an experimental `async` form), and a `Flow` becomes an interface you collect with a callback object, with no cancellation link to Swift. Teams fix this in one of three ways: a small hand-written wrapper that returns a cancellable handle, a library such as SKIE or KMP-NativeCoroutines, or Swift export, where `suspend` is `async throws`, `Flow` is an `AsyncSequence` and cancelling the Swift `Task` cancels the coroutine. Whatever you choose, tie the collection to the SwiftUI view or model lifetime.

#### Option 1: a wrapper you own

```kotlin
// commonMain
class Closeable(private val job: Job) { fun close() = job.cancel() }

fun <T : Any> Flow<T>.watch(onEach: (T) -> Unit, onError: (Throwable) -> Unit): Closeable {
    val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main)
    val job = scope.launch {
        try { collect { onEach(it) } } catch (e: CancellationException) { throw e } catch (e: Throwable) { onError(e) }
    }
    return Closeable(job)
}

// Expose a non-generic, Swift-friendly function per stream
class CartFacade(private val repo: CartRepository) {
    fun watchCart(onEach: (CartSnapshot) -> Unit, onError: (Throwable) -> Unit): Closeable =
        repo.cart().watch(onEach, onError)
}
```

```swift
// Swift: bridge the callback into an AsyncStream so SwiftUI's .task can own it
extension CartFacade {
    func cartStream() -> AsyncThrowingStream<CartSnapshot, Error> {
        AsyncThrowingStream { continuation in
            let handle = watchCart(
                onEach: { continuation.yield($0) },
                onError: { continuation.finish(throwing: KotlinError($0)) }   // KotlinError: your own Error wrapper
            )
            continuation.onTermination = { _ in handle.close() }   // Swift cancel -> Kotlin cancel
        }
    }
}

@Observable @MainActor
final class CartModel {
    private(set) var snapshot: CartSnapshot?
    private let facade: CartFacade
    init(facade: CartFacade) { self.facade = facade }

    func observe() async {
        do {
            for try await next in facade.cartStream() { snapshot = next }
        } catch {
            // map to a user-facing error state
        }
    }
}

struct CartView: View {
    @State var model: CartModel                // created by the parent or the composition root
    var body: some View {
        CartContent(snapshot: model.snapshot)
            .task { await model.observe() }   // cancelled automatically when the view disappears
    }
}
```

`onTermination` is the important line: when the SwiftUI `.task` is cancelled, the `for try await` loop ends, the stream terminates, and the Kotlin `Job` is cancelled. Because `watch` launches on `Dispatchers.Main`, `onEach` is called on the main thread.

#### Option 2 and 3 compared

| | Hand-written wrapper | SKIE / KMP-NativeCoroutines | Swift export |
|---|---|---|---|
| Swift API | Callbacks you shape | `async` and `AsyncSequence` | `async throws` and `AsyncSequence` |
| Cancellation | You wire it | Handled | Handled |
| Extra tooling | None | Compiler plugin / KSP | None, but iOS 18+ |
| Effort per API | Per stream | Annotate or nothing | Nothing |

#### Threading rules that bite

- Completion handlers from Kotlin `suspend` functions **may be called on a thread other than the main thread**. Hop to the main actor before touching UI state (`@MainActor` model, or `await MainActor.run`).
- Kotlin's `Dispatchers.Main` on iOS is the main dispatch queue, so shared ViewModels that use `viewModelScope` deliver on the main thread.
- A `StateFlow` is a good shape for UI state: Swift can read the current value and also observe updates.
- Cancellation doesn't wait for Kotlin to finish. With Swift export, the Kotlin `Job` isn't awaited, so cleanup in a Kotlin `finally` block can still be running after the Swift `Task` has ended; the hand-written wrapper above behaves the same way.

**Pitfalls**
- Calling the completion-handler form from Swift and never cancelling: the coroutine keeps running after the screen closes.
- Creating a new `CoroutineScope` per call and never cancelling it. Scope collection to a Kotlin ViewModel or to a handle that Swift closes.
- Catching `CancellationException` in the wrapper and reporting it as an error.

**Likely follow-ups**
- *Where should the scope live?* In a shared ViewModel (cleared when the Swift owner deinitialises) or in the handle returned to Swift. Never a global scope.
- *How do you test it?* Test the Flow in `commonTest` with `runTest`; on Swift, test that cancelling the task stops emissions.

</details>

### 7. How does Kotlin/Native manage memory, and how does it interact with Swift's ARC?

<details>
<summary>Answer</summary>

**In short:** Kotlin/Native uses a **tracing garbage collector**, today a concurrent mark-and-sweep collector that isn't generational, while Swift uses ARC. Objects can be shared freely between threads (the old "freezing" model is gone). The interop is usually seamless, but three things matter: Swift objects held by Kotlin are released only after a GC cycle, retain cycles that include a Swift or Objective-C object can't be collected, and long loops that call Objective-C APIs may need an `autoreleasepool`. (for ARC itself, see [Memory Q1](03-memory-management.md))

#### Two memory models side by side

| | Kotlin/Native | Swift / Objective-C |
|---|---|---|
| Mechanism | Tracing GC (concurrent mark, sweep) | Automatic reference counting |
| When memory is freed | During a GC cycle, triggered by memory pressure heuristics or a timer | Immediately when the last strong reference goes away |
| Cycles | Collected if all objects are Kotlin | Leak unless broken with `weak`/`unowned` |
| `deinit` / finaliser timing | Not deterministic | Deterministic |

#### What happens at the boundary

```mermaid
flowchart LR
    S["Swift object (ARC)"] -->|passed to Kotlin| K["Kotlin holder (GC)"]
    K -->|Kotlin reference dropped| G["Next GC cycle"]
    G --> R["Swift object released, deinit runs"]
```

- **Delayed `deinit`.** A Swift object passed into Kotlin is reclaimed only during garbage collection, so its `deinit` can run later than an iOS developer expects. If the object was passed to Kotlin on the main thread, its deinitialisation runs on the main thread; otherwise it runs on a special GC thread.
- **Mixed retain cycles.** A cycle of Kotlin objects is collected. A cycle with at least one Swift or Objective-C object in it can't be reclaimed and can't be broken from the Kotlin side. Use `weak` references on the Swift side, exactly as with closures and delegates.
- **Autorelease pools.** A tight Kotlin loop that calls Objective-C APIs can keep autoreleased objects alive and grow memory; wrap the loop body in `autoreleasepool { }`.

```swift
// Swift implements a Kotlin interface and is called back by shared code.
final class CartScreenListener: CartListener {        // CartListener is a Kotlin interface
    weak var model: CartModel?                       // weak: breaks the Swift <-> Kotlin cycle
    func onCartChanged(snapshot: CartSnapshot) { model?.apply(snapshot) }
}
```

#### Tuning and diagnosis

| Tool | Use |
|---|---|
| `kotlin.native.binary.enableSafepointSignposts=true` | GC pauses show as signposts in Instruments (os_signpost template) |
| `-Xruntime-logs=gc=info` | GC logs to stderr, including stable references count (growth hints at leaks across the boundary) |
| `GC.collect()` + `GC.lastGCInfo` | Force a collection in tests to check memory after a scenario |
| `kotlin.native.binary.appStateTracking=enabled` (Experimental) | Stop timer-based GC while the app is in the background |

Keep the GC enabled and stay on a recent Kotlin version: JetBrains keeps improving the memory manager, and many problems go away with an upgrade.

**Pitfalls**
- Writing tests or UI code that depends on a Swift `deinit` running at a precise moment when Kotlin also held the object.
- Holding a Swift view model strongly from a Kotlin callback that the view model itself owns.
- Old advice about `freeze()` and `@SharedImmutable`. That belongs to the legacy memory manager; current Kotlin shares objects between threads normally.

**Likely follow-ups**
- *Does the GC pause the UI?* Marking runs concurrently by default, so pauses are short; under allocation spikes the GC can force a stop-the-world phase. Measure with signposts before blaming it.
- *Are there thread-safety rules now?* The same as on the JVM: shared mutable state needs synchronisation (a `Mutex`, atomics, or confining state to one dispatcher).

</details>

### 8. When would you share UI with Compose Multiplatform on iOS, and when would you keep SwiftUI?

<details>
<summary>Answer</summary>

**In short:** Compose Multiplatform for iOS has been **Stable since version 1.8.0** (May 2025), and JetBrains keeps shipping releases (1.13.0 in December 2026). It draws its own UI rather than using UIKit controls, but it follows iOS scrolling physics, text selection and accessibility (VoiceOver, Full Keyboard Access). Share UI when the app has a custom design system, the team is Kotlin-heavy, or speed to parity matters most; keep SwiftUI when the app must feel exactly like iOS, uses many system UI features, or the iOS team owns the UI. Many teams mix: shared screens where it pays, native screens elsewhere. (for the basics, see [What's New Q12](21-whats-new-trending.md))

#### Decision table

| Factor | Leans to Compose Multiplatform | Leans to SwiftUI |
|---|---|---|
| Design | Strong custom brand, same layouts on both platforms | Should look and behave like a system app |
| Platform features in the UI | Few | Widgets, Live Activities, system sheets, new OS design language on day one |
| Team | Mostly Kotlin engineers, small iOS team | Strong, dedicated iOS team |
| Existing code | New screens or a new app | Large existing SwiftUI codebase |
| App size budget | Can absorb several MB (JetBrains measured roughly 9 MB over a comparable SwiftUI app) | Tight size budget |
| Release cadence | Want one implementation per feature | Platforms release features at different times |

#### Mixing per screen

```kotlin
// iosMain, file CheckoutViewController.kt: expose a shared screen as a UIViewController
fun CheckoutViewController(onDone: () -> Unit): UIViewController =
    ComposeUIViewController { CheckoutScreen(onDone = onDone) }
```

```swift
// Swift: host it inside a SwiftUI navigation flow
struct CheckoutScreenHost: UIViewControllerRepresentable {
    let onDone: () -> Void
    func makeUIViewController(context: Context) -> UIViewController {
        CheckoutViewControllerKt.CheckoutViewController(onDone: onDone)
    }
    func updateUIViewController(_ vc: UIViewController, context: Context) {}
}
```

The other direction also works: a composable can host a `UIViewController` (for example a `UIHostingController` wrapping SwiftUI, or a map view) with `UIKitViewController`. SwiftUI views must still be written in Swift and passed in. Compose Multiplatform 1.13 added preferred-size reporting, so a Compose view embedded in SwiftUI or UIKit can tell its container how big it wants to be instead of needing a fixed frame (only partly available in 1.13.0; check the release notes for your version).

#### What to check before committing

1. **Accessibility:** run VoiceOver, Dynamic Type and Full Keyboard Access on real screens.
2. **Text input:** keyboards, autofill, selection and right-to-left text in your languages.
3. **Navigation and gestures:** back-swipe, sheets and deep links should behave as iOS users expect.
4. **Performance:** measure startup and scrolling on older supported devices, not just the newest iPhone.
5. **Ownership:** who fixes an iOS-only rendering bug in a shared screen?

**Pitfalls**
- Copying Material components straight to iOS. Users notice Android-style controls; build platform-aware components in the design system.
- Sharing UI before sharing logic. The logic layer is lower risk and delivers most of the parity benefit.
- Forgetting required `Info.plist` setup from the docs (for example `CADisableMinimumFrameDurationOnPhone` for high refresh rates); check the current setup guide.

**Likely follow-ups**
- *How is it different from Flutter?* Both draw their own UI, but Compose Multiplatform is Kotlin, shares code with an existing Android Compose app, and can be adopted screen by screen inside native apps.
- *Can you preview shared UI?* Yes, Android Studio supports Compose previews for code in `commonMain`.

</details>

---

## Shipping KMP in a Real Team

### 9. How do you distribute the shared module to the iOS app?

<details>
<summary>Answer</summary>

**In short:** There are two families. **Local integration** builds the Kotlin framework as part of the Xcode build (direct integration through a build-phase script, or a local Swift package), so Kotlin changes show up immediately. **Remote integration** publishes a versioned **XCFramework**, usually as a Swift package, so iOS developers consume it like any third-party dependency and never run Gradle. JetBrains' current advice is SPM for remote distribution and direct integration for local development, and many teams use both. CocoaPods still works with the Objective-C header, but Swift export doesn't support it and the public CocoaPods Specs repo is now read-only, so new setups should use SPM. (see [DI Q10](12-dependency-injection-modularization.md) for XCFrameworks and [DI Q7](12-dependency-injection-modularization.md) for SPM vs CocoaPods)

#### The options

| Method | How it works | Good for | Watch out for |
|---|---|---|---|
| Direct integration | An Xcode build phase runs `embedAndSignAppleFrameworkForXcode`, building only the framework for the current platform | Monorepo, engineers editing both sides | Every iOS developer needs a JDK and Gradle; first build is slow |
| Local Swift package | The framework is wired into a local package in the same repo | Monorepo apps already organised as Swift packages | Setup complexity |
| Remote SPM with XCFramework | CI builds an XCFramework, zips it, publishes a `Package.swift` with a binary target and checksum | Separate repos, iOS team not touching Kotlin | Debugging shared code from Xcode is harder; slower feedback loop |
| CocoaPods (local podspec or remote) | Kotlin CocoaPods Gradle plugin | Apps still on CocoaPods | Not supported by Swift export; the public CocoaPods Specs repo became read-only on 2 December 2026, so the ecosystem is moving to SPM |
| Swift export package generation | Kotlin 2.5 can generate a self-contained Swift package | Teams adopting Swift export | Beta; check current limits |

#### A remote SPM pipeline

```mermaid
flowchart LR
    A["Merge to main (shared repo)"] --> B["macOS CI: assembleSharedReleaseXCFramework"]
    B --> C["Zip + compute checksum"]
    C --> D["Upload zip as release asset"]
    D --> E["Update Package.swift binaryTarget (url, checksum, version tag)"]
    E --> F["iOS app bumps package version"]
```

```swift
// Package.swift in the distribution repo
// swift-tools-version: 5.9
import PackageDescription

let package = Package(
    name: "Shared",
    platforms: [.iOS(.v16)],
    products: [.library(name: "Shared", targets: ["Shared"])],
    targets: [
        .binaryTarget(
            name: "Shared",
            url: "https://example.com/releases/shared-1.14.0.xcframework.zip",
            checksum: "<sha256 printed by `swift package compute-checksum`>"
        )
    ]
)
```

Tools such as KMMBridge automate this flow; you can also script it in your own CI.

#### Choosing

- **One repo, cross-functional engineers:** direct integration. Fastest loop, and iOS developers can step into Kotlin.
- **Separate repos, separate release trains:** remote SPM with semantic versions and a changelog, like an internal SDK.
- **Several shared modules:** export them through **one umbrella framework**. Two separately built Kotlin frameworks in one app each carry their own runtime and their types don't match.

**Pitfalls**
- Making iOS developers run a release XCFramework build for every change. Release linking is far slower than debug.
- Publishing without a version policy. Treat the shared module's Swift API like a public SDK: semantic versions, deprecations, release notes.
- Mixing direct integration for one module and a remote binary for another in the same app.

**Likely follow-ups**
- *Static or dynamic framework?* Static is the common default and avoids launch-time dynamic linking cost; dynamic can be needed when app extensions share the code. Check the trade-off for your app.
- *What about the shared code using iOS SDKs like Firebase?* SwiftPM import (Beta in Kotlin 2.5.0) lets the shared module depend on Swift packages; previously that needed the CocoaPods plugin.

</details>

### 10. How do you test shared KMP code?

<details>
<summary>Answer</summary>

**In short:** Most tests belong in `commonTest`, written with `kotlin.test` and `kotlinx-coroutines-test`, and they run on every target: on the JVM in seconds and on the iOS simulator to catch native-only behaviour. Design for it by depending on interfaces so fakes are easy. Add a thin layer of platform tests for `actual` implementations, and on the iOS side test the Swift-facing API (bridging, cancellation, threading), because that's where KMP-specific bugs hide. (for testing async Swift, see [Swift Concurrency Q20](05-swift-concurrency.md))

#### The test pyramid for a KMP app

| Level | Where | Runs on | Tests |
|---|---|---|---|
| Shared unit tests | `commonTest` | JVM, Android host, iOS simulator | Business rules, repositories with fakes, state machines, ViewModels |
| Platform unit tests | `androidHostTest` (enable with `withHostTest {}` in the `android {}` block) / `iosTest` | One platform | `actual` implementations: Keychain store, file paths, date formatting |
| Swift integration tests | XCTest or Swift Testing in the iOS app | iOS simulator | The exported API: `async` calls, stream cancellation, error mapping |
| UI and end-to-end | Native UI test tools | Each platform | Screens, navigation, accessibility |

#### A shared test

```kotlin
// commonTest
class CartStateMachineTest {
    private val api = FakeCartApi()
    private val machine = CartStateMachine(api, PriceCalculator(rules = listOf(TenPercentOver50())))

    @Test
    fun applyingAnExpiredCodeShowsErrorAndKeepsTotal() = runTest {
        api.codeResult = CodeResult.Expired
        machine.dispatch(CartEvent.AddItem(sku = "apples", quantity = 3))
        machine.dispatch(CartEvent.ApplyCode("SPRING"))

        val state = machine.state.value
        assertIs<CartState.Ready>(state)
        assertEquals(CodeError.Expired, state.codeError)
        assertEquals(Money("4.50"), state.total)
    }
}
```

`runTest` gives virtual time, so `delay`-based logic (debounce, retry back-off) runs instantly. For Flow assertions, collect into a list in a background coroutine or use a Flow testing helper library.

#### Running them

| Task | What it does |
|---|---|
| `./gradlew :shared:jvmTest` or the Android host test task | Fast feedback on Linux CI |
| `./gradlew :shared:iosSimulatorArm64Test` | Runs `commonTest` + `iosTest` as a native binary on the simulator; needs macOS |
| `./gradlew :shared:allTests` | All targets, with a combined report |

#### What only native runs catch

- Code that accidentally relies on JVM behaviour (string formatting, regex details, `hashCode` order in tests).
- Threading mistakes: `Dispatchers.Main` in a test binary without `Dispatchers.setMain`.
- Interop: exceptions without `@Throws` crashing the Swift caller, `Int` arriving as `Int32`.

```swift
// iOS test of the exported API (Swift Testing)
@Test func cancellingTheTaskStopsTheCartStream() async throws {
    let facade = CartFacade(repo: FakeCartRepository())      // fake written in Kotlin, exported for tests
    let task = Task { for try await _ in facade.cartStream() {} }
    try await Task.sleep(for: .milliseconds(100))              // let collection start
    #expect(facade.activeCollectors() == 1)                    // test-only counter exposed from Kotlin
    task.cancel()
    _ = await task.result
    try await Task.sleep(for: .milliseconds(100))              // Kotlin cancellation completes asynchronously
    #expect(facade.activeCollectors() == 0)
}
```

Checking the counter before cancelling matters: without it, the test also passes when collection never started.

**Pitfalls**
- Running only the JVM tests in CI. Native behaviour then breaks first in the iOS app.
- Mocking libraries that rely on JVM reflection in `commonTest`. Prefer hand-written fakes; they work on every target.
- Testing through the UI what could be tested in `commonTest` in milliseconds.

**Likely follow-ups**
- *How do you share test fixtures?* A `testFixtures`-style shared module or a `commonTest` source set in a small test-utils module that other modules depend on.
- *Code coverage?* Collect it on the JVM target; native coverage tooling is limited, so treat JVM coverage as the measure for shared code.

</details>

### 11. How do you keep build times and CI under control with iOS targets?

<details>
<summary>Answer</summary>

**In short:** Kotlin/Native compilation, and especially **release linking**, is much slower than JVM compilation, so build only what you need: one simulator target and debug frameworks during development, XCFrameworks only in release pipelines. Turn on the Gradle build cache and configuration cache, preserve the `~/.konan` directory between CI runs, avoid transitive export, and split CI so Android and JVM work runs on cheaper Linux machines while iOS targets run on Apple-silicon macOS runners. Since Kotlin 2.5.0, Intel Macs are no longer a supported host for building Apple targets.

#### Where the time goes

| Step | Relative cost | Advice |
|---|---|---|
| Kotlin compile of `commonMain` (JVM) | Low | Incremental, fast |
| Kotlin/Native compile to klib | Medium | Keep modules small; avoid huge classes |
| Linking a **debug** framework | Medium | Fine for daily work |
| Linking a **release** framework or XCFramework | High (much slower than debug, mostly because of link-time optimisation) | Only on release or nightly pipelines |
| All targets via `build` / `assemble` | Highest | Avoid; run specific tasks |

#### Settings that help

```properties
# gradle.properties
org.gradle.jvmargs=-Xmx3g
org.gradle.caching=true
org.gradle.configuration-cache=true
# Beta: recompile only changed parts of a klib into the binary
kotlin.incremental.native=true
```

- In Xcode, use the `embedAndSignAppleFrameworkForXcode` task (what direct integration does): it builds only for the platform you're running.
- Use `linkDebug*` tasks when you only need a framework; don't run `assembleXCFramework` locally.
- Drop targets you don't ship (`iosX64` if no one uses Intel simulators).
- Export modules explicitly; `transitiveExport = true` disables dead-code elimination and grows the binary.
- Remove old workarounds such as `kotlin.native.disableCompilerDaemon=true` and check the build still passes.

#### A CI layout

```mermaid
flowchart TD
    PR["Pull request"] --> L["Linux runner: lint, JVM/Android unit tests, Android build"]
    PR --> M["macOS (Apple silicon) runner: iosSimulatorArm64Test, debug framework, iOS app build"]
    Main["Merge to main"] --> R["macOS runner: release XCFramework, publish SPM package"]
    L --> Cache[("Remote Gradle build cache")]
    M --> Cache
    M --> K[("Cached ~/.konan")]
```

- Run iOS jobs only when shared code or iOS code changed (path filters), since macOS runners are expensive.
- Cache `~/.konan` (Kotlin/Native toolchain and dependencies) or relocate it with the `konan.data.dir` property.
- Measure with build scans: build twice before judging, because the first build includes toolchain downloads.

#### Talking about trade-offs

The honest answer in an interview: KMP adds a Gradle step to the iOS build and a macOS dimension to CI. You pay for it with fewer duplicated features and bugs. Show you'd measure both sides (CI minutes, local build times, parity bugs) and fix the build before adoption spreads.

**Pitfalls**
- A configuration cache plus many CPU cores can run many `link*` tasks in parallel and overload the machine; tune `org.gradle.workers.max` if CI runners thrash.
- Building a universal framework for every Xcode build instead of the current platform only.
- Letting each team add its own iOS target set, so CI builds five variants of the same module.

**Likely follow-ups**
- *Smaller release binaries?* The experimental `smallBinary` option optimises for size; measure the runtime cost.
- *Release caching?* Kotlin offers opt-in release binary caching properties; check the current docs because the trade-offs change between versions.

</details>

### 12. How would you introduce KMP into an existing pair of native apps and team?

<details>
<summary>Answer</summary>

**In short:** Incrementally and with the iOS team as co-owners, not as consumers. Pick one well-bounded, logic-heavy module with a history of parity bugs, share it behind a small Swift-friendly API, and run it in production for a release or two while measuring bugs, velocity and build cost. Agree on ownership, code review, API design rules and a rollback path before you start. iOS buy-in comes from removing their pain (duplicate work, parity tickets), not from a mandate.

#### A phased plan

```mermaid
flowchart LR
    A["0. Baseline: parity bugs, duplicate work, build times"] --> B["1. Pilot: one module (e.g. pricing or sync)"]
    B --> C["2. Ship behind a flag on both apps"]
    C --> D["3. Review: keep, adjust, or roll back"]
    D --> E["4. Expand: data layer, then shared ViewModels"]
    E --> F["5. Optional: shared UI for selected screens"]
```

| Phase | Done when |
|---|---|
| Pilot module chosen | Clear boundary, few platform APIs, measurable bug history |
| API agreed with iOS engineers | Swift call sites written first, then the Kotlin to match |
| Shipped behind a flag | Old native code path still present for one or two releases |
| Reviewed | Numbers compared against the baseline, decision recorded |

#### Ownership and process

- **Shared module ownership:** a small cross-platform group (Android and iOS engineers) owns `shared/`, with code owners from both sides on every pull request.
- **API review:** the Swift-facing API gets reviewed by an iOS engineer, the same as a public SDK.
- **Contribution path:** iOS engineers can change Kotlin; pair them with Android engineers for the first few changes. Kotlin feels familiar to Swift developers: both have optionals, data-like types, extensions and lambdas.
- **Release coordination:** version the shared module and decide whether both apps must ship a change together.

#### Debugging on iOS

| Need | How |
|---|---|
| Step through Kotlin while running the iOS app | Run and debug the iOS app from IntelliJ IDEA or Android Studio with the Kotlin Multiplatform plugin; Kotlin debugging on iOS is supported |
| Debug from Xcode | Community tooling can add Kotlin breakpoints and syntax support to Xcode; check what your team supports |
| Readable crash reports | Upload the framework's dSYMs with the app's, so Kotlin frames symbolicate |
| Memory and GC | Instruments with Kotlin GC signposts (Q7) |

As of late 2026, JetBrains removed **Swift language support** (editing, highlighting, and navigation within Swift and between Swift and Kotlin) from the KMP IDE plugin, starting with IntelliJ IDEA 2026.3 and the matching Android Studio release, because most iOS developers write Swift in Xcode. Running iOS apps and debugging Kotlin on iOS remain supported. So plan for a workflow where Swift lives in Xcode and Kotlin in IntelliJ IDEA or Android Studio.

#### Addressing common iOS concerns

| Concern | Response |
|---|---|
| "We'll lose control of our app." | UI and platform integration stay native; shared code is co-owned |
| "Swift APIs from Kotlin are ugly." | Facade rules, `@ObjCName`, SKIE or Swift export; API reviewed by iOS |
| "Builds will be slower." | Measured in the pilot; debug-only local builds, remote cache |
| "Debugging is harder." | IDE Kotlin debugging, dSYMs, pairing sessions |
| "What if KMP fails?" | Flag and old code path kept until the review; one module is easy to rewrite |

**Pitfalls**
- Letting Android engineers write the shared module alone and "hand it over". The Swift API will be awkward and the iOS team won't trust it.
- Picking a UI-heavy or platform-heavy first module. You'll spend the pilot on interop instead of proving the value.
- Measuring success by lines shared instead of bugs and delivery time.

**Likely follow-ups**
- *How do you handle a hotfix that only iOS needs?* Release a patch version of the shared module, or fix it in the native layer if it's platform behaviour; don't block on the Android release.
- *What if the iOS team still says no?* Share less: models and API client only, consumed as a binary, and let results make the case.

</details>

---

## Android vs iOS Side by Side

### 13. Compose vs SwiftUI: how do state, updates and navigation compare?

<details>
<summary>Answer</summary>

**In short:** Both are declarative: UI is a function of state, and the framework updates the screen when state changes. Compose tracks reads of snapshot state and **recomposes** the composables that read the changed state, skipping those whose inputs are stable and unchanged. SwiftUI rebuilds lightweight view **values**, compares them against the previous ones using **view identity** (structural position or explicit `id`) and updates only what changed; with `@Observable`, it also tracks which properties each `body` reads. Navigation in both is now state-driven: a back stack you own (Navigation 3 or a `NavController` route stack) vs `NavigationStack(path:)`. (see [SwiftUI Q4](10-swiftui.md) and [SwiftUI Q13](10-swiftui.md))

#### Concepts mapped

| Concept | Jetpack Compose | SwiftUI |
|---|---|---|
| UI unit | `@Composable` function | `View` struct with `body` |
| Local state | `remember { mutableStateOf(x) }` | `@State` |
| Survives config change / recreation | `rememberSaveable` | `@SceneStorage` for per-scene UI state |
| Pass state down, events up | Value + lambda (state hoisting) | Value + closure, or `@Binding` |
| Observable model | `StateFlow` collected with `collectAsStateWithLifecycle()` | `@Observable` class |
| Implicit dependencies | `CompositionLocal` | `@Environment` |
| Side effects | `LaunchedEffect`, `DisposableEffect` | `.task`, `.onAppear`, `.onChange` |
| List identity | `key = { it.id }` in lazy lists | `Identifiable` / `id:` in `ForEach` |
| What gets redrawn | Composables that read changed state (recomposition, with skipping) | Views whose inputs or tracked properties changed (identity + diffing) |
| Common performance trap | Unstable parameters defeating skipping | Unstable identity (`id: \.self` on changing data, `AnyView`) resetting state |

#### Same screen, two frameworks

```kotlin
@Composable
fun Counter(viewModel: CounterViewModel) {
    val count by viewModel.count.collectAsStateWithLifecycle()
    Button(onClick = viewModel::increment) { Text("Tapped $count times") }
}
```

```swift
struct Counter: View {
    @State private var model = CounterModel()      // @Observable class
    var body: some View {
        Button("Tapped \(model.count) times") { model.increment() }
    }
}
```

#### Identity is the subtle part on iOS

In SwiftUI, **identity decides state lifetime**. If a view's identity changes (different branch of an `if`, a new `id`), SwiftUI treats it as a new view and its `@State` resets. Compose has a similar idea (the position in the composition, plus `key`), so a composable moved to a different call site loses its `remember`ed state. Explaining both shows you understand why "my state reset" bugs happen on each platform.

#### Navigation

| | Compose | SwiftUI |
|---|---|---|
| State-driven stack | Navigation 3: a back stack list you own; or Navigation Compose with typed routes | `NavigationStack(path:)` with a `NavigationPath` or typed array |
| Destinations | Entries mapped from keys | `.navigationDestination(for:)` |
| Deep links | Map URI to a back stack | `onOpenURL` → rebuild `path` |
| Save and restore stack | Serializable keys / saved state | `NavigationPath.codable` or a `Codable` array |
| System back | Predictive back gesture | Swipe-back gesture, back button |

```swift
@State private var path: [Route] = []
NavigationStack(path: $path) {
    HomeView(onOpenItem: { path.append(.item($0)) })
        .navigationDestination(for: Route.self) { route in
            switch route { case .item(let id): ItemView(id: id) }
        }
}
```

**Pitfalls**
- Doing work in a composable body or a SwiftUI initialiser. Both can run many times; use effects or `.task`.
- Carrying over Compose habits like passing a whole ViewModel deep into the SwiftUI tree; inject via `@Environment` or pass only what a view needs.
- Assuming SwiftUI `body` runs once per state change for the whole screen. It's per view, and only for tracked dependencies.

**Likely follow-ups**
- *What is a "backwards write"?* Writing state that was already read in the same composition; it causes repeated recomposition. SwiftUI warns about modifying state during view updates.
- *Modifier order?* Matters in both: modifiers wrap what comes before them.

</details>

### 14. How do Kotlin coroutines compare with Swift concurrency?

<details>
<summary>Answer</summary>

**In short:** Both give you `suspend`/`async` functions, structured concurrency and **cooperative cancellation**. Coroutines choose threads with **dispatchers** (`Dispatchers.Main`, `IO`, `Default`) and protect state by confining it; Swift uses **actors** for isolation, `@MainActor` for UI, and the compiler checks data-race safety with `Sendable` in Swift 6. Streams map from `Flow`/`StateFlow` to `AsyncSequence`/`AsyncStream`, with Combine and `@Observable` covering what `StateFlow` does for UI. (see [Swift Concurrency Q4](05-swift-concurrency.md) and [Swift Concurrency Q6](05-swift-concurrency.md))

#### Concepts mapped

| Concept | Kotlin coroutines | Swift concurrency |
|---|---|---|
| Async function | `suspend fun load(): User` | `func load() async throws -> User` |
| Start from non-async code | `scope.launch { }` | `Task { }` |
| Run in parallel, wait for both | `coroutineScope { async {}; async {} }` | `async let a = ...; async let b = ...` |
| Dynamic number of children | `coroutineScope` + `map { async { } }.awaitAll()` | `withTaskGroup` / `withThrowingTaskGroup` |
| Fire-and-forget outside structure | `GlobalScope` (avoid) / an app-level scope | `Task.detached` (avoid) / a long-lived owner |
| Scope tied to UI | `viewModelScope`, `lifecycleScope` | SwiftUI `.task` modifier, a model owning `Task`s |
| UI thread | `Dispatchers.Main` / `withContext(Dispatchers.Main)` | `@MainActor` |
| Background work | `withContext(Dispatchers.IO / Default)` | Non-isolated or `@concurrent` functions, or a custom actor |
| Protect shared mutable state | Confinement, `Mutex`, atomics | `actor` |
| Compile-time race checks | None built in | `Sendable` checking, Swift 6 language mode |
| Cancellation | `job.cancel()`; checked at suspension points, `ensureActive()` | `task.cancel()`; `Task.checkCancellation()`, `Task.isCancelled` |
| Cancellation signal | `CancellationException` (must be rethrown) | `CancellationError` (or a partial result) |
| Timeout | `withTimeout` | Race a sleep in a task group, or an API's own timeout |
| Callback bridge | `suspendCancellableCoroutine` | `withCheckedThrowingContinuation` |
| Cold stream | `Flow` | `AsyncSequence` / `AsyncStream` |
| Hot state | `StateFlow` | `@Observable` property, `CurrentValueSubject` (Combine) |

#### Cancellation side by side

```kotlin
viewModelScope.launch {
    val user = repo.load()            // suspends; cancelled if the ViewModel is cleared
    _state.value = UiState.Ready(user)
}
```

```swift
.task(id: userID) {                   // cancelled when the view disappears or userID changes
    do {
        let user = try await repo.load(userID)
        model.state = .ready(user)
    } catch is CancellationError {
        // expected; do nothing
    } catch {
        model.state = .failed(error)
    }
}
```

Both are **cooperative**: a tight CPU loop that never checks keeps running after cancellation in either language.

#### Where the models really differ

- **Isolation vs confinement.** An actor serialises access to its state and can **re-enter** at every `await`, so state may change across a suspension point. Coroutines don't have actors; you get similar guarantees by confining state to one dispatcher or using a `Mutex`.
- **Who checks races.** Swift 6 rejects many data races at compile time; Kotlin relies on discipline and code review.
- **Where code runs by default.** Since Swift 6.2, a module can opt into main-actor isolation by default, and non-isolated `async` functions can run in the caller's context, with `@concurrent` to explicitly move work off the actor. On Kotlin, a coroutine runs on whatever dispatcher its scope or `withContext` specifies; libraries should be main-safe.

**Pitfalls**
- Swallowing `CancellationException` in Kotlin `catch (e: Exception)` blocks, or treating `CancellationError` as a user-facing failure in Swift.
- Assuming an actor method is atomic across `await` calls.
- Using `Task.detached` or `GlobalScope` to "fix" a lifecycle problem; both lose structured cancellation.

**Likely follow-ups**
- *`Flow` vs Combine?* Combine is Apple's older reactive framework; for new code `AsyncSequence` plus `@Observable` cover most cases, and Combine remains for operator-heavy pipelines.
- *What is `Sendable`?* A marker that a value is safe to pass across concurrency domains; the compiler checks it.

</details>

### 15. Jetpack ViewModel vs an `@Observable` model, and how do the app lifecycles compare?

<details>
<summary>Answer</summary>

**In short:** A Jetpack **ViewModel** is a lifecycle-aware holder that survives configuration changes, gives you `viewModelScope`, and is cleared when its owner (screen, back-stack entry) goes away for good. iOS has no configuration-change recreation, so an **`@Observable` class** is just a plain object whose lifetime is whoever owns it, typically `@State` in the view that creates it. App lifecycles also differ: Android has activities with their own lifecycle inside a process the system may kill; iOS has an app and scenes moving through active, inactive and background. (see [SwiftUI Q8](10-swiftui.md) and [Fundamentals Q1](08-ios-fundamentals.md))

#### State holders compared

| | Jetpack ViewModel | `@Observable` model |
|---|---|---|
| Why it exists | Survive rotation and other configuration changes | Make a reference type observable by SwiftUI |
| Lifetime | Scoped to `ViewModelStoreOwner` (activity, fragment, nav entry) | Whoever holds it (`@State`, parent, environment) |
| Async scope | `viewModelScope`, cancelled in `onCleared()` | `Task`s you store and cancel, or the view's `.task` |
| Exposing state | `StateFlow` | Plain stored properties; observation is tracked per property |
| Survives process death | Only what's in `SavedStateHandle` | Nothing by itself; use `@SceneStorage` or persistence |
| Creation | `viewModel()`, `hiltViewModel()`, factories | `@State private var model = Model()` or injected |
| Multiplatform | Jetpack ViewModel supports KMP | iOS only |

```kotlin
class SearchViewModel(private val repo: SearchRepository, handle: SavedStateHandle) : ViewModel() {
    val query = handle.getStateFlow("q", "")
    val results = query.debounce(300).mapLatest { repo.search(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), emptyList())
}
```

```swift
@Observable @MainActor
final class SearchModel {
    var query = ""
    private(set) var results: [Item] = []
    private let repo: SearchRepository
    init(repo: SearchRepository) { self.repo = repo }

    func search() async {
        try? await Task.sleep(for: .milliseconds(300))     // debounce: cancelled by .task(id:)
        guard !Task.isCancelled else { return }
        results = (try? await repo.search(query)) ?? []
    }
}
// In the view: .task(id: model.query) { await model.search() }
```

With KMP, the same shared ViewModel can drive both. Swift can't call the protected `onCleared()`, so the usual pattern is an `@Observable` wrapper that keeps the ViewModel in a `ViewModelStore` (part of the KMP Lifecycle library) and calls `store.clear()` from `deinit` or when the screen goes away; that cancels `viewModelScope`.

#### App lifecycles compared

| Moment | Android | iOS |
|---|---|---|
| Visible and interactive | Activity `RESUMED` | Scene `active` |
| Partly obscured / interrupted | `STARTED` (paused, e.g. a transparent or dialog-style activity on top) | `inactive` (app switcher, Control Center or Notification Center pulled down, a full-screen incoming call) |
| Not visible | `CREATED` (stopped) | `background`, then usually suspended within seconds |
| Configuration change | Activity recreated (unless handled) | No recreation; size classes and traits change in place |
| App-wide signal | `ProcessLifecycleOwner` | `ScenePhase` at app level, `UIApplication` notifications |
| Killed while in background | Process death, any time | Termination of a suspended app, any time |

```swift
@Environment(\.scenePhase) private var phase
// .onChange(of: phase) { _, new in if new == .background { save() } }
```

**Pitfalls**
- Recreating an `@Observable` model in a view initialiser (`let model = Model()` in `init`). It's rebuilt on every parent update; hold it in `@State` or inject it.
- Porting `onCleared` logic to iOS and expecting it to run on its own. Something must own and cancel the work.
- Assuming an iOS app keeps running in the background like an Android app with a foreground service. It's suspended unless it uses a background mode or task (Q17).

**Likely follow-ups**
- *Why doesn't iOS need ViewModels to survive rotation?* Rotation doesn't destroy view controllers or SwiftUI state; only the layout changes.
- *Is MVVM still needed in SwiftUI?* Often a model per screen is still useful for testable logic, but trivial screens can use `@State` directly.

</details>

### 16. Process death and `SavedStateHandle` vs iOS app termination and state restoration?

<details>
<summary>Answer</summary>

**In short:** On both platforms the OS can kill a backgrounded app to reclaim memory, and the user expects to return to where they were. Android formalises this: it keeps the task and back stack, recreates activities and fragments, and hands back the `Bundle`s and `SavedStateHandle` values you saved. iOS relaunches the app from scratch; you restore UI state yourself through scene state restoration (`NSUserActivity`, `@SceneStorage`, a `Codable` navigation path). On both, real data belongs in persistent storage, not in saved UI state. (see [Fundamentals Q15](08-ios-fundamentals.md))

#### What survives

| Kind of state | Android | iOS |
|---|---|---|
| Rotation / configuration change | ViewModel, `rememberSaveable` | Everything (no recreation) |
| Back stack after the process is killed | Restored by the system | Not restored automatically; rebuild from saved path |
| Small UI state (selected tab, query, scroll) | `SavedStateHandle`, `rememberSaveable`, `onSaveInstanceState` (`Bundle`, size-limited) | `@SceneStorage`, `NSUserActivity` user info |
| User data (drafts, cart, documents) | Database / DataStore / files | SwiftData / Core Data / files |
| User force-quits the app | Saved instance state discarded (swipe away from recents ends the task) | Restoration data discarded |
| After a crash | Saved state not reliably restored | Restoration data discarded |

#### Same feature, two implementations

```kotlin
class EditorViewModel(private val handle: SavedStateHandle, private val drafts: DraftDao) : ViewModel() {
    val selectedTab = handle.getStateFlow("tab", 0)          // tiny UI state: survives process death
    fun selectTab(i: Int) { handle["tab"] = i }
    fun onTextChanged(text: String) = viewModelScope.launch { drafts.save(text) }  // real data: database
}
```

```swift
struct EditorView: View {
    @SceneStorage("editor.tab") private var tab = 0          // tiny UI state per scene
    @Environment(DraftStore.self) private var drafts          // real data: persistent store
    var body: some View {
        TabView(selection: $tab) { /* ... */ }
            .onChange(of: drafts.text) { _, new in drafts.scheduleSave(new) }
    }
}
```

#### How to test it

| Android | iOS |
|---|---|
| Enable "Don't keep activities" for activity recreation | Background the app, then stop it from Xcode (don't swipe it away) and relaunch |
| `adb shell am kill <package>` with the app in the background for real process death | Check that `@SceneStorage` and restoration activity rebuild the screen |
| Instrumented test with `ActivityScenario.recreate()` for recreation | UI test that terminates and relaunches the app |

#### Designing for both in a shared codebase

- Keep restorable UI state as **small, serialisable keys** (IDs, tab index, query) that both platforms can store their own way.
- Put the source of truth for content in the **shared data layer** so either app can reload it after a cold start.
- Make deep-link handling and restoration share one "build the screen stack from IDs" path; then restoration is just another deep link.

**Pitfalls**
- Storing large objects in a `Bundle` (`TransactionTooLargeException`) or whole models in `NSUserActivity`.
- Assuming the Android ViewModel survives process death. Only `SavedStateHandle` contents do.
- Restoring to a screen whose item was deleted while the app was dead. Validate and fall back to a parent screen on both platforms.

**Likely follow-ups**
- *Why does iOS discard restoration data after a force-quit?* A force-quit signals the user wants a fresh start; the same reasoning applies when Android clears the task.
- *How do you restore navigation in Compose?* Serializable route keys in the saved back stack, or a saved list for Navigation 3.

</details>

### 17. How do background work and push notifications differ between Android and iOS?

<details>
<summary>Answer</summary>

**In short:** Android lets you schedule deferrable, guaranteed work with **WorkManager** and run user-visible long work in a **foreground service** of a declared type. iOS suspends apps shortly after they leave the screen; you get system-scheduled **BGTaskScheduler** tasks (short refresh, longer processing, and since iOS 26 user-started continued processing with system progress UI), specific **background modes** (audio, location, VoIP and so on) and background `URLSession` transfers. Push uses **FCM** on Android and **APNs** on iOS (FCM can relay to APNs), and both platforms now require the user to grant notification permission. (see [Background Q2](15-background-notifications.md) and [Background Q5](15-background-notifications.md))

#### Background work mapped

| Need | Android | iOS |
|---|---|---|
| Deferrable work that must eventually run (sync, upload logs) | WorkManager with constraints; periodic work minimum 15 minutes | `BGAppRefreshTask` (short) or `BGProcessingTask` (longer, can require power/network); the system decides when |
| User-started long job (export a video, big upload) | Foreground service with a type and a notification, or expedited/long-running WorkManager work | `BGContinuedProcessingTask` (iOS 26+): starts in the foreground from a user action, the system shows its progress, user can cancel |
| Finish a task after the user leaves | Keep work in WorkManager; it survives process death | `beginBackgroundTask` for a short extra window |
| Large downloads and uploads | WorkManager or DownloadManager | Background `URLSession` (continues while the app is suspended or terminated by the system) |
| Continuous audio, navigation, calls | Foreground service types (`mediaPlayback`, `location`, `phoneCall`) | Background modes (audio, location, VoIP via PushKit + CallKit) |
| Exact time | Exact alarms (restricted, needs permission) | Local notifications; no arbitrary exact background execution |
| Survives reboot | WorkManager reschedules | System reschedules registered tasks |

Recent Android limits to mention: apps targeting Android 14+ must declare a foreground service **type**, and on Android 15+ `dataSync` and `mediaProcessing` foreground services get about **6 hours per 24 hours** in the background before `Service.onTimeout()` is called and the service must stop.

```kotlin
val sync = PeriodicWorkRequestBuilder<SyncWorker>(6, TimeUnit.HOURS)
    .setConstraints(Constraints(requiredNetworkType = NetworkType.UNMETERED))
    .build()
WorkManager.getInstance(context).enqueueUniquePeriodicWork("sync", ExistingPeriodicWorkPolicy.KEEP, sync)
```

```swift
// Registered at launch; identifier also listed in BGTaskSchedulerPermittedIdentifiers (Info.plist)
BGTaskScheduler.shared.register(forTaskWithIdentifier: "com.example.sync", using: nil) { task in
    let work = Task {
        await SyncEngine.shared.run()
        task.setTaskCompleted(success: !Task.isCancelled)    // always report completion
    }
    task.expirationHandler = { work.cancel() }                // the system can stop you at any time
}
let request = BGAppRefreshTaskRequest(identifier: "com.example.sync")
request.earliestBeginDate = .now.addingTimeInterval(6 * 3600)  // a hint, not a schedule
try? BGTaskScheduler.shared.submit(request)
```

#### Push mapped

| | Android (FCM) | iOS (APNs) |
|---|---|---|
| Token | FCM registration token | APNs device token (or FCM token that maps to it) |
| Visible notification | Notification message, or data message you turn into a notification | Alert push with `aps.alert` |
| Silent / data push | Data message handled in `FirebaseMessagingService` | Background push (`content-available: 1`, low priority), throttled by the system |
| Priority | High vs normal priority | `apns-priority` 10 vs 5 |
| Modify before display | Build the notification yourself from data | Notification Service Extension (`mutable-content`) |
| Grouping and importance | Notification channels (user-controllable per channel) | Categories, thread IDs, interruption levels |
| Permission | `POST_NOTIFICATIONS` runtime permission on Android 13+ | `UNUserNotificationCenter.requestAuthorization`; provisional authorisation delivers quietly first |

**Pitfalls**
- Relying on silent pushes or background refresh to keep data fresh on iOS. They're opportunistic; design for fetch-on-open.
- Using a foreground service for work WorkManager can do; it costs battery, needs a notification and is subject to type rules.
- Asking for notification permission on first launch with no context on either platform; ask when the user does something that benefits.

**Likely follow-ups**
- *What happens to iOS background work if the user swipes the app away?* iOS treats a force-quit as "the user wants this stopped": the app isn't launched for background refresh or silent pushes until the user opens it again. Android's closest equivalent is a force-stop from Settings, which also cancels scheduled work and blocks pushes until the next launch.
- *Why didn't my Android push arrive on some devices?* Battery optimisation, a force-stopped app, or normal-priority messages delayed by Doze.

</details>

### 18. How do permissions, local storage and dependency injection compare?

<details>
<summary>Answer</summary>

**In short:** **Permissions:** Android has install-time, runtime and special permissions with a rationale flow and "don't ask again" after repeated denials; iOS shows each system prompt once, requires a purpose string in `Info.plist`, and after that only Settings can change it. **Storage:** Room/SQLite and DataStore map to SwiftData/Core Data and `UserDefaults`, and Keystore-based encryption maps to the Keychain. **DI:** Android commonly uses Hilt (compile-time, Dagger-based); iOS mostly uses constructor injection with a composition root plus SwiftUI's `Environment`, sometimes with a small library. (see [Security Q12](18-security-privacy.md), [Persistence Q1](14-data-persistence.md) and [DI Q4](12-dependency-injection-modularization.md))

#### Permissions

| | Android | iOS |
|---|---|---|
| Declaration | `<uses-permission>` in the manifest | Purpose string (`NS...UsageDescription`) in `Info.plist`; missing it crashes on use |
| Asking | `ActivityResultContracts.RequestPermission` | Framework-specific API (`CLLocationManager`, `AVCaptureDevice`, ...) |
| Explain first | `shouldShowRequestPermissionRationale` | Your own pre-prompt screen; the system prompt appears only once |
| After denial | Can ask again; after repeated denials the system stops showing the dialog | Only Settings (deep link with `UIApplication.openSettingsURLString`) |
| Location | Approximate vs precise; background location as a separate step | When In Use vs Always; precise toggle |
| Photos | Photo Picker without any permission | `PhotosPicker` / `PHPickerViewController` without permission; limited library access |
| Tracking | No system prompt for the advertising ID | App Tracking Transparency prompt required |
| Temporary grants | One-time permissions (location, camera, mic) | "Allow Once" for location |

#### Storage

| Need | Android | iOS |
|---|---|---|
| Relational data | Room (SQLite) | SwiftData, Core Data, or SQLite libraries |
| Small preferences | DataStore (Preferences) | `UserDefaults` / `@AppStorage` |
| Typed settings object | Proto or typed DataStore | `Codable` in a file or `UserDefaults` |
| Secrets | Key in Android Keystore, ciphertext in DataStore/file (`EncryptedSharedPreferences` is deprecated) | Keychain (with an accessibility class such as after-first-unlock) |
| Files | Internal storage (`filesDir`, `cacheDir`) | Sandbox: Application Support, Documents, Caches |
| Backup | Auto Backup with include/exclude rules | iCloud device backup; exclude with `isExcludedFromBackup` |
| Shared with widgets/extensions | Same app process or a `ContentProvider` | App Group container |
| Shared via KMP | Room KMP, SQLDelight, DataStore | Same libraries through the shared module |

A detail iOS engineers mention: Keychain items can outlive an app reinstall, so "first launch after install" logic sometimes clears stale tokens.

#### Dependency injection

```kotlin
@HiltViewModel
class OrdersViewModel @Inject constructor(private val repo: OrdersRepository) : ViewModel()

@Module @InstallIn(SingletonComponent::class)
abstract class DataModule {
    @Binds abstract fun bindOrders(impl: OrdersRepositoryImpl): OrdersRepository
}
```

```swift
// Composition root: build the graph once at app start
@main struct ShopApp: App {
    private let orders: OrdersRepository = LiveOrdersRepository(api: .live)
    var body: some Scene {
        WindowGroup { OrdersView(model: OrdersModel(repo: orders)) }
    }
}
```

| | Android (Hilt) | iOS (typical) |
|---|---|---|
| Graph | Generated at compile time from annotations | Written by hand at a composition root |
| Scopes | Components tied to Application, Activity, ViewModel | Object lifetimes you choose (app, scene, screen) |
| UI injection | `hiltViewModel()` | `@Environment`, initialiser parameters |
| Testing | Replace modules with test modules | Pass fakes through initialisers or environment |
| Shared code | Hilt can't be used in `commonMain`; use Koin or manual DI there | Swift side receives shared objects from a Kotlin factory or builds them itself |

**Pitfalls**
- Copying Android's "ask, then ask again" flow to iOS; you only get one system prompt.
- Storing tokens in `UserDefaults` or plain DataStore.
- Porting a Dagger-style graph to Swift with heavy service locators; iOS teams usually prefer explicit initialisers.

**Likely follow-ups**
- *How do you keep permission UX consistent?* Same trigger moment and pre-prompt copy in both apps, platform-specific recovery (rationale vs Settings).
- *Where does DI live in a KMP app?* Shared modules expose factories or a Koin module; each app wires platform implementations at start-up.

</details>

### 19. How do release and distribution compare between Google Play and the App Store?

<details>
<summary>Answer</summary>

**In short:** Google Play has **internal, closed and open testing tracks** and a production **staged rollout** that you raise by percentage and can halt. The App Store uses **TestFlight** for betas (up to 100 internal and 10,000 external testers, builds available for 90 days) and an optional **phased release** that spreads automatic updates over seven days and can be paused. Every App Store release goes through App Review. Neither store can roll a version back: you ship a new build with a higher version code or build number. (see [Build & Release Q9](19-xcode-build-release.md) and [Build & Release Q7](19-xcode-build-release.md))

#### Testing and rollout mapped

| | Google Play | App Store |
|---|---|---|
| Fast team builds | Internal testing track (up to 100 testers) | TestFlight internal testers (up to 100 App Store Connect users) |
| Wider beta | Closed testing (email lists, Google Groups), open testing | TestFlight external testers (up to 10,000; invite or public link) |
| Beta review | Testing releases can be reviewed too; check the Play Console for each track | First build for external testers goes to beta review |
| Beta build lifetime | Stays on the track until replaced | 90 days |
| Gradual production release | Staged rollout: you choose and raise the percentage; halt stops new users getting it | Phased release: 1%, 2%, 5%, 10%, 20%, 50%, 100% over 7 days, for automatic updates only |
| Pausing | Halt, then resume (same users) | Pause for up to 30 days in total, any number of times |
| Who gets it early | Random sample of users | Random sample of users with automatic updates; anyone can update manually |
| Roll back | Not possible; ship a higher `versionCode` | Not possible; ship a new build (can request expedited review) |
| Forced update | Play In-App Updates API (immediate or flexible) | No system API; check a minimum version from your backend or remote config |
| Version fields | `versionName` + increasing `versionCode` | Version (`CFBundleShortVersionString`) + build number |

New personal developer accounts on Play also have to complete a closed test with a minimum number of testers before getting production access; check the current numbers in the Play Console Help.

#### A coordinated release train

```mermaid
flowchart LR
    F["Feature complete behind flag (both apps)"] --> B["Release branch cut, same week"]
    B --> T["Play internal track + TestFlight internal"]
    T --> E["Closed testing + TestFlight external"]
    E --> S["Play staged rollout 1-5% + App Store phased release"]
    S --> M["Watch crash-free rate, ANRs/hangs, key funnels per platform"]
    M -->|healthy| U["Raise rollout, then turn the flag on for both"]
    M -->|problem| H["Halt / pause, fix, ship new build"]
```

Release review times differ and aren't guaranteed, so for a launch date both apps should be in the stores well before the date with the feature behind a **remote flag**; the "launch" is a flag flip, not a store submission.

**Pitfalls**
- Expecting phased release to protect every user. Anyone can download the update manually from the App Store, and it only staggers automatic updates.
- Halting a Play rollout and thinking affected users are rolled back; they keep the version they have.
- Shipping a server change that only the newest app version understands; old versions stay in use for months on both platforms.

**Likely follow-ups**
- *How do you hotfix a bad release?* Halt or pause the rollout, turn off the feature flag if there is one, then ship a fixed build; on iOS request an expedited review if it's critical.
- *What metrics gate a rollout?* Crash-free users, ANR rate (Android) and hang rate (iOS), plus the feature's own business metric, compared per platform and version.

</details>

### 20. How do you keep two native apps aligned when building one feature on both?

<details>
<summary>Answer</summary>

**In short:** Treat the feature as one product with two implementations. Agree on **one spec** with acceptance criteria and explicit, intentional platform differences; **one API contract** both apps generate code from; **one set of design tokens** exported to Compose and SwiftUI; **one analytics tracking plan** with the same event names and properties; **one set of flag keys**; and a **coordinated release** where the feature ships dark on both and turns on together. Then check parity continuously instead of at the end. KMP can remove some of this work, but the process matters even without it.

#### What to share, and how

| Artefact | Single source | How each app consumes it | How drift is caught |
|---|---|---|---|
| Product spec | One document with acceptance criteria per state, plus a "platform differences" section | Both teams estimate from the same doc | Spec review with both leads before work starts |
| API contract | OpenAPI or GraphQL schema | Generated Kotlin and Swift clients (or one KMP client) | Contract tests in CI; breaking-change checks on the schema |
| Design | Design tokens (colour, type, spacing, radius) in a neutral format | Generated Compose theme and SwiftUI constants | Screenshot tests on both, design review on both |
| Copy | One string source keyed per feature | Exported to Android resources and String Catalogs | Missing-key checks in CI |
| Analytics | Tracking plan (event, properties, types) | Generated typed event functions per platform | Schema validation in the pipeline; per-platform dashboards |
| Feature flags | One flag key and targeting rules | Same key read by both apps | Flag audit before launch |
| Business rules | Shared spec, or shared KMP module | Implemented once if shared | Shared test cases (same inputs, same expected outputs) |

#### Analytics parity, concretely

```yaml
# tracking-plan/checkout.yaml (single source)
checkout_completed:
  properties:
    order_value_minor: integer   # money in minor units on both platforms
    item_count: integer
    payment_method: enum[card, wallet, cash]
```

```kotlin
// Generated for Android (signature only)
fun Analytics.checkoutCompleted(orderValueMinor: Long, itemCount: Int, paymentMethod: PaymentMethod)
```

```swift
// Generated for iOS (signature only)
extension Analytics { func checkoutCompleted(orderValueMinor: Int, itemCount: Int, paymentMethod: PaymentMethod) }
```

Generated, typed functions mean a renamed property breaks the build instead of silently splitting a funnel into "Android" and "iOS" versions.

#### Working rhythm

```mermaid
flowchart LR
    S["Joint kickoff: spec, API, tokens, events"] --> P["Parallel build behind one flag"]
    P --> D["Weekly cross-platform demo on both devices"]
    D --> Q["Shared QA checklist from acceptance criteria"]
    Q --> R["Coordinated release, flag on together"]
    R --> M["Compare metrics per platform"]
```

- **Pair the leads.** One engineer per platform owns the feature; they review each other's pull requests for behaviour, not syntax.
- **Decide platform differences on purpose.** Example: a date picker uses each platform's native control; the validation rules and error copy stay identical.
- **One QA checklist** generated from acceptance criteria, run on both apps, including accessibility and offline states.
- **Same edge cases in tests.** Keep a table of inputs and expected outputs (prices, date boundaries, validation) that both test suites, or one shared KMP test, run.

#### A short example

An invented scenario: a ride-hailing app adds tipping. The spec lists tip presets, a custom-amount rule (max 50% of fare, rounded to the currency's minor unit), and analytics events. The API exposes `/tips` from an OpenAPI schema. Both apps build behind `tips_enabled`. The shared rule table catches that iOS rounded custom tips with banker's rounding while Android rounded half up, before release. The team later moves the tip calculator into a shared KMP module, so the rule is implemented once.

**Pitfalls**
- Letting one platform "go first" and the other copy it from screenshots; differences then come from guesswork.
- Parity checked only at the end, when fixing differences means reworking finished screens.
- Hand-written analytics on each side; the funnel breaks silently when one name differs.

**Likely follow-ups**
- *When is it fine to ship on one platform first?* When a platform API forces it (a new OS feature) or for an experiment, as an explicit product decision with a date for the other platform.
- *How does KMP change this?* Rules, API client and analytics wrappers can be shared code, so fewer artefacts need generators; UI, copy and design tokens still need the same discipline.

</details>

---

[⬅ Previous: Product Sense & Metrics](28-product-sense-metrics.md) · [⬅ Back to index](../README.md)
