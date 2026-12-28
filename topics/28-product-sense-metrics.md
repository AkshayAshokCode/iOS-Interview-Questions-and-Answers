# Product Sense & Metrics

[⬅ Back to index](../README.md)

Covers: defining success (goal, primary, input and guardrail metrics, north star), HEART and AARRR, funnels and drop-off, retention cohorts and stickiness, event schemas and data quality, privacy and consent effects on data, designing mobile A/B tests, reading results and common statistical traps, staged rollouts vs experiments, quality guardrails and store thresholds, debugging a metric drop, measuring the impact of performance work, prioritisation and scope trade-offs, "how would you improve" questions, deciding what not to build.

---

## Defining Success

### 1. How do you define success for a new mobile feature before you build it?

<details>
<summary>Answer</summary>

**In short:** Start from the user problem and the business goal, then pick **one primary metric** that moves if the feature works, a few **input metrics** that explain why it moved, and **guardrail metrics** that must not get worse (crashes, latency, uninstalls, revenue). Tie it to the company's **north star** so the team can explain why this feature matters. Write the targets down before launch so the result can't be argued into success afterwards.

#### The layers

| Layer | Question it answers | Example: "save for later" in a shopping app |
|---|---|---|
| **Goal** | What user or business outcome do we want? | Fewer lost purchases from users who aren't ready to buy yet |
| **North star** | What single number reflects long-term value for the whole product? | Weekly purchasing users |
| **Primary metric** | Did this feature achieve its goal? | Purchase conversion within 14 days among users who viewed a product |
| **Input (driver) metrics** | Which behaviours lead to the primary metric? | % of product views that tap "save", % of saved items revisited, saved-item purchase rate |
| **Guardrail metrics** | What must not get worse? | Crash-free users, product page load time, cart abandonment, notification opt-outs |
| **Counter metric** | Could we "win" in a bad way? | Purchases moved from cart to saved list (cannibalisation, not new purchases) |

#### How to pick a good primary metric

- **Sensitive:** it actually moves in the time you can run a test. "Annual revenue" is too slow; "14-day conversion" is usable.
- **Attributable:** the feature can plausibly change it. App-wide daily active users (DAU) is usually too noisy for one small feature.
- **Hard to game:** "taps on the save button" goes up if you make the button bigger, without anyone buying more. Measure the outcome, keep taps as an input metric.
- **Defined precisely:** numerator, denominator, time window, and who is counted. "Conversion" without a denominator starts arguments later.

#### Write a one-page metric spec

```text
Feature:          Save for later
Hypothesis:       Users who aren't ready to buy will return and purchase if
                  they can save items, raising 14-day purchase conversion.
Primary metric:   Users with >= 1 purchase within 14 days of first product view
                  / users with >= 1 product view           (target: +2% relative)
Input metrics:    save rate, saved-list visits per user, purchases from saved list
Guardrails:       crash-free users (no drop > 0.1 pt), product page P90 (90th-percentile) load time
                  (no increase > 50 ms), cart conversion (no significant drop)
Decision rule:    ship if primary improves and no guardrail is significantly worse
```

#### Where the engineer adds value

Product managers usually own the goal; engineers make the metrics **measurable and trustworthy**. That means naming the exact events needed, spotting metrics the client can't observe (for example a purchase completed on the web), and adding performance and stability guardrails that a PM may forget.

**Pitfalls**
- Choosing the metric after seeing the data. Whatever moved becomes "the goal", which is how teams fool themselves.
- Only measuring usage of the new feature. High usage can coexist with no change in the outcome the business cares about.
- No guardrails, so a feature that slows down the home screen ships because its own metric looks good.

**Likely follow-ups**
- *What is a north star metric?* One metric that best captures the value users get from the product (for example nights booked, messages sent, weekly listeners). Teams use it to align priorities, but individual features rarely move it measurably on their own, which is why input metrics exist.
- *What if the goal can't be measured in the app?* Join client events with server or warehouse data (orders, support tickets) on a user ID, or use a proxy metric and say clearly that it is a proxy.

</details>

### 2. What are the HEART and AARRR frameworks, and when do they help?

<details>
<summary>Answer</summary>

**In short:** **HEART** (Happiness, Engagement, Adoption, Retention, Task success) comes from Google's 2010 CHI paper on user-centred metrics and is good for measuring the **user experience of a feature or product area**, using a Goals → Signals → Metrics process. **AARRR** ("pirate metrics": Acquisition, Activation, Retention, Referral, Revenue) describes the **customer lifecycle of the whole product** and is good for growth questions. Use them as checklists so you don't miss a dimension, not as forms to fill in.

#### HEART

| Category | Meaning | Mobile example (offline downloads in a podcast app) |
|---|---|---|
| **Happiness** | Attitude: satisfaction, perceived ease | In-app survey score, rating prompts answered, review sentiment |
| **Engagement** | Depth and frequency of use | Downloaded episodes played per user per week |
| **Adoption** | New users of the feature | % of weekly active users who download at least one episode |
| **Retention** | Users who keep using it | % of adopters still downloading 4 weeks later |
| **Task success** | Efficiency, effectiveness, errors | Download success rate, time to start playback offline |

**Goals → Signals → Metrics:** for each category you care about, write the goal ("people can listen without a connection"), the signal that shows it (a download completes and is played offline), then the metric (offline plays per adopter per week). You rarely need all five categories; pick the two or three that match the feature.

#### AARRR

```mermaid
flowchart LR
    A["Acquisition: store visit, install"] --> B["Activation: first key action"]
    B --> C["Retention: comes back"]
    C --> D["Referral: invites others"]
    C --> E["Revenue: pays"]
```

| Stage | Typical mobile metric |
|---|---|
| Acquisition | Store listing conversion (page view to install), installs by channel |
| Activation | % of new installs reaching the "aha" action (first playlist, first order) in their first session or day |
| Retention | D1 / D7 / D30 retention, weekly active users |
| Referral | Invites sent per user, installs from invites |
| Revenue | Trial-to-paid conversion, average revenue per user |

#### When each helps

| Situation | Better fit |
|---|---|
| "How do we know the new editor is a good experience?" | HEART (task success, happiness) |
| "Where is our growth leaking?" | AARRR (find the weakest stage) |
| Choosing guardrails | HEART's task success and happiness make good guardrails for growth experiments |
| Interview product question | Either, as a structure to say "here are the dimensions, I'd focus on these two because..." |

**Pitfalls**
- Listing every category with a metric each. A dashboard of fifteen numbers drives no decision.
- Treating activation as "signed up". Activation should be the first moment of real value, which you find by checking which early action best predicts retention.
- Using happiness surveys alone; they are biased towards users who answer surveys.

**Likely follow-ups**
- *How do you find the activation event?* Compare early actions of retained and churned users (for example "followed 3 topics in day one") and pick one that is both predictive and something the product can encourage. Correlation is a starting point; confirm with an experiment that pushes users towards it.
- *Where does an engineer use HEART?* Task success metrics (error rates, completion time, crash-free sessions) are often owned by engineering and are the first thing to instrument.

</details>

### 3. What are retention cohorts and DAU/MAU, and how do you read them?

<details>
<summary>Answer</summary>

**In short:** A **cohort** is a group of users who started in the same period (usually install day or week). **Dn retention** is the share of that cohort active on day n after starting (D1, D7, D30). Reading the cohort table shows whether newer cohorts retain better than older ones, which is how you tell if product changes help. **DAU/MAU** ("stickiness") is the average share of monthly users who are active on a given day; it shows how habitual the product is, and only makes sense against how often the product is meant to be used.

#### A cohort table

| Install week | Users | D1 | D7 | D30 |
|---|---|---|---|---|
| Week 1 | 10,000 | 38% | 18% | 9% |
| Week 2 | 11,200 | 39% | 19% | 9% |
| Week 3 (new onboarding) | 10,800 | 44% | 23% | 12% |
| Week 4 | 12,500 | 45% | 23% | (not yet) |

How to read it:
- **Down a column:** are newer cohorts better? Week 3 jumped at every point, which suggests the onboarding change helped (confirm with an experiment, because a marketing campaign could also change who installs).
- **Across a row:** the shape of the curve. A healthy product's curve **flattens** into a plateau; one that keeps falling towards zero has no core of retained users.
- **Recent cohorts are incomplete.** Never compare a D30 you haven't reached yet.

#### Definitions that change the numbers

| Choice | Options | Effect |
|---|---|---|
| Active means | App opened vs meaningful action | "Opened" inflates retention, especially with push notifications |
| Day n means | Exactly day n vs on or after day n (unbounded) | Unbounded retention is always higher |
| Day boundary | 24 h since install vs calendar day in user's time zone | Calendar days make D1 depend on the hour of install |
| Who counts | All installs vs installs that completed sign-up | Changes the denominator a lot |

Always state the definition next to the number.

#### Cohort query sketch

```sql
-- BigQuery-style SQL. D1/D7/D30 retention by install week; "active" = at least one session_start event
WITH installs AS (
  SELECT user_id, DATE(MIN(event_time)) AS install_day
  FROM events WHERE event_name = 'first_open' GROUP BY user_id
),
activity AS (
  SELECT DISTINCT user_id, DATE(event_time) AS active_day
  FROM events WHERE event_name = 'session_start'
)
SELECT DATE_TRUNC(i.install_day, WEEK) AS cohort_week,
       COUNT(DISTINCT i.user_id) AS users,
       COUNT(DISTINCT IF(DATE_DIFF(a.active_day, i.install_day, DAY) = 1,  i.user_id, NULL)) / COUNT(DISTINCT i.user_id) AS d1,
       COUNT(DISTINCT IF(DATE_DIFF(a.active_day, i.install_day, DAY) = 7,  i.user_id, NULL)) / COUNT(DISTINCT i.user_id) AS d7,
       COUNT(DISTINCT IF(DATE_DIFF(a.active_day, i.install_day, DAY) = 30, i.user_id, NULL)) / COUNT(DISTINCT i.user_id) AS d30
FROM installs i LEFT JOIN activity a USING (user_id)
GROUP BY cohort_week ORDER BY cohort_week;
```

#### DAU/MAU

- DAU/MAU of 50% means the average monthly user is active about 15 days a month.
- A messaging app expects a high ratio; a travel-booking app used a few times a year will have a low ratio and still be healthy. Pick the active window that matches natural frequency (weekly actives for a weekly habit).
- It can be gamed: aggressive notifications raise DAU without raising value, so pair it with a quality signal such as notification opt-out rate.

**Pitfalls**
- Comparing retention of cohorts acquired through different channels as if the product changed.
- Mixing devices and accounts. Reinstalls and multi-device users can count as new installs unless you key on a stable account or install identifier.

**Likely follow-ups**
- *Why do cohorts matter more than total active users?* Total actives can grow from marketing spend while every cohort retains worse; cohorts separate acquisition from product quality.
- *What is a "smile" curve?* Retention that dips then rises as lapsed users return, often after a big product improvement or seasonal use.

</details>

### 4. How do you build a funnel for onboarding or checkout and find where users drop off?

<details>
<summary>Answer</summary>

**In short:** Define an ordered list of steps, each tied to one well-defined event, count how many users reach each step within a time window, and look at step-to-step conversion to find the biggest drop. Then **segment** that step (platform, app version, device, country, new vs returning) and combine it with qualitative signals (session replays where allowed, support tickets, error logs) to find out **why**, before proposing a fix and testing it.

#### Example: checkout funnel

| Step | Event | Users | Step conversion | From start |
|---|---|---|---|---|
| 1. Cart viewed | `cart_viewed` | 100,000 | | 100% |
| 2. Checkout started | `checkout_started` | 52,000 | 52% | 52% |
| 3. Address confirmed | `address_confirmed` | 44,000 | 85% | 44% |
| 4. Payment submitted | `payment_submitted` | 30,000 | 68% | 30% |
| 5. Order placed | `order_placed` | 27,600 | 92% | 27.6% |

The biggest controllable drop is step 3 to 4 (68%). Cart to checkout (52%) is large too, but much of it is browsing intent, so it is harder to fix.

#### Drill into the weak step

```mermaid
flowchart TD
    A["Drop at payment step"] --> B["Segment: platform, version, device, country, payment method"]
    B --> C{"Concentrated in one segment?"}
    C -->|"Yes, e.g. one OS version"| D["Likely a bug: check crashes, errors, slow screens"]
    C -->|"No, spread evenly"| E["Likely UX or trust: form length, surprise fees, missing method"]
    D --> F["Fix, then confirm with funnel by version"]
    E --> G["Form a hypothesis, A/B test a change"]
```

Engineering-side signals at a funnel step:
- **Errors and latency:** payment API error rate, P90 time from tap to result, timeouts on slow networks.
- **Client issues:** crashes, ANRs (Android "Application Not Responding" errors) or iOS hangs on that screen, keyboard covering the button, a webview that fails on some devices.
- **Tracking gaps:** an event that fails to fire on one platform creates a fake drop-off. Check event volume by platform first.

#### Funnel design choices

| Choice | Recommendation |
|---|---|
| Ordered or unordered steps | Ordered for checkout; unordered for "did they do all onboarding tasks" |
| Conversion window | Fit the behaviour: minutes for checkout, days for onboarding |
| Counting unit | Users (not events), so retries don't inflate a step |
| Step definition | Prefer server-confirmed events for money steps (order placed) and client events for UI steps |
| Re-entry | Decide whether a user who leaves and returns tomorrow counts as converted |

**Pitfalls**
- Funnels built from events that some app versions don't send; old versions look like they never convert.
- Treating the biggest drop as the best opportunity. Look at size of drop, how much is fixable, and the value of users at that step.
- Optimising one step by moving friction to the next (for example skipping address entry until after payment).

**Likely follow-ups**
- *How do you find the "why" without session replay?* Add events for validation errors and back taps on that screen, look at error codes, read support tickets and reviews mentioning the step, and run a few usability sessions.
- *Who owns the funnel?* Usually product analytics, but engineers own the correctness of its events and often spot client-side causes first.

</details>

## Instrumentation & Data Quality

### 5. How do you design an analytics event schema and tracking plan?

<details>
<summary>Answer</summary>

**In short:** Write a **tracking plan** before coding: every event, when exactly it fires, its properties with types and allowed values, and which metric it feeds. Use one naming convention (for example `object_action` in snake_case: `checkout_started`), keep a small set of shared context properties attached automatically, version the schema, and share one definition between Android, iOS and web so the same funnel works on every platform. The SDK side (queueing, batching, upload) is a separate concern; see [System Design Q7](20-system-design.md).

#### A tracking plan entry

```json
{
  "event": "checkout_started",
  "description": "User tapped Checkout on the cart screen and the checkout screen became visible",
  "fires_when": "checkout screen first frame shown, once per checkout attempt",
  "properties": {
    "cart_value_minor": { "type": "integer", "required": true, "note": "amount in minor units, e.g. cents" },
    "currency":         { "type": "string",  "required": true, "format": "ISO 4217" },
    "item_count":       { "type": "integer", "required": true },
    "entry_point":      { "type": "string",  "enum": ["cart", "buy_now", "saved_list"] }
  },
  "schema_version": 3,
  "owner": "checkout team",
  "feeds": ["checkout funnel", "average order value dashboard"]
}
```

#### Conventions that save pain later

| Rule | Why |
|---|---|
| `object_action`, past tense, snake_case (`item_saved`, `search_performed`) | Sortable, readable, no "Clicked Button 2" |
| Track **intent and outcome** separately (`payment_submitted`, then `payment_succeeded` / `payment_failed` with `error_code`) | Lets you separate UX drop-off from technical failure |
| Enums for categorical values, not free text | Free text fragments into "Cart", "cart", "CART" |
| Money in minor units plus currency | Avoids floating-point and currency mix-ups |
| No personally identifiable information (PII) in event names or properties (emails, phone numbers, free-text search if it can contain them) | Privacy law and store policies; you can't easily delete it later |
| Shared context added by the SDK: app version, build, OS, device class, locale, session ID, experiment assignments | Every analysis needs these; don't rely on each call site |
| Screen views as one event with a `screen_name` property | Avoids hundreds of event names |

#### Versioning and change

- Add a `schema_version` to events (or to the whole payload) and bump it when meaning changes. **Never change the meaning of an existing event silently**; add a new property or a new event, and keep the old one until dashboards move over.
- Old app versions keep sending old schemas for months. Analysts need to know which versions send which shape, so record the version in which each change shipped.
- Generate typed tracking code from the plan (one source of truth producing Kotlin and Swift functions) so call sites can't misspell events or forget required properties:

```kotlin
// Generated from the tracking plan
fun Analytics.checkoutStarted(cartValueMinor: Long, currency: String, itemCount: Int, entryPoint: EntryPoint) =
    track("checkout_started", mapOf("cart_value_minor" to cartValueMinor, "currency" to currency,
        "item_count" to itemCount, "entry_point" to entryPoint.wire))
```

```swift
// Generated from the tracking plan
extension Analytics {
    func checkoutStarted(cartValueMinor: Int, currency: String, itemCount: Int, entryPoint: EntryPoint) {
        track("checkout_started", ["cart_value_minor": cartValueMinor, "currency": currency,
                                   "item_count": itemCount, "entry_point": entryPoint.wire])
    }
}
```

**Pitfalls**
- Events defined differently per platform (Android fires on tap, iOS on screen shown), so platform comparisons are meaningless.
- Tracking everything "just in case": cost, noise, privacy exposure, and nobody trusts a 900-event catalogue.
- Using the same event for two meanings after a redesign.

**Likely follow-ups**
- *Who reviews the tracking plan?* Product, analytics and engineering together, as part of the feature spec; changes go through code review like an API change.
- *Client or server events?* Server events for facts the server knows (orders, payments, subscriptions), client events for UI behaviour and client performance. Join them on a shared user or session ID.

</details>

### 6. How do you make sure analytics data is trustworthy?

<details>
<summary>Answer</summary>

**In short:** Treat analytics like production code: validate events against the schema in debug builds and CI, test that key events fire in UI tests, monitor event volumes per platform and app version for sudden changes, deduplicate with event IDs, handle offline delays and clock skew, and reconcile client counts against a source of truth (orders in the backend, store installs). When numbers look surprising, assume the data is wrong before assuming users changed.

#### Where data goes wrong

| Problem | Typical cause | Check or fix |
|---|---|---|
| Missing events | Event not fired on one platform or code path, SDK not initialised early enough, process killed before flush | Volume per platform/version dashboard; persist before upload |
| Duplicates | Retries after a timeout, event fired in `onResume`/`viewWillAppear` on every return | Event UUID, server-side dedupe; fire on the real trigger |
| Late events | Offline users upload days later | Use event time (with server-corrected clock) for analysis, and let recent days "settle" before reading |
| Wrong values | Units mixed (seconds vs ms), currency missing, enum typos | Schema validation, generated tracking code |
| Bots and internal users | Test devices, QA, employees | Flag internal builds and accounts, exclude them |
| Clock skew | Device clock wrong | Send device time and upload time; server adjusts |
| Sampling | High-volume events sampled on the client | Record the sample rate on the event and weight by it |

#### Layers of defence

```mermaid
flowchart LR
    A["Tracking plan"] --> B["Generated typed API"]
    B --> C["Debug build: validate against schema, log to console"]
    C --> D["UI tests assert key events fire"]
    D --> E["Pipeline: reject or quarantine invalid events"]
    E --> F["Monitoring: volume and null-rate alerts per version"]
    F --> G["Reconcile with backend source of truth"]
```

A simple test that a critical event fires (same idea on both platforms, with a fake analytics sink injected):

```kotlin
@Test fun placingOrder_tracksOrderPlaced() = runTest {
    val analytics = FakeAnalytics()
    val vm = CheckoutViewModel(fakeRepo(success = true), analytics)
    vm.placeOrder()
    assertEquals(listOf("payment_submitted", "order_placed"), analytics.events.map { it.name })
}
```

```swift
func testPlacingOrderTracksOrderPlaced() async {
    let analytics = FakeAnalytics()
    let vm = CheckoutViewModel(repo: FakeRepo(success: true), analytics: analytics)
    await vm.placeOrder()
    XCTAssertEqual(analytics.events.map(\.name), ["payment_submitted", "order_placed"])
}
```

#### Monitoring rules that catch most breaks

- Event count per day by **platform and app version**: a new version with 0 `checkout_started` is a broken event, not a broken checkout.
- Ratio checks: `order_placed` from the client vs orders in the backend should stay within a known band (it will never be exactly 100%, because of ad blockers, consent and offline loss).
- Null-rate per required property.
- Alert on sudden changes, and annotate dashboards with release dates and experiment launches.

**Pitfalls**
- Trusting a dashboard nobody has reconciled against the backend.
- Fixing a tracking bug without marking the date, so the "improvement" shows up as a product win.

**Likely follow-ups**
- *How do you QA events before release?* A debug view of events as they fire (most analytics tools offer one), plus automated checks in UI tests for the few events that drive key metrics.
- *What is an acceptable client-vs-server gap?* It depends on consent rates and offline use; measure it, keep it stable, and investigate when it moves.

</details>

### 7. How do privacy rules and consent (ATT, GDPR, advertising IDs) affect your data and metrics?

<details>
<summary>Answer</summary>

**In short:** Consent and platform privacy rules mean you **don't see every user**, and the users you do see are not a random sample. On iOS, App Tracking Transparency (iOS 14.5+) requires permission to track users across other companies' apps and sites, and without it the advertising identifier (IDFA, Identifier for Advertisers) is all zeros. On Android, a user can delete their advertising ID and apps then get a string of zeros. In regions like the EU, non-essential analytics often needs opt-in consent. Design metrics to work with partial data: use first-party identifiers, server-side truth for key outcomes, and report consent rates alongside the numbers.

ATT itself and privacy manifests are covered in [Security Q14](18-security-privacy.md) and [Security Q15](18-security-privacy.md).

#### What changes in practice

| Rule or control | Effect on data | How to adapt |
|---|---|---|
| **ATT** (iOS) | No IDFA without permission; cross-app tracking and attribution for ads become limited | Use Apple's privacy-preserving ad attribution (AdAttributionKit); measure in-app behaviour with first-party IDs; IDFV (Identifier for Vendor) can be used for analytics across apps from the same vendor, but not to track across other companies |
| **Advertising ID deletion** (Android) | Apps get zeros for users who deleted it | Use App Set ID for analytics and fraud prevention, not the advertising ID |
| **GDPR / ePrivacy-style consent** | Users who decline are invisible to non-essential analytics | Gate the SDK on consent; set consent state in your tools (for example Google's consent mode signals such as `analytics_storage`); keep essential, legally allowed server records separate |
| **Store disclosures** (Play Data safety, App Store privacy labels and privacy manifests) | You must declare what you collect and why | Keep the tracking plan as the source of truth for disclosures |
| **Data deletion requests** | User data must be removable | Key events on IDs you can delete; avoid PII in events |

#### Why partial data biases metrics

Users who accept analytics may differ from those who decline (more engaged, different regions). If consent rate is 60% in one country and 95% in another, a "country comparison" partly compares consent behaviour. And if a new consent screen changes the consent rate, every client metric shifts on that date even though behaviour didn't change.

```text
Observed conversion = conversion among consenting users only.
Behaviour never changes: half the users are "engaged" and convert at 8%,
half are "casual" and convert at 4%, so true conversion is always 6%.

Before a new consent prompt: engaged consent 90%, casual 70%
  observed = (0.45 × 8% + 0.35 × 4%) / 0.80 = 5.0 / 0.80 = 6.25%
After the new prompt:        engaged consent 80%, casual 40%
  observed = (0.40 × 8% + 0.20 × 4%) / 0.60 = 4.0 / 0.60 ≈ 6.67%

The client dashboard shows conversion "up" about 0.4 pt and client-counted
orders down 20% (5.0 to 4.0 per 100 users). Server orders haven't moved.
```

#### Practical rules

- Use **server-side records** (orders, subscriptions) for business outcomes, because they don't depend on client analytics consent.
- In experiments, **randomise and log assignment with a first-party ID** that your consent and legal review allow; analyse only within the same consent population for both arms.
- Report **consent rate** next to client metrics, by platform and region, and annotate changes to consent prompts.
- Ask for permission (ATT, notifications) in context, after the user sees value; the prompt's wording and timing affect opt-in rates, so they are worth testing within the platform's rules.

**Pitfalls**
- Comparing pre- and post-ATT attribution numbers as if the product changed.
- Using fingerprinting or other workarounds to identify users who declined; it violates platform rules and user trust.
- Sending experiment exposure only for consenting users in one arm and all users in the other, which creates a sample ratio mismatch.

**Likely follow-ups**
- *Does ATT affect your own first-party analytics?* Not by itself, if you don't link the data with other companies' data for ads or share it with data brokers; but local consent law may still apply. Check with legal and the current platform rules.
- *How do you measure marketing campaigns now?* Aggregated, privacy-preserving attribution from the platforms plus modelled or incrementality-based measurement, rather than per-user tracking.

</details>

## Experimentation

### 8. How do you design an A/B test for a mobile feature?

<details>
<summary>Answer</summary>

**In short:** Write a falsifiable **hypothesis**, choose the **randomisation unit** (usually user or install, not session), pick one **primary metric** plus guardrails, decide the **minimum detectable effect (MDE)** worth acting on, compute the **sample size** for that MDE at a chosen significance level and power, and turn it into a **duration** in whole weeks. Fix the decision rule before launch. The broader experimentation platform (assignment service, metrics pipeline) is a system design question in its own right, covered in the System Design repo; here the focus is the experiment itself.

#### Step by step

| Step | Decision | Example: one-page checkout |
|---|---|---|
| Hypothesis | "If we X, then Y will change, because Z" | Merging address and payment into one screen raises order completion because users see the full cost sooner |
| Unit | User/account, install, or device | Logged-in user ID (they may switch devices mid-checkout) |
| Population | Who is eligible | Users who start checkout on app versions that contain the new screen |
| Primary metric | One metric | Orders placed / checkouts started, per user |
| Guardrails | Must not get worse | Payment error rate, crash-free users, refund requests |
| MDE | Smallest change worth shipping | +1 percentage point absolute on a 30% baseline |
| Alpha, power | Alpha is the false-positive rate you accept; power is the chance of detecting a real effect of size MDE | Usually 5% two-sided and 80% |
| Sample size and duration | From the formula below | |
| Decision rule | Written down in advance | Ship if primary is significantly up and no guardrail is significantly worse |

#### Sample size: the rule of thumb

For a conversion metric with baseline rate *p* and absolute MDE *δ*, at 5% two-sided significance and 80% power, each variant needs roughly:

```text
n per variant ≈ 16 × p × (1 − p) / δ²

(16 comes from 2 × (1.96 + 0.84)², the normal critical values for
 alpha = 0.05 two-sided and power = 0.80, rounded)
```

Worked examples:

| Baseline *p* | MDE *δ* (absolute) | n per variant |
|---|---|---|
| 30% | 1 pt (0.01) | 16 × 0.21 / 0.0001 ≈ 33,600 |
| 5% | 0.5 pt (0.005) | 16 × 0.0475 / 0.000025 ≈ 30,400 |
| 5% | 0.25 pt (0.0025) | ≈ 121,600 (halving the MDE quadruples the sample) |

```python
from math import ceil
def n_per_variant(p, mde_abs, z_alpha=1.96, z_power=0.84):
    """Approximate users per variant for a two-proportion test."""
    return ceil(2 * (z_alpha + z_power) ** 2 * p * (1 - p) / mde_abs ** 2)

n = n_per_variant(0.30, 0.01)        # ~32,900 (16 is a rounded constant)
eligible_per_day = 4_000             # checkout starters per day on new versions
days = ceil(2 * n / eligible_per_day)  # two variants -> ~17 days, round up to 21
```

#### Duration rules

- Run **whole weeks** (at least one, usually two) so weekday and weekend behaviour are both included.
- Count only **eligible** users per day: on mobile that means users on app versions containing the code, which is often far fewer than total DAU in the first days after release.
- If the required duration is months, the MDE is too small for your traffic. Choose a more sensitive metric, test a bolder change, or accept that you can't measure it with an A/B test.

**Pitfalls**
- Randomising by session: the same user sees both variants and contaminates both arms.
- Choosing the MDE from what you hope for rather than what is worth shipping, then running an underpowered test that "shows no effect".
- Starting the test before enough users have the app version, so the first week is mostly early adopters.

**Likely follow-ups**
- *What if users interact with each other (marketplace, messaging)?* User-level randomisation leaks between arms; randomise by cluster (city, group chat) or use switchback designs, at the cost of fewer units.
- *How can you get more power without more users?* Variance reduction using pre-experiment data (for example CUPED, which adjusts each user's result by their own metric value before the experiment, removing noise that has nothing to do with the treatment), a more sensitive metric, or analysing only users who actually reached the changed screen (triggered analysis).

</details>

### 9. What makes A/B testing on mobile harder than on the web?

<details>
<summary>Answer</summary>

**In short:** On mobile the code ships in a binary that users update slowly, so experiments live behind **feature flags or remote config** that were shipped in advance. Assignment usually happens **on the client** from cached config, so you must log **exposure** at the moment the user actually sees the variant, not when config is fetched. You also deal with **app-version adoption lag**, offline users, cached config from a previous session, store review delays, and no rollback of shipped code.

#### The differences

| Issue | Why it happens on mobile | What to do |
|---|---|---|
| **Version adoption lag** | Users update over days or weeks; old versions don't have the code | Target the experiment at app versions that contain it; wait for enough eligible users; consider in-app update prompts (see [System Design Q11](20-system-design.md)) |
| **Code ships before the test** | Store review and release cadence | Put both variants in the binary behind a flag; flip it remotely |
| **Client-side assignment** | Config is fetched and cached on device | Use a deterministic, stable assignment (hash of user ID + experiment ID) from your config service; keep it stable across sessions |
| **Config timing** | Fetched values usually activate on next launch, to avoid UI changing under the user | First session may still show control; log exposure only when the variant is really rendered |
| **Exposure logging** | Many assigned users never reach the screen | Log `experiment_exposure` when the user sees the changed UI; analyse exposed users (triggered analysis) |
| **Offline and delayed events** | Exposure and outcome may upload later | Persist events; wait for data to settle before reading |
| **Logged-out to logged-in** | ID changes on sign-in | Decide the unit up front; carry the assignment over or randomise only after sign-in |
| **No rollback** | Installed binaries stay | Keep a kill switch to force control if a variant misbehaves |

Why remote feature flags matter when you can't roll back a shipped binary is covered in [Release Q9](19-xcode-build-release.md).

#### Assignment and exposure, done right

```kotlin
class Experiments(private val config: RemoteConfig, private val analytics: Analytics) {
    private val logged = mutableSetOf<String>()

    // Assignment comes from cached remote config; it is stable for this user.
    fun variant(exp: String): String = config.getString("exp_$exp").ifEmpty { "control" }

    // Call only when the variant's UI is actually shown.
    fun logExposure(exp: String) {
        if (logged.add(exp)) analytics.track("experiment_exposure", mapOf("experiment" to exp, "variant" to variant(exp)))
    }
}
```

```swift
final class Experiments {
    private let config: RemoteConfig
    private let analytics: Analytics
    private var logged = Set<String>()

    init(config: RemoteConfig, analytics: Analytics) { self.config = config; self.analytics = analytics }

    func variant(_ exp: String) -> String {
        let v = config.string(forKey: "exp_\(exp)")
        return v.isEmpty ? "control" : v
    }

    func logExposure(_ exp: String) {
        guard logged.insert(exp).inserted else { return }
        analytics.track("experiment_exposure", ["experiment": exp, "variant": variant(exp)])
    }
}
```

Firebase A/B Testing (on top of Remote Config) is one common managed option: it assigns users randomly, can target by app version, can restrict analysis to users who triggered an **activation event**, and can track crash-free users as an extra metric. Other tools (LaunchDarkly, Statsig, Optimizely, in-house platforms) offer similar building blocks.

#### Store-level tests are different

Google Play's store listing experiments and the App Store's product page optimization test **listing assets** (icon, screenshots and, on Play, descriptions in localized experiments) against install conversion. They measure acquisition, not in-app behaviour, and they run in the store, not in your app.

**Pitfalls**
- Logging exposure at config fetch: half the "treatment" never saw the feature, diluting the effect towards zero.
- Logging exposure only in the treatment arm (for example inside the new screen), so control has no comparable exposure point. Log at the same decision point in both arms.
- Changing the variant mid-session when new config arrives.

**Likely follow-ups**
- *Server-driven UI vs client flags?* Server-driven UI lets you test layout changes without a release, but costs complexity and offline behaviour; most teams mix both.
- *How do you QA both variants?* A debug menu that overrides assignment locally, plus screenshot tests for each variant.

</details>

### 10. How do you read A/B test results? Statistical vs practical significance.

<details>
<summary>Answer</summary>

**In short:** Look at the **effect size with its confidence interval**, not just the p-value. **Statistical significance** says the observed difference is unlikely if there were truly no effect; **practical significance** asks whether the effect is big enough to matter for users and the business, after costs. A result can be statistically significant and too small to care about, or not significant because the test was underpowered. Check data quality first (sample ratio, exposure counts), then the primary metric, then guardrails, then segments.

#### The terms, precisely

| Term | Meaning |
|---|---|
| **p-value** | If there were no true difference, the probability of seeing a difference at least this large. It is **not** the probability that the treatment works. |
| **Significance level (alpha)** | The false-positive rate you accept, often 5%. |
| **Power** | The probability of detecting the MDE if it is real, often 80%. |
| **95% confidence interval** | A range built by a method that, over many repeated experiments, contains the true effect about 95% of the time. |
| **Practical significance** | Is the interval above the smallest effect worth shipping? |

#### Reading the interval

```text
Primary: order completion, relative change vs control

Result A:  +0.4%   95% CI [+0.1%, +0.7%]   p = 0.01
Result B:  +3.0%   95% CI [-0.5%, +6.5%]   p = 0.09
Result C:  +2.5%   95% CI [+1.8%, +3.2%]   p < 0.001
(Business decided in advance: worth shipping only if >= +1%)
```

| Result | Statistically significant? | Practically significant? | Decision |
|---|---|---|---|
| A | Yes | No, the whole interval is below +1% | Don't ship for this reason alone; maybe ship if it's cheap to maintain and simplifies code |
| B | No | Unknown, the interval includes both harm and a large win | Underpowered; run longer or redesign, don't call it "no effect" |
| C | Yes | Yes, whole interval above +1% | Ship, if guardrails are fine |

#### Order of checks

```mermaid
flowchart TD
    A["Data quality: SRM check, exposure counts, event health"] -->|"fails"| X["Stop: fix and rerun"]
    A -->|"passes"| B["Primary metric: effect and CI"]
    B --> C["Guardrails: crashes, latency, revenue, opt-outs"]
    C --> D["Planned segments: platform, new vs existing, device tier"]
    D --> E["Decision against the pre-registered rule"]
```

#### Bayesian-style outputs

Some tools use Bayesian statistics and report a "probability to beat control" or credible intervals instead of p-values; others are frequentist (Firebase A/B Testing, for example, reports p-values from a one-tailed test at a 0.05 significance level, plus confidence intervals). Check which method your tool uses before comparing numbers across tools. The questions stay the same: how big is the effect, how uncertain, and is it worth shipping?

**Pitfalls**
- Saying "p = 0.03 means a 97% chance the feature works".
- Reporting relative changes on tiny baselines ("+50%!" from 0.2% to 0.3%) without the absolute numbers.
- Ignoring the cost side: extra code paths, maintenance, server load and support cost all count in practical significance.

**Likely follow-ups**
- *The primary is up but a guardrail is down. What now?* Quantify both in the same currency where possible (revenue, retained users), look for a variant that keeps the win without the harm, and escalate the trade-off to the product owner rather than deciding silently.
- *Why do teams ship many "flat" tests?* Some changes are made for other reasons (tech debt, consistency); a flat result with a tight interval around zero shows they don't hurt.

</details>

### 11. What are the common traps when analysing experiments?

<details>
<summary>Answer</summary>

**In short:** The big ones are **peeking** (stopping when the p-value first dips below 0.05), **multiple comparisons** (many metrics, segments or variants, so something is "significant" by chance), **sample ratio mismatch** (arms are not the size you configured, which usually means a bug), **Simpson's paradox** (an aggregate result reverses within every segment because the mix differs), and **novelty or primacy effects** (behaviour changes because something is new or unfamiliar, not because it is better). Each has a standard defence.

#### The traps and defences

| Trap | What goes wrong | Defence |
|---|---|---|
| **Peeking** | Checking daily and stopping at the first significant result greatly inflates false positives | Fix sample size and duration in advance, or use a sequential method designed for continuous monitoring; use daily views only to catch harm |
| **Multiple comparisons** | 20 independent metrics at alpha 5% give about a 64% chance of at least one false positive (1 − 0.95²⁰) | One pre-registered primary; adjust thresholds (Bonferroni, or false-discovery-rate control) for secondary metrics; treat segment findings as hypotheses |
| **Sample ratio mismatch (SRM)** | Configured 50/50 but observed 50.8/49.2 with large n | Chi-square test on user counts; investigate before reading any metric |
| **Simpson's paradox** | Aggregate says B wins; every segment says A wins | Stable allocation over time; compare within segments; don't change traffic split mid-test |
| **Novelty effect** | Users click a new design because it is new; effect fades | Run longer; compare the effect in week 1 vs week 2; look at new users separately |
| **Primacy (change aversion)** | Existing users dislike change at first; effect improves later | Same: longer run, new-user cohort |
| **Survivorship / triggered bias** | Analysing only users who completed a step that the treatment itself changed | Trigger on a point before the change, in both arms |

#### SRM check

```python
from scipy.stats import chisquare

control, treatment = 50_840, 49_160          # observed users, configured 50/50
total = control + treatment
stat, p = chisquare([control, treatment], f_exp=[total / 2, total / 2])
print(p)   # ~1e-7 -> SRM. Don't trust the metrics; find the cause.
```

Microsoft's experimentation team has written that they use a strict threshold (p < 0.0005) so that true alarms stand out. Common mobile causes: exposure logged only in one arm, the treatment crashing before the exposure event uploads, a new screen that takes longer to load so impatient users leave before logging, or bots filtered differently per arm.

#### Simpson's paradox, worked

| Segment | Control conversion | Treatment conversion |
|---|---|---|
| iOS | 1,600 / 10,000 = 16.0% | 340 / 2,000 = 17.0% |
| Android | 80 / 2,000 = 4.0% | 450 / 10,000 = 4.5% |
| **Total** | 1,680 / 12,000 = **14.0%** | 790 / 12,000 = **6.6%** |

Treatment wins on both platforms, yet loses badly in the total, because treatment happened to get mostly Android users, whose baseline conversion is much lower (here because of a broken split, but a traffic ramp that changed over time can do the same). The fix is a correct, stable split and analysis within segments.

**Pitfalls**
- Explaining away an SRM ("it's only 1.6%"). With large samples, small imbalances are real signals of a bug.
- Searching segments after a flat result until one looks good, then shipping for that segment.

**Likely follow-ups**
- *How do you detect novelty?* Plot the daily treatment effect; a strong start that decays suggests novelty. A holdout group kept on the old experience for months shows long-term impact.
- *What is an A/A test?* Both arms get the same experience; it should show no difference and no SRM. Running one validates the assignment and pipeline.

</details>

### 12. Staged rollout, feature flag or A/B test: which do you use when?

<details>
<summary>Answer</summary>

**In short:** A **staged rollout** (Play Console) or **phased release** (App Store) controls how fast a **binary** reaches users, to limit damage from crashes; it is not an experiment, because the groups aren't a clean controlled comparison and you can't read product impact from it. A **feature flag** controls who sees a **feature** inside already-installed binaries and lets you turn it off instantly. An **A/B test** is a feature flag with random assignment, exposure logging and a pre-registered analysis, used when you need to know the **causal effect** on a metric.

#### What each tool gives you

| | Staged rollout / phased release | Feature flag rollout | A/B test |
|---|---|---|---|
| Unit controlled | App binary version | Feature within the binary | Feature, randomised |
| Main purpose | Catch crashes and regressions early | Gradual exposure, kill switch | Measure causal impact |
| Can you undo? | Halt or pause stops new users getting it; those who have it keep it | Yes, instantly | Yes, set everyone to control |
| Valid comparison group? | No (different versions, update behaviour differs) | Not by default | Yes |
| Speed | Days | Minutes | Weeks |

#### Platform specifics

- **Google Play staged rollout:** you choose the percentage of users who get the update and increase it manually (it doesn't increase on its own). Users are chosen at random, and you can halt and later resume a staged rollout. It applies to updates, not first-time publishing. Play Console's release dashboard compares the new release's crash and ANR rates (per 1,000 installs), ratings and uninstalls against previous releases. See [Release Q9](19-xcode-build-release.md).
- **App Store phased release:** a 7-day schedule (1%, 2%, 5%, 10%, 20%, 50%, 100%) for users with automatic updates on; anyone can still update manually. You can pause for up to 30 days in total, or release to everyone at any time.

#### Why a staged rollout isn't an A/B test

Users who get an update early differ from those who don't (on Play the selection is random among eligible users, but on iOS manual updaters jump in; and on both, the new version is compared with an older version that has other differences). Session counts and engagement also differ in the first days after any update. So "the 10% on the new version convert better" is not evidence. Use the rollout to watch **stability guardrails**, and use a flag-based experiment for **product questions**.

#### A typical combined plan

```mermaid
flowchart TD
    A["Ship binary with feature behind flag (off)"] --> B["Staged rollout / phased release: watch crashes, ANRs, hangs"]
    B --> C["Binary at 100%, enough users on new version"]
    C --> D["A/B test: 50/50 among eligible users"]
    D --> E{"Result"}
    E -->|"win"| F["Flag to 100%, keep a small holdout if long-term effect matters"]
    E -->|"loss or flat"| G["Flag off, remove the code"]
```

**Pitfalls**
- Calling a staged rollout an experiment in a launch review.
- Leaving flags in the code for years; stale flags multiply test paths and cause incidents. Give every flag an owner and a removal date.
- Rolling out a risky backend change and a client change together, so a regression can't be attributed.

**Likely follow-ups**
- *When would you skip the A/B test?* Bug fixes, legal or policy changes, and changes too small to measure; ship behind a flag with a staged rollout and watch guardrails.
- *What is a holdout?* A small group kept without a feature (or without all features from a quarter) to measure the long-term cumulative effect.

</details>

## Quality, Debugging & Impact

### 13. Which quality guardrails should every release and experiment watch? What thresholds do the stores publish?

<details>
<summary>Answer</summary>

**In short:** Watch **stability** (crash-free users and sessions, ANR rate on Android, hang rate on iOS), **performance** (startup time, slow and frozen frames or hitches, key screen load times), **resources** (memory, battery, app size) and **user sentiment** (store rating, one-star reviews, uninstalls). Google Play publishes bad-behaviour thresholds for its core vitals: **user-perceived crash rate 1.09%** and **user-perceived ANR rate 0.47%** overall, and **8% per phone model** for each; above them Play may reduce the app's visibility and show a warning on its store listing. Apple doesn't publish equivalent pass/fail thresholds; Xcode Organizer and MetricKit give hang rate, launch time and other metrics to track against your own baseline.

#### Definitions you should be able to state

| Metric | Definition |
|---|---|
| **Crash-free users** (Crashlytics) | % of users who engaged with the app in the period and had no crash |
| **Crash-free sessions** (Crashlytics) | % of sessions in the period that didn't end in a crash |
| **User-perceived crash / ANR rate** (Android vitals) | % of daily active users who had at least one crash / ANR while engaging with the app; calculated per daily active user, so one user crashing five times in a day counts once |
| **Hang rate** (Xcode Organizer) | Seconds per hour the app is unresponsive, counting only periods longer than 250 ms; shown as median and 90th percentile |
| **Slow / frozen frames** (Android vitals) | Frames taking longer than 16 ms / longer than 700 ms to render |
| **Excessive startup** (Android vitals) | Cold start 5 s or longer, warm 2 s or longer, hot 1.5 s or longer (measured to the first frame, called time to initial display or TTID) |

Crashlytics crash-free values and Play's user-perceived rates are calculated differently, so they won't match exactly; pick one as the release gate and know how it's defined.

#### Google Play core vitals bad-behaviour thresholds

| Core vital | Overall | Per phone model |
|---|---|---|
| User-perceived crash rate | 1.09% | 8% |
| User-perceived ANR rate | 0.47% | 8% |
| Excessive partial wake locks | 5% | (not per model) |

Play evaluates most of these over the **last 28 days**. Thresholds and the list of metrics change over time (for example, memory usage thresholds by device RAM tier were added, evaluated on 90th-percentile values over a rolling 7 days, with store visibility impact announced from February 2027), so check the Android vitals page before quoting them in an interview.

How Xcode Organizer and MetricKit collect field data, and how hangs are detected and fixed, are covered in [Performance Q6](16-performance.md) and [Performance Q2](16-performance.md).

#### Turning guardrails into gates

```text
Release gate (example, set your own from history):
  - crash-free users on new version >= previous version - 0.1 pt
  - user-perceived ANR rate < 0.47% and not above previous release
  - P90 cold start not worse than previous release by > 10%
  - iOS hang rate (P90) not worse than previous release
  - no new top-5 crash cluster
Action if breached: halt staged rollout / pause phased release,
                    turn off the responsible flag if there is one, hotfix.
```

#### Store rating as a guardrail

Ratings react to crashes and to unpopular changes, but slowly and noisily. Track the per-release average rating and the share of one- and two-star reviews. Play Console's release dashboard shows ratings per release; App Store Connect lets you reset the summary rating when you release a new version (written reviews remain). In-app review prompts have rules on both platforms (see [Release Q15](19-xcode-build-release.md)). Google Play's guidance, for example, says not to ask questions such as "Do you like the app?" before showing the review card. Filtering who sees the prompt also biases the rating as a metric.

**Pitfalls**
- Comparing crash-free values across different time windows; longer windows give lower crash-free users.
- Watching only averages. Regressions often hit one device model, OS version or low-RAM tier; segment the guardrails.
- Treating "below the Play threshold" as good. The thresholds are the floor for visibility, not a quality target.

**Likely follow-ups**
- *Which guardrails go into every A/B test?* Crash-free users, ANR or hang rate, startup time, and one business guardrail (revenue or retention), computed per arm.
- *Why per daily user rather than per session?* It reflects how many people are affected; a per-session rate hides a small group that crashes constantly.

</details>

### 14. A key metric dropped after a release. How do you debug it?

<details>
<summary>Answer</summary>

**In short:** First confirm the drop is **real and not a data problem** (tracking change, pipeline delay, dashboard definition). Then **localise** it: which platform, app version, OS, device, country, and when exactly it started, and line that up with releases, flag changes, experiments, backend deploys and external events. Form hypotheses from the differences, confirm with targeted data or a reproduction, mitigate fast (flag off, halt rollout), then fix and write down what you learned.

#### A structured walk-through

```mermaid
flowchart TD
    A["Metric dropped"] --> B{"Is the data right?"}
    B -->|"event volume changed, pipeline late, definition changed"| B1["Fix tracking; annotate dashboard"]
    B -->|"data is fine"| C["When did it start? Align with timeline"]
    C --> D["Where? Segment by platform, version, OS, device, country, new vs returning"]
    D --> E{"Only new app version?"}
    E -->|"yes"| F["Diff the release: code, SDK updates, flags, config"]
    E -->|"no, all versions"| G["Backend deploy, config change, store/OS change, seasonality, outage"]
    F --> H["Mitigate: flag off, halt rollout, hotfix"]
    G --> H
    H --> I["Root cause, fix, regression test, postmortem"]
```

#### Questions to ask, in order

| Question | Why |
|---|---|
| Did other metrics move too? | Drops in all events suggest tracking or SDK breakage; only conversion drops suggest product or bug |
| Is it in client data and server data? | If server orders are fine but client `order_placed` fell, it's instrumentation |
| Did it start at a release time or gradually? | Step change points to a deploy or config; gradual points to adoption of a version or seasonality |
| Is it only on the new version? | Compare new vs previous version **in the same days** to control for seasonality |
| Is it one platform, OS version or device model? | A webview, permission or OS-level change often hits one slice |
| Is it a mix shift? | More new users (after a campaign) lowers average conversion without anything breaking |
| What else changed? | Experiments launched, flags flipped, backend or third-party SDK changes, store featuring, holidays |

#### Worked example

> Checkout conversion fell 6% on Monday. Server orders fell too, so it's real. The drop is entirely on Android, only on the new version (rolled out to 20% on Friday). Within that version, it's concentrated on one OS version. Crash clusters show nothing new, but `payment_failed` with error code `3DS_TIMEOUT` rose sharply. The release updated a payment SDK that opens a browser tab for card authentication; on that OS version the return deep link isn't handled. Action: halt the staged rollout, ship a fix restoring the redirect handling, add a UI test for the return path, and add `payment_failed` rate by error code as a release guardrail.

#### Mitigation before root cause

- Halt the staged rollout or pause the phased release so fewer users get the version.
- Turn off the feature flag, if the change was behind one.
- Roll back server-side config or backend deploys if they correlate.
- Communicate: a short incident note with impact, current hypothesis and next update time.

**Pitfalls**
- Jumping to a product explanation ("users dislike the new design") before checking data and bugs.
- Comparing this week with last week without checking seasonality or holidays.
- Fixing the symptom and not adding the guardrail that would have caught it.

**Likely follow-ups**
- *The drop is spread evenly across all versions and platforms. Now what?* It's probably not client code: check backend changes, pricing or catalogue changes, outages, marketing mix, seasonality and competitor events.
- *How do you prevent it next time?* Release guardrails per version, alerts on key funnel steps per platform, and release annotations on dashboards.

</details>

### 15. How do you measure the business impact of a performance improvement?

<details>
<summary>Answer</summary>

**In short:** Turn the performance change into an **experiment** where possible: put the optimisation (or an artificial delay, as a "slowdown test") behind a flag, randomise users, and measure both the technical metric (startup time, screen load time) and the business metric (conversion, retention, session length). When an experiment isn't possible, use before/after comparisons by app version **with the same days**, segment by device tier, and be honest that correlation from observational data overstates or understates the effect.

#### Three ways, from strongest to weakest

| Method | How | Strength | Weakness |
|---|---|---|---|
| **A/B test the optimisation** | New image pipeline behind a flag, 50/50 | Causal | Needs the change to be flaggable |
| **Slowdown experiment** | Add 200 ms deliberately for a small random group | Causal; shows the value of every 100 ms | Deliberately worse experience for some users; keep small and short |
| **Observational** | Compare users with fast vs slow startup, or versions before vs after | Cheap, uses existing data | Confounded: slow devices belong to different users (markets, income, engagement) |

#### Why observational numbers mislead

Users with slow startup often have older devices, slower networks and different markets. They may convert less for reasons unrelated to speed. Comparing "fast" vs "slow" users mixes these effects. If you must use observational data, compare **within** device tier and country, and prefer a version-to-version comparison over the same calendar days.

#### Worked example: startup improvement

```text
Change: deferred SDK initialisation, measured cold start P50 1.9 s -> 1.4 s,
        P90 4.8 s -> 3.1 s (biggest gain on low-RAM devices).

Experiment: flag-controlled lazy init, 50/50 by install ID, 3 weeks,
            eligible = users on the version with the flag.

Results:
  Technical: P90 cold start -35% (CI -33% to -37%)
  Business:  D7 retention +0.6 pt (CI +0.2 to +1.0), mostly low-end devices
             Sessions per user +1.5% (CI +0.4% to +2.6%)
  Guardrails: crash-free users unchanged; first-session analytics events
              arrive slightly later (expected, because the SDK starts later)

Business translation:
  +0.6 pt D7 on 200k new installs a month = ~1,200 more retained users a month.
  Multiply by value per retained user from finance to give a range, not a point.
```

#### Practical points

- Measure the **tail** (P90, P99) and **low-end devices**, where performance work changes behaviour most.
- Use field data (Android vitals, Firebase Performance, Xcode Organizer, MetricKit) for the technical metric, not only lab benchmarks. For how to improve startup itself see [Performance Q1](16-performance.md).
- Watch for instrumentation side effects: deferring an analytics SDK can change the counts of early-session events and look like a behaviour change.
- Express the result in the business's units (retained users, orders, revenue range) and state the confidence interval.

**Pitfalls**
- Claiming "1 second faster = X% more revenue" from someone else's published case study as if it applied to your app.
- Reporting only the average improvement when the business effect is concentrated in the slow tail.

**Likely follow-ups**
- *How do you get performance work prioritised?* Show the slowdown experiment or segmented data that links speed to a business metric, and frame it as a guardrail or growth lever, not "tech debt".
- *What if the experiment shows no business impact?* The improvement may still matter for store vitals, battery and reviews; but it's evidence to stop investing further at that point.

</details>

## Product Judgement

### 16. How do you prioritise work, and how do you trade scope against quality with a PM?

<details>
<summary>Answer</summary>

**In short:** Use a lightweight scoring model such as **RICE** (Reach × Impact × Confidence ÷ Effort) or an **impact vs effort** grid to make assumptions explicit and comparable, then apply judgement for things the score misses (strategic bets, risk, dependencies, deadlines). When a deadline is fixed, negotiate **scope**, not quality: cut or defer features, keep the guardrails (stability, accessibility, security, performance budgets) and make any quality debt explicit, with an owner and a date.

#### RICE, worked

| Idea | Reach (users/quarter) | Impact (0.25 to 3) | Confidence | Effort (person-weeks) | Score |
|---|---|---|---|---|---|
| Fix crash on low-RAM devices in photo picker | 40,000 | 2 | 90% | 2 | 36,000 |
| Dark mode | 300,000 | 0.5 | 80% | 6 | 20,000 |
| Redesign onboarding | 120,000 | 2 | 50% | 8 | 15,000 |
| Widget for home screen | 30,000 | 1 | 50% | 5 | 3,000 |

Score = Reach × Impact × Confidence ÷ Effort. The value is the conversation, not the number: "why is confidence only 50%?" leads to "let's run a quick prototype test first", which is often the best next step for a big idea.

#### Impact vs effort

```mermaid
quadrantChart
    title Impact vs effort
    x-axis Low effort --> High effort
    y-axis Low impact --> High impact
    quadrant-1 Big bets to plan
    quadrant-2 Quick wins
    quadrant-3 Fill-ins
    quadrant-4 Money pits
    Crash fix: [0.2, 0.75]
    Onboarding redesign: [0.8, 0.7]
    Dark mode: [0.6, 0.3]
    Widget: [0.45, 0.25]
```

The two views can disagree, and that is useful. The grid plots impact per user against effort and ignores reach and confidence, so dark mode looks like a money pit here (small benefit for each user, six weeks of work) while RICE ranks it second because it reaches 300,000 users. When the views disagree, discuss which assumption is driving the difference instead of picking whichever chart supports your preference.

#### What scores miss

- **Risk reduction** (a payment SDK nearing end of support, a store policy deadline): low "impact" in the formula but non-negotiable.
- **Enablers** (modularisation, a design system) that make later work cheaper; score them by the work they unblock.
- **Platform parity**: shipping a feature on one platform only can confuse users and support teams; decide explicitly.

#### Scope vs quality: how the conversation goes

| Lever | Negotiable? | Example |
|---|---|---|
| Number of features or variants | Yes | Ship card payments now, wallets next release |
| Polish (animations, edge-case empty states) | Often | Simple empty state now, illustrated one later |
| Platforms and markets | Sometimes | Launch in one market first |
| Stability, security, privacy, accessibility basics | No | Crash-free gate, TalkBack/VoiceOver labels, no PII in logs |
| Tests for risky paths | No | Payment and data-migration paths |
| Instrumentation for the success metric | No | Otherwise you can't tell if it worked |

A good engineer brings options, not just a "no":

> "We can't do all five payment methods safely by the 15th. Option A: cards and one wallet by the 15th, the rest two weeks later. Option B: all five by the 29th. Option C: all five by the 15th without the retry flow, which our data says recovers about 3% of failed payments, so we'd lose that until it ships. I'd recommend A."

**Pitfalls**
- Using RICE scores as if they were measurements; most inputs are guesses, so compare ideas within the same model and revisit after you learn.
- Silently cutting quality to hit a date, which turns into incidents and slower future releases.
- Treating the PM as the opponent; the shared goal is the outcome, and the trade-off should be visible to both.

**Likely follow-ups**
- *How do you estimate impact?* From funnel data (how many users reach the step), past experiments with similar changes, and a quick prototype or fake-door test.
- *How do you handle tech debt in prioritisation?* Tie it to a measurable cost (incidents, build time, crash rate, lead time) and score it like any other item, or reserve a fixed share of capacity agreed with the PM.

</details>

### 17. "How would you improve a feature of a popular app?" Give a model answer.

<details>
<summary>Answer</summary>

**In short:** Use a clear structure: **clarify** the goal and scope, pick **target users** and their problems, **list and prioritise** a few solutions, choose one, define **success metrics and guardrails**, and describe how you'd **ship and test** it, including mobile-specific constraints. Interviewers judge the reasoning and trade-offs, not whether you pick their roadmap. Below is a model answer for "How would you improve search in a music-streaming app?"

#### The structure

```mermaid
flowchart LR
    A["Clarify goal and constraints"] --> B["Users and pain points"]
    B --> C["Ideas, then prioritise"]
    C --> D["Pick one, describe it"]
    D --> E["Metrics and guardrails"]
    E --> F["Rollout and experiment"]
```

#### Model answer, condensed

**1. Clarify (30 seconds).** "Is the goal more listening, better retention, or fewer failed searches? Any platform focus? I'll assume the goal is helping people find something to play faster, measured by successful searches, on both mobile platforms."

**2. Users and pain points.**

| Segment | Pain point |
|---|---|
| Knows exactly what they want | Typos, partial lyrics, artists with similar names |
| Has a vague intent ("something calm for studying") | Keyword search returns nothing useful |
| On a poor connection (commuting) | Results load slowly or fail; offline downloads not searchable |
| Non-native-language users | Song titles in another script or transliteration |

"I'd focus on vague-intent and poor-connection users: vague intent is probably a large and growing share of queries, and poor connection is where mobile differs most from desktop."

**3. Ideas, then prioritise.**

| Idea | Impact | Effort | Notes |
|---|---|---|---|
| Mood and activity suggestions when the query box is empty | Medium | Low | Uses existing playlists |
| Natural-language queries mapped to playlists | High | High | Needs ranking work and evaluation |
| Search downloaded content offline, instant local results while network loads | Medium | Medium | Clear mobile advantage |
| Typo-tolerant, transliteration-aware matching | Medium | Medium | Mostly backend |

"I'd start with local-first search over downloads plus recent history, because it helps every query on a bad connection and is mostly client work, then test natural-language queries as a bigger bet."

**4. Describe the solution.** Show local matches from downloaded and recently played items in the first frame (no network needed), merge server results when they arrive without reordering what's under the user's finger, cache recent result sets, and show a clear offline state.

**5. Metrics.**

| Type | Metric |
|---|---|
| Primary | Search success rate: searches followed by a play of 30 s or more within 2 minutes |
| Input | Time from first keystroke to first result shown (P50, P90), zero-result rate, query reformulation rate |
| Guardrails | Crash-free users, memory on low-end devices, battery, server query volume, listening time from other entry points (cannibalisation) |

**6. Ship and test.** Behind a flag; staged rollout for stability; A/B test by user among eligible app versions; segment results by connection quality and device tier; watch for novelty effects in the first week.

#### What makes the answer strong

- Picks a focus and says why, rather than listing twenty ideas.
- Connects ideas to a measurable outcome and includes guardrails.
- Brings engineering insight a PM might not: local-first rendering, caching, offline state, performance on low-end devices, rollout mechanics.

**Pitfalls**
- Jumping straight to solutions without clarifying the goal.
- Proposing only an AI or a redesign with no way to measure success.
- Ignoring constraints: privacy, store policies, battery, data cost, older OS versions.

**Likely follow-ups**
- *How would you know if natural-language search is good before launch?* Build an offline evaluation set of real (anonymised) vague queries with judged results, measure relevance, then run an experiment. The AI repo covers measuring AI-powered features in depth.
- *What would you cut if you had two weeks?* The empty-state suggestions, because they reuse existing content and test the "vague intent" hypothesis cheaply.

</details>

### 18. How do you decide what not to build, or when to remove a feature?

<details>
<summary>Answer</summary>

**In short:** Say no when a feature doesn't serve the product's goals or target users, when evidence of demand is weak and a cheaper test hasn't been tried, when its cost (build, maintenance, complexity, performance, support) is larger than its expected value, or when it adds risk such as privacy or policy exposure. Validate cheaply first (fake-door tests, prototypes, concierge versions). For existing features, look at usage, outcome impact and maintenance cost, run a removal experiment or holdout, and sunset with a plan.

#### Questions to ask before building

| Question | A "no" signal |
|---|---|
| Which user problem and goal does it serve? | Can't name the user or link it to a metric |
| What is the evidence of demand? | One loud customer or a competitor has it |
| What's the smallest test? | Nobody tried a fake door, survey or prototype |
| What does it cost over its lifetime? | Two platforms × several OS versions × tests × support × every future redesign |
| What does it do to the core experience? | Adds a tab, a permission prompt, startup work or app size for everyone |
| Does it add risk? | New sensitive data, new permissions, store policy questions |

#### Cheap validation techniques

- **Fake-door test:** show the entry point ("Split the bill"), measure taps, then show "coming soon" and a short survey. Use sparingly and honestly; repeated fake doors annoy users.
- **Prototype test:** clickable prototype with five to eight target users.
- **Concierge or manual version:** do the work by hand for a small group (for example manual curated playlists) to see if people value the outcome.
- **Server-side or web first:** test demand where iteration is faster, before investing in two native clients.

#### Removing a feature

```mermaid
flowchart TD
    A["Feature has low usage or high cost"] --> B["Measure: users, outcome impact, maintenance cost, incident history"]
    B --> C["Removal test: hide for a random group or keep a holdout"]
    C --> D{"Did key metrics drop?"}
    D -->|"No meaningful drop"| E["Plan sunset: notice in app, export data if needed, support scripts"]
    D -->|"Drop for a segment"| F["Keep, simplify, or move to a place that segment uses"]
    E --> G["Remove code, flags, endpoints, analytics events; update store disclosures"]
```

Low usage alone isn't enough: a feature used by 2% of users can be the reason those users pay (export, accessibility options, a niche power feature). Look at the **outcome** of the users who rely on it.

#### Saying no well

> "I don't think we should build offline video editing this quarter. Only about 1% of sessions start an edit, the cost is roughly a quarter of the team on two platforms plus a big memory risk on low-end devices, and we haven't tested demand. I'd suggest a fake-door entry on the share sheet for two weeks; if more than a few percent of sharers tap it, we revisit with real data."

**Pitfalls**
- Building to match competitors' feature lists without knowing why their users use it.
- Keeping dead features "because someone might use it", which keeps their tests, flags and bugs alive.
- Removing a feature without checking accessibility or a paying segment that depends on it.

**Likely follow-ups**
- *How do you say no to a senior stakeholder?* Agree on the goal, show the cost and the evidence, offer a cheaper test, and let the decision owner decide with that information.
- *What engineering signals suggest a feature should go?* High crash or bug share relative to usage, blocking upgrades (old SDKs, deprecated APIs), and large app-size or startup cost.

</details>

---

[⬅ Previous: Payments & Subscriptions](27-payments-storekit.md) · [⬅ Back to index](../README.md) · [Next: Cross-Platform: KMP & Android vs iOS ➡](29-cross-platform-kmp.md)
