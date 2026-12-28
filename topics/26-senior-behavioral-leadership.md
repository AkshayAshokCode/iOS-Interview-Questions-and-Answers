# Senior Behavioral & Leadership

[⬅ Back to index](../README.md)

Covers: how senior and staff behavioral rounds differ, STAR for senior answers, building a story bank, follow-up probing, "I" vs "we", technical disagreement, influence without authority, ambiguity and technical direction, raising engineering standards, mentoring, cross-team and cross-platform (Android and iOS) projects, pushing back on scope, tech debt vs features, design and product trade-offs, killing a project, production incidents and blameless postmortems, owning a failure, difficult feedback, senior vs staff expectations, questions to ask the interviewer.

All model answers below are invented scenarios that show the shape of a strong answer. Build your own from real events and real numbers: interviewers probe details, and a borrowed story falls apart under the second follow-up. For the basic STAR structure and the common entry-level behavioral questions, start with [Coding & Scenarios Q18](22-coding-scenarios.md) and [Coding & Scenarios Q19](22-coding-scenarios.md).

---

## Preparing Senior Behavioral Answers

### 1. How are senior and staff behavioral rounds different from the basic ones?

<details>
<summary>Answer</summary>

**In short:** A basic behavioral round checks that you are honest, collaborative and can finish work. A senior round checks **scope and judgment**: did you handle ambiguity, influence people you don't manage, weigh trade-offs, and leave the team or codebase better than you found it? The same question ("tell me about a disagreement") is graded against a higher bar: bigger blast radius (more users or teams affected if it goes wrong), more people involved, and a measurable outcome.

#### What changes with level

| Signal | Mid-level answer | Senior answer | Staff answer |
|---|---|---|---|
| Scope | A feature or a bug | A feature area or a cross-team project | Several teams, a platform, a multi-quarter direction |
| Ambiguity | Requirements were given | Turned a vague goal into a plan | Defined the problem nobody had framed yet |
| Influence | Convinced a teammate | Aligned peers, the product manager (PM), design, the other platform | Changed how several teams work |
| Trade-offs | Picked the option that worked | Explained the options and why one won | Explained the cost to the business and what was given up |
| Outcome | "It shipped" | Metric moved, with a baseline | Metric moved, and the change outlived the project |
| Reflection | "I learned to test more" | A specific change in how you work | A change you made in how others work |

#### Signals interviewers write down

Most companies use a rubric with a handful of competencies. The names differ, but they usually map to:

- **Ownership**: you drove it end to end, including the unglamorous parts (rollout, monitoring, docs).
- **Technical judgment**: you chose sensibly under constraints and can defend the choice.
- **Collaboration and influence**: you got alignment without a title doing the work for you.
- **Growing others**: mentoring, reviews, raising the bar.
- **Delivery**: you shipped, managed risk and communicated early.
- **Self-awareness**: you can talk about mistakes without defensiveness.

#### Mobile-specific angles senior interviewers like

- Release mechanics: you can't hot-fix a binary, so risk management (staged rollouts, feature flags, kill switches) shows up in good stories.
- Two platforms: keeping Android and iOS consistent is a natural cross-team story.
- Device and OS fragmentation, store review and policy deadlines as real constraints.
- Client metrics as outcomes: crash-free sessions, ANR (Application Not Responding, Android's frozen-UI error) or hang rate (the iOS equivalent), cold start, app size, conversion in a funnel.

**Pitfalls and red flags**
- Bringing a mid-level story (a bug you fixed alone) to a "leadership" question.
- Stories where everything went smoothly; senior work always has friction, and the interviewer wants to see how you handled it.
- Claiming scope you didn't have; the follow-ups will expose it.

**Likely follow-ups**
- *How do I know which level I'm being assessed at?* Ask the recruiter which competencies the round covers and what level the role is calibrated to; it is a normal question.
- *Can a senior candidate use stories from a smaller company?* Yes. Scope is relative: a startup story where you set the direction for the whole mobile app is strong evidence.

</details>

### 2. How do you structure a STAR answer for a senior or staff round?

<details>
<summary>Answer</summary>

**In short:** Keep STAR (Situation, Task, Action, Result), but weight it differently. Spend little time on Situation, make the Task about the **problem and the stakes**, put most of the time into Action with the **options you considered, who you had to bring along and why you decided as you did**, end with a **measured Result**, and add a short **Reflection**. Time-box the first telling to about **2-3 minutes** and let the interviewer pull on the threads they care about.

#### STAR with senior weighting

| Part | What to say at senior level | Share of a 2.5 min answer |
|---|---|---|
| Situation | One or two sentences: product, scale, why it mattered | ~10% (15 s) |
| Task | The problem, the stakes, what you owned and what was ambiguous | ~10% (15 s) |
| Action | Options and trade-offs, how you aligned people, key decisions, what you personally did | ~50% (75 s) |
| Result | Before and after numbers, plus what changed for the team | ~20% (30 s) |
| Reflection | What you'd do differently or what you now do by default | ~10% (15 s) |

#### The five senior ingredients to check before an interview

1. **Scope**: how many people, teams, users or platforms did it touch?
2. **Ambiguity**: what was unclear at the start and how did you make it clear?
3. **Influence**: who disagreed or needed convincing, and how?
4. **Trade-offs**: at least two options, and why you rejected one.
5. **Measurable outcome**: a baseline and a result ("crash-free sessions from 99.1% to 99.7% over four weeks"), or a clear proxy if you can't share numbers.

If a story lacks two of these, it is probably a mid-level story.

#### A skeleton you can reuse

```text
S: "On a <type> app with <scale>, <problem> was costing <impact>."
T: "I owned <scope>. The hard part was <ambiguity / conflict / constraint>."
A: "I looked at <option A> and <option B>. I chose <B> because <reason>,
    accepting <cost>. To get <people> on board I <action>.
    I personally <concrete technical work>."
R: "<metric> went from <x> to <y>. <Process / team change> stuck."
Reflection: "Next time I would <specific change>."
```

#### Time-boxing

- Practise out loud with a timer. Most people's first version runs 5-6 minutes.
- Cut background, keep decisions. Interviewers rarely need the org chart.
- End cleanly ("...and that's the outcome; happy to go deeper on the rollout or the disagreement") so they know you're done and get a menu of follow-ups.
- In a 45-minute round you may get only 4-5 questions; a long answer costs you a whole competency.

**Pitfalls and red flags**
- Situation monologue: a minute of context before anything happens.
- Action that lists tasks without decisions ("then I wrote the code, then I tested it").
- A Result that is only "it shipped" with no measure of whether it worked.
- No reflection, or a fake one ("I wouldn't change anything").

**Likely follow-ups**
- *What if I can't share real numbers?* Use relative values ("cut cold start by about a third") or proxies (support tickets, review complaints), and say why you're rounding.
- *Should every answer be STAR?* For "tell me about a time" questions, yes. For "how do you approach X", give your principle first, then a short real example.

</details>

### 3. How do you build a story bank that covers every theme?

<details>
<summary>Answer</summary>

**In short:** Write down **8-10 real stories**, each with a one-line STAR summary and its numbers, then map them against the themes senior rounds ask about. Each story should cover two or three themes, every theme should have at least two stories, and no single project should supply more than three stories, so you don't sound like a one-project engineer.

#### Step 1: mine your last few years

Go through releases, incident channels, design docs, performance reviews and big pull requests. Good raw material:

- A migration you drove (UI toolkit, concurrency model, modularisation, build system).
- A production incident.
- A cross-platform or cross-team feature.
- A decision you argued against, or one you got wrong.
- Someone you helped grow.
- A project that was cut, paused or re-scoped.
- A quality or process change you introduced.

#### Step 2: write each story as a card

```text
Title:     "Offline cart sync rewrite"
One line:  Replaced fragile cart sync with a queue + conflict rules on both platforms
S/T:       15% of carts lost items after reconnecting; I owned the fix across Android and iOS
A:         Compared server-wins vs merge rules, wrote the design doc, paired with iOS lead
R:         Lost-item reports down ~90%; checkout conversion +2.1% in the A/B test
Lesson:    Write the sync contract before either platform writes code
Themes:    ambiguity, cross-platform alignment, trade-offs, influence
```

#### Step 3: map stories to themes

| Story | Disagreement | Influence | Ambiguity | Mentoring | Cross-team | Pushback | Tech debt | Incident | Failure | Feedback |
|---|---|---|---|---|---|---|---|---|---|---|
| Offline cart sync | | x | x | | x | | | | | |
| Crash spike after release | | | | | | | | x | x | |
| Modularisation proposal | x | x | | | x | | x | | | |
| Coaching a new hire | | | | x | | | | | | x |
| Cutting a launch feature | | | | | | x | | | | |
| Killing a custom chart library | x | | | | | | x | | x | |

Gaps in a column tell you what to dig up before the interview.

#### Step 4: rehearse variations

For each story, practise a 2-minute version and a 30-second version, and know the "deep cuts": the exact metric, the option you rejected, the person who disagreed, and what you'd change. Then practise answering a question *from* the bank: hear "tell me about a time you had to influence another team" and pick the card in a few seconds.

**Pitfalls and red flags**
- One hero project reused for every answer.
- Stories older than five or six years for a senior role, unless they are clearly the best evidence.
- Memorised scripts that sound recited; memorise the facts and decisions, not the sentences.
- Stories where you can't remember the numbers.

**Likely follow-ups**
- *What if I've never had a dramatic conflict or failure?* Smaller ones count: a review disagreement that changed a design, an estimate you missed. Be specific about what you learned.
- *Can one story answer two questions in the same interview?* Avoid it; reusing a story signals a thin bank. Use another angle or another story.

</details>

### 4. How do you handle deep follow-up probing, and how do you talk about "I" vs "we"?

<details>
<summary>Answer</summary>

**In short:** Senior interviewers spend more time on follow-ups than on your first answer, because that is where rehearsed stories break. Answer follow-ups briefly and concretely, admit what you don't remember, and don't inflate. Say **"we"** for the team's goal and outcome and **"I"** for your own decisions and work, and name other people's contributions plainly. The interviewer is hiring you, not your team, but they also notice whether you give credit.

#### Common probes and what they test

| Probe | What it tests | A good response |
|---|---|---|
| "Why that option and not X?" | Real judgment vs hindsight | The constraint that ruled X out at the time |
| "What did *you* do, specifically?" | Inflated ownership | Two or three concrete actions with your name on them |
| "Who disagreed? What did they say?" | Whether conflict was real | Their best argument, fairly stated |
| "How did you measure that?" | Made-up numbers | Tool, baseline, time window |
| "What would you do differently?" | Self-awareness | A specific change, not "start earlier" |
| "What happened after you left / six months later?" | Lasting impact | Honest status, even if it decayed |
| "What if the PM had said no?" | Flexibility | Your fallback plan |

#### Techniques

- **Short answers to follow-ups**: 20-40 seconds. If they want more, they'll ask.
- **"I don't remember the exact number, it was roughly..."** is fine. Inventing precision is not.
- **Clarify the question** if it is ambiguous: "Do you mean the technical decision or how I got buy-in?"
- **Stay consistent**: the details you give in minute 20 must match minute 2.
- **Volunteer a weakness** in the story before they find it: "In hindsight we rolled out too fast; here's why."

#### "I" vs "we" in practice

```text
Weak:   "We decided to move to a shared module and we built it."
Better: "The team agreed we needed one source of truth for pricing rules.
         I wrote the proposal, prototyped the shared module and ran the
         review with both platform leads. Priya built the iOS integration;
         I did Android and the test suite. We shipped it in six weeks."
```

- Use "I" for decisions, proposals, code, conversations you led.
- Use "we" for the team's goal and the combined result.
- Name collaborators' contributions; it shows you notice and value others, a strong senior signal.
- If you were one contributor among several, say so and focus on your part. Overclaiming is a common red flag and easy for an interviewer to spot.

**Pitfalls and red flags**
- "We" for everything, so your contribution is invisible.
- "I" for everything, including things a team of eight did.
- Getting defensive when probed; treat probes as interest, not attack.
- Changing details between the first telling and the follow-ups.

**Likely follow-ups**
- *What if the interviewer keeps digging into a part I wasn't involved in?* Say so: "That part was owned by the backend team; what I know is...". Honesty about boundaries scores better than guessing.
- *Is it OK to say I was wrong during the story?* Yes; it is often the strongest part of a senior answer.

</details>

---

## Technical Leadership and Influence

### 5. Tell me about a technical disagreement with a peer or a staff engineer.

<details>
<summary>Answer</summary>

**In short:** Pick a disagreement about something that mattered (architecture, a library, a rollout plan), state the other person's view fairly, and show how you moved it from opinion to **evidence**: a prototype, a measurement, a written comparison. End with a decision both of you could commit to, even if it wasn't yours, and a relationship that stayed good.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Technical judgment | You understood the trade-off, not just your preference |
| Respect | You can state the other side's best argument |
| Evidence over rank | You disagreed with a more senior person using data, not deference or stubbornness |
| Commitment | "Disagree and commit" when the decision went the other way |

#### Model answer (fictional scenario)

- **S:** "On a travel-booking app with about 2M monthly users, our staff engineer proposed moving all screen state into one global store shared by Android and iOS feature teams."
- **T:** "I led the search and results area, the biggest consumer of that state. I thought a global store would slow builds and couple unrelated features, but I was a senior engineer disagreeing with a staff engineer's proposal."
- **A:** "First I asked for a 30-minute session to understand the problem they were solving: inconsistent filters between screens after the OS killed the app in the background or the user relaunched it. That was real. Then I wrote a one-page comparison of their global store against screen-scoped state plus a shared, persisted filter repository. I built a small prototype of both in our search module on Android, and an iOS colleague did the same, and measured incremental build time and how many files a typical filter change touched. The global store touched three times as many modules. I shared the numbers before the architecture review, not in it, so nobody was surprised."
- **R:** "We adopted the shared repository for cross-screen data and kept state screen-scoped. The filter-mismatch bug class disappeared, and incremental builds for the search module stayed under a minute. The staff engineer later asked me to co-write the state-management guideline."
- **Reflection:** "I'd now start with the prototype instead of the debate; it would have saved a week of comments on the doc."

#### The pattern

```mermaid
flowchart LR
    A["Understand their goal"] --> B["Agree on criteria"]
    B --> C["Gather evidence: prototype, metrics"]
    C --> D["Share before the meeting"]
    D --> E["Decide and commit"]
    E --> F["Follow up: guideline, retro"]
```

Agreeing on the **criteria** first (build time, testability, consistency) turns "my idea vs yours" into "which option scores better".

**Pitfalls and red flags**
- A "disagreement" where the other person was simply wrong and you were a hero.
- Escalating to a manager as the first move.
- Winning the argument but damaging the relationship, or not mentioning the relationship at all.
- No example of committing to a decision you disagreed with.

**Likely follow-ups**
- *What if the data had supported their option?* "Then I'd have backed it publicly; the goal was the right answer, not my answer."
- *What if you'd still disagreed after the evidence?* Say who decides (often the tech lead or an architecture review), make your concerns visible in writing, then commit and watch the risk you raised.
- *How do you disagree in code review?* See [Coding & Scenarios Q23](22-coding-scenarios.md).

</details>

### 6. Tell me about a time you influenced a decision without having authority.

<details>
<summary>Answer</summary>

**In short:** Influence without authority comes from **understanding what the other team cares about, making the change cheap for them, and building a small coalition before the formal ask**. Choose a story where you couldn't simply assign work: another team, another platform, a PM's roadmap. Show the steps and the outcome, ideally with something that lasted.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Empathy for incentives | You framed the change in the other team's terms |
| Lowering cost | You did groundwork so "yes" was easy |
| Persistence | You kept going after the first "not now" |
| Outcome | Adoption, not just agreement |

#### Model answer (fictional scenario)

- **S:** "On a food-delivery app, every feature team shipped its own analytics events with inconsistent names on Android and iOS. Product analysts spent days each release reconciling funnels."
- **T:** "I was a senior engineer on the checkout team. I had no authority over the other five feature teams or the analytics team, but checkout funnels were the worst affected."
- **A:** "I interviewed two analysts to quantify the cost: about three days per release on reconciliation. I proposed a typed event schema in a shared definition file that generated Kotlin and Swift code, so a misspelled event became a compile error. Instead of asking every team to migrate, I migrated checkout myself on both platforms as a reference and wrote a codemod (a script that rewrites code automatically) for the common cases. I then picked the two teams with the most analytics bugs and offered to pair on their migration. With three teams using it, I presented the before and after funnel quality at the mobile guild (the cross-team forum for mobile engineers) and asked for it to become the default for new events only."
- **R:** "Within two quarters all teams used it for new events; reconciliation time dropped from about three days to half a day per release. The analytics team took over ownership of the schema."
- **Reflection:** "I underestimated how much the 'new events only' compromise mattered. Asking for a full migration up front would have failed."

#### Influence tactics that work

| Tactic | Example |
|---|---|
| Speak their language | Analysts care about trust in data; managers about time saved |
| Go first | Migrate your own area as proof |
| Make it cheap | Codemods, templates, pairing, docs |
| Start small | Opt-in, new code only, one pilot team |
| Find allies early | One respected engineer on each platform |
| Make it visible | Show a metric that moved, in a forum that matters |
| Hand it off | Ownership moves to the natural owner so it survives you |

**Pitfalls and red flags**
- "I convinced my manager to tell them to do it" (that is borrowed authority).
- Influence that ended at a meeting and never became adoption.
- Ignoring the cost to the other team.
- Taking all the credit for a change many people carried.

**Likely follow-ups**
- *What if a team refused?* "I asked what would make it worth it for them; one team needed offline event batching first, so we added it."
- *How do you know you have influence on a team?* People bring you problems early and ask for your review on decisions you're not formally part of.

</details>

### 7. Tell me about a time you faced ambiguity and set the technical direction.

<details>
<summary>Answer</summary>

**In short:** Show how you turned a vague goal ("make the app faster", "support offline") into a **defined problem, a measurable target, options and a phased plan**, and how you got agreement on it. The interviewer wants to see that you reduce ambiguity for others instead of waiting for someone to hand you a spec.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Problem framing | You asked "what problem, for whom, how will we know?" |
| Data gathering | You measured before you proposed |
| Decision quality | You compared options and named what you deferred |
| Communication | A written direction others could follow |
| Adaptation | You changed course when new facts arrived |

#### Model answer (fictional scenario)

- **S:** "Leadership at a news app with 5M monthly users said 'the app feels slow' after a drop in session length. There was no owner, no metric and no definition of slow."
- **T:** "I volunteered to lead a two-week investigation and propose a direction for both platforms."
- **A:** "I broke 'slow' into measurable parts: cold start, time to first article, scroll smoothness and image load time. I pulled production metrics for Android and iOS and found that cold start was fine but time to first article was over four seconds on mid-range devices because the home feed waited for three sequential API calls. I wrote a short direction doc with three options: a backend aggregation endpoint, client-side parallel calls with a cached first screen, or both in phases. I recommended the phased plan: cache-first rendering on the client in the first month, because we controlled it, and the aggregated endpoint in the following quarter. I listed what we would not do yet, such as a full offline mode. I reviewed the doc with the backend lead, both platform leads and the PM, and agreed on one target metric: p75 time to first article under two seconds (p75 is the 75th percentile: three in four app opens are at or below it)."
- **R:** "Phase one took p75 time to first article from 4.2 s to 1.9 s on Android and 3.6 s to 1.6 s on iOS. Session length recovered within a month. The direction doc became the template for later performance work."
- **Reflection:** "I'd add the target metric to a dashboard on day one; for two weeks we argued over numbers pulled by hand."

#### A framework you can describe

```mermaid
flowchart TD
    A["Vague goal"] --> B["Define the problem and who it hurts"]
    B --> C["Measure the baseline"]
    C --> D["Options with trade-offs"]
    D --> E["Recommend a phased plan and non-goals"]
    E --> F["Agree on one success metric"]
    F --> G["Ship phase 1, review, adjust"]
```

**Non-goals** are a strong senior signal: they show you understand that direction is as much about what you won't do.

**Pitfalls and red flags**
- Jumping to a solution ("we rewrote it in a new UI framework") without framing the problem.
- A plan with no success metric.
- Making the decision alone and announcing it.
- Pretending the ambiguity resolved itself.

**Likely follow-ups**
- *How did you decide when to stop investigating?* "I time-boxed it to two weeks and committed to a recommendation with the data I had, marking what was still uncertain."
- *What if leadership wanted a different priority?* Present the trade-off in their terms (user impact, cost, timeline) and let them make an informed call.

</details>

### 8. How have you raised quality or engineering standards across a team?

<details>
<summary>Answer</summary>

**In short:** Strong answers change **systems, not just behaviour**: an automated check, a default in a template, a review checklist, a dashboard people look at. Show the problem in numbers, the standard you introduced, how you got people to adopt it without becoming the "quality police", and how the metric moved and stayed moved.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Diagnosis | You found the root cause of poor quality, not a symptom |
| Leverage | You automated or built it into defaults |
| Adoption | People followed the standard because it helped them |
| Durability | It kept working after you stopped pushing |

#### Model answer (fictional scenario)

- **S:** "On a fitness app with Android and iOS teams of six engineers each, about one in four releases needed a hotfix, mostly regressions in flows nobody had tests for."
- **T:** "As a senior engineer I wanted to cut hotfixes without slowing delivery. I wasn't the team lead and couldn't mandate anything."
- **A:** "I grouped the last twelve hotfixes by cause: eight were regressions in five critical flows (sign-in, workout recording, sync, purchase restore, notifications). Instead of a blanket coverage target, I proposed a small 'critical-path' test suite: UI tests for those five flows on both platforms, run on every pull request, under ten minutes. I wrote the first two tests per platform and a short guide, and added a pull request template item: 'Does this touch a critical flow? Link the test.' I also set up a weekly dashboard of flaky tests, because the fastest way to kill a test suite is to let it go red for no reason."
- **R:** "Over two quarters hotfixes fell from roughly one in four releases to one in twelve. Test runtime stayed under ten minutes, and flaky tests were fixed within a week because the dashboard made them visible. New engineers now add a critical-path test as a matter of course."
- **Reflection:** "I started with a coverage percentage target in my first draft; it would have produced lots of shallow tests. Targeting the flows that actually broke was the real insight."

#### Levers for raising standards

| Lever | Mobile example | Effort to adopt |
|---|---|---|
| Automation in CI | Lint rules, static analysis, UI tests on PRs (see [Xcode, Build & Release Q11](19-xcode-build-release.md)) | Low once set up |
| Defaults and templates | Module template with tests and accessibility checks | Very low |
| Checklists | PR template, release checklist | Low |
| Visibility | Crash-free, ANR or hang, flaky-test dashboards | Low |
| Education | Short internal talks, pairing, written guides | Medium |
| Review culture | Clear blocking vs non-blocking comments (see [Coding & Scenarios Q23](22-coding-scenarios.md)) | Medium |

**Pitfalls and red flags**
- "I told everyone to write more tests."
- Standards that added hours of process for little benefit.
- No metric before or after.
- Policing others' pull requests instead of improving the system.

**Likely follow-ups**
- *How do you handle someone who ignores the standard?* Ask why first; often the standard is costly in their area, and fixing that helps everyone.
- *How do you avoid slowing the team down?* Keep checks fast, automate them, and remove a check that stops earning its keep.

</details>

### 9. How do you mentor and grow other engineers? Give an example.

<details>
<summary>Answer</summary>

**In short:** Good mentoring starts with **what the person wants and needs**, uses real work as the teaching vehicle, and gradually hands over ownership. At senior level, show a specific person, a specific gap, what you did over weeks or months, and a visible outcome for them (they led something, got promoted, became the go-to person), not just "I answered their questions".

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Tailoring | Different approach for different people |
| Delegation | You gave them real ownership, with a safety net |
| Patience and candour | You gave honest feedback, kindly |
| Multiplication | The team's capacity grew, not just one person's |

#### Model answer (fictional scenario)

- **S:** "A mid-level iOS engineer joined our banking app team from an agency background. They wrote good UI code but had never owned a feature end to end, and their pull requests often missed edge cases such as offline states and accessibility."
- **T:** "Our manager asked me to help them grow toward owning features independently within six months."
- **A:** "In our first one-to-one I asked what they wanted: to lead a feature and understand architecture decisions. We agreed on a goal: own the redesign of the statements screen on iOS while I owned Android. I set up a weekly 30-minute session. Early on I paired on their design doc and asked questions rather than giving answers: 'What happens with no network? With a very large font?' I gave review comments with the why, and after a few weeks I asked them to review my Android pull requests too, because reviewing teaches you to spot gaps. Halfway through I deliberately let them run the cross-platform sync with design and QA, and I joined only as backup."
- **R:** "They shipped the iOS statements screen on time with no post-release defects, presented it at the team demo, and within the next cycle led a feature on their own. Their review comments became some of the most thorough on the team."
- **Reflection:** "I learned to step back earlier. In the first month I jumped in to fix things myself, which felt helpful but slowed their learning."

#### A mentoring progression

| Stage | What you do | What they do |
|---|---|---|
| Model | Show how you approach a design or debug | Observe, ask |
| Pair | Work together on their task | Drive, you navigate |
| Review | Review their work with reasons | Own the work |
| Delegate | Hand over a whole area, stay available | Lead, involve you when needed |
| Sponsor | Put their name forward for visible work | Take the stage |

**Sponsorship** (putting someone forward for opportunities) is a strong senior and staff signal, beyond advice.

**Pitfalls and red flags**
- Mentoring that is really "I fixed their code".
- No outcome for the mentee.
- Talking about mentees in a condescending way.
- A single generic approach for everyone.

**Likely follow-ups**
- *How do you mentor someone more senior than you in some area?* Mentoring goes both ways; trade expertise (you on mobile architecture, them on backend, say).
- *How do you mentor at scale?* Written guides, talks, templates and well-explained reviews reach more people than one-to-ones.

</details>

---

## Delivery, Scope and Trade-offs

### 10. Tell me about leading a cross-team project, including keeping Android and iOS aligned on one feature.

<details>
<summary>Answer</summary>

**In short:** Show how you created **one shared definition of the feature** (requirements, API contract, analytics, edge cases), a **single plan with clear owners per platform and per team**, a regular rhythm for surfacing divergence early, and a coordinated release. Cross-platform alignment is a classic mobile senior story because the failure mode is so common: two apps that behave slightly differently and confuse users, support and analytics.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Coordination | Clear owners, dependencies and a shared timeline |
| Shared contracts | API, analytics and behaviour defined once, before code |
| Early detection | You found divergence in week two, not in QA |
| Release management | Flags, staged rollout, monitoring on both platforms |
| Communication | Stakeholders always knew the status and risks |

#### Model answer (fictional scenario)

- **S:** "A ride-sharing app wanted scheduled rides: book now, ride later. It needed changes from the backend, payments, notifications, and both mobile teams, about 14 engineers, with a launch date tied to a marketing campaign."
- **T:** "I was the mobile lead for the feature: I owned the Android work and the overall mobile plan, with an iOS counterpart owning iOS."
- **A:** "Before any code, I ran a requirements walkthrough with the PM, designer, backend lead and iOS lead, and we turned the product requirements document (PRD) into a shared behaviour spec: every state (scheduled, driver assigned, cancelled, payment failed), every edge case (time zones, the app killed before the ride, notification permission denied) and the exact analytics events. Backend and mobile agreed the API contract as a schema first, and backend shipped a mock server so both apps could build against it in parallel. We kept one board with Android and iOS tickets side by side for each state. Twice a week the iOS lead and I demoed our builds to each other on real devices, which caught two differences early: iOS showed times in the device zone and Android in the pickup zone, and Android allowed cancelling closer to pickup than iOS. Both went back to the spec, not to whichever platform was 'right'. For release we put the feature behind a remote flag, shipped both binaries two weeks early with the feature switched off (a 'dark' launch), then turned it on for 5% of users per city while watching crashes and booking errors on both platforms."
- **R:** "We launched on the campaign date. In the first month scheduled rides were 8% of bookings in launch cities, with support tickets about the feature below the target the PM set. The shared behaviour spec became the template for later cross-platform features."
- **Reflection:** "I'd involve QA in writing the spec; they found three edge cases late that they could have flagged on day one."

#### Keeping two platforms aligned

```mermaid
flowchart TD
    PRD["PRD"] --> SPEC["Shared behaviour spec: states, edge cases, copy, analytics"]
    SPEC --> API["API contract + mock server"]
    API --> AND["Android build"]
    API --> IOS["iOS build"]
    AND --> DEMO["Side-by-side demos twice a week"]
    IOS --> DEMO
    DEMO -->|divergence| SPEC
    DEMO --> FLAG["Ship dark behind a flag"]
    FLAG --> ROLL["Staged enablement, shared dashboard"]
```

Useful practices to mention:

| Practice | Why it helps |
|---|---|
| One behaviour spec for both platforms | Settles disagreements by reference, not opinion |
| Contract-first API with a mock | Neither app is blocked on the backend |
| Shared analytics definitions | Funnels comparable across platforms |
| Paired tickets per state | Progress and gaps visible at a glance |
| Cross-platform demos | Divergence found early and cheaply |
| Platform-native UX where it matters | Aligned behaviour, native look (back navigation, pickers, permissions) |
| Shared code where it pays off | Business rules in a shared module, if the team already uses one (see [What's New Q12](21-whats-new-trending.md)) |
| Remote flag plus staged rollout | Coordinated launch despite different store review timing (see [Xcode, Build & Release Q9](19-xcode-build-release.md)) |

"Aligned" does not mean pixel-identical. A good answer distinguishes **behaviour and data**, which must match, from **platform conventions**, which should feel native.

**Pitfalls and red flags**
- "Android finished first, so iOS copied it."
- No mention of the backend contract or analytics.
- Launching both platforms on store approval day without a flag.
- A project where you only coordinated meetings and can't describe any technical decision.

**Likely follow-ups**
- *What if one platform falls behind?* Surface it early, decide with the PM whether to launch on one platform first behind the flag or move the date, and don't let quality slip to catch up.
- *Would you share code between the platforms?* It depends on the team's skills and existing setup; see [What's New Q17](21-whats-new-trending.md) for the trade-offs.
- *How do you handle different store review timing?* Submit early, ship dark, enable remotely.

</details>

### 11. Tell me about a time you pushed back on product scope or a deadline.

<details>
<summary>Answer</summary>

**In short:** Push back with **options, not a "no"**: explain the risk in business terms, offer two or three ways to hit the goal (cut scope, phase it, move the date, add people where it actually helps), and let the decision-maker choose with full information. Then deliver what you agreed to. Interviewers want to see that you protect quality and users without being a blocker.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Business understanding | You knew why the date or scope mattered |
| Early warning | You raised it as soon as you saw it |
| Options | You came with a menu of trade-offs |
| Collaboration | You and the PM solved it together |
| Delivery | You met the revised commitment |

#### Model answer (fictional scenario)

- **S:** "Our PM on a grocery app committed to launching a loyalty programme for a holiday campaign in six weeks: points, tiers, a rewards catalogue and a new wallet screen, on Android and iOS."
- **T:** "I was the senior engineer estimating mobile work. My breakdown came to about ten weeks with the current team, and the tiers logic carried risk because the backend rules weren't final."
- **A:** "I shared the estimate in the first week with the breakdown, not just a number, so the PM could see where the time went. I asked what the campaign actually needed: the goal was to get users enrolled and earning points before the holiday. I offered three options: (1) launch earning and a points balance in six weeks, with tiers and the catalogue in a follow-up release; (2) launch everything in ten weeks and miss the campaign; (3) launch everything in six weeks by cutting test coverage and accessibility work, which I said I wouldn't recommend because points are money to users. The PM took option one to stakeholders with my write-up, and we agreed on a date for phase two."
- **R:** "Phase one launched a few days before the campaign with no critical bugs. Enrolment hit the campaign target, and phase two shipped five weeks later. The PM started bringing me into scoping before commitments were made."
- **Reflection:** "The real fix was getting engineering into planning earlier; I proposed a short feasibility check before any external commitment, and we kept doing it."

#### Shaping the options

| Lever | When it works | Risk |
|---|---|---|
| Cut or phase scope | Goal can be met with a subset | Phase two never happens; agree a date |
| Move the date | Date is internal | Lost opportunity |
| Add people | Work is parallel and people know the codebase | New people slow things down at first |
| Reduce quality | Almost never | Bugs, incidents, trust; say so plainly |
| Feature flag and dark launch | Store review or rollout risk | Flag debt; plan the clean-up |

**Pitfalls and red flags**
- "I told them it couldn't be done."
- Raising the risk two days before the deadline.
- Silently cutting quality to hit the date.
- No understanding of why the deadline existed.

**Likely follow-ups**
- *What if the PM insisted on everything by the date?* Escalate together with a clear trade-off write-up; if leadership accepts the risk knowingly, commit and manage it visibly.
- *How do you estimate under uncertainty?* Break work down, give ranges, name the unknowns, and re-estimate when they resolve (see [Coding & Scenarios Q24](22-coding-scenarios.md) for process context).

</details>

### 12. How do you balance tech debt against feature work? Give a real example.

<details>
<summary>Answer</summary>

**In short:** Treat tech debt as a **business problem with a cost**, not an engineering grievance. Quantify what it costs (slower delivery, incidents, crashes, onboarding time), fix it **incrementally alongside feature work** where possible, and agree an explicit budget with the PM. A strong example names the debt, its measurable cost, the plan, and the result.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Prioritisation | You picked the debt that hurt most, not the debt that annoyed you |
| Business framing | You expressed cost in time, incidents or users |
| Incrementalism | No "stop everything for a rewrite" |
| Partnership | The PM agreed and supported the plan |

#### Model answer (fictional scenario)

- **S:** "On a real-estate listings app, every change to the search filters took about twice as long as estimated on both platforms, and filter bugs made up a third of our bug backlog. The filter logic was duplicated across several screens and both apps."
- **T:** "As the senior engineer on search, I wanted to fix it without stopping a roadmap full of filter-related features."
- **A:** "I pulled data from the last two quarters: estimate vs actual for filter tickets and the bug count by area. I showed the PM that each filter feature cost about four extra engineer-days in rework and bugs. I proposed refactoring incrementally: extract filter state into one tested component per platform, migrating one screen at a time, each migration bundled with a feature we were already doing on that screen. We agreed to spend about 20% of search capacity on it for two quarters, tracked on the same board as features."
- **R:** "After the migration, filter tickets came in close to estimate and filter bugs fell by roughly 70%. The next major filter feature, saved searches, took two weeks instead of the four originally estimated."
- **Reflection:** "Showing the PM the cost in engineer-days was what changed the conversation; my earlier 'this code is messy' arguments had gone nowhere."

#### A simple way to prioritise debt

| Debt item | Pain (1-5) | Frequency touched | Risk (incidents, crashes) | Cost to fix | Priority |
|---|---|---|---|---|---|
| Filter logic duplicated | 5 | Weekly | Medium | Medium | High |
| Old image loader | 3 | Rarely | Low | High | Low |
| No tests on sign-in | 4 | Monthly | High | Low | High |
| Legacy build scripts | 2 | Every build | Low | Medium | Medium |

Debt that is **touched often and risky** comes first. Debt in code nobody touches can often wait indefinitely.

**Pitfalls and red flags**
- "We need a full rewrite."
- Debt work done secretly inside feature estimates without telling the PM.
- No measurement of the cost or the result.
- Treating all debt as equally urgent.

**Likely follow-ups**
- *When is a rewrite justified?* Rarely: when the cost of change is extreme, the module is small and well bounded, and you can migrate behind an interface with a rollback path.
- *How do you stop new debt?* Standards and automation (see Q8), plus a clean-up ticket for every feature flag and shortcut, with a date.

</details>

### 13. Tell me about working with design and product on a difficult trade-off.

<details>
<summary>Answer</summary>

**In short:** Show that you treat design and product as partners with legitimate goals, make the **engineering cost and the user impact visible**, and bring alternatives (a prototype, a phased version, a platform-native option) rather than just effort estimates. The best stories end with a solution that served the user better than either original position.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Product sense | You understood the user and business goal behind the design |
| Constructive alternatives | You offered options, often with a quick prototype |
| Platform knowledge | You knew where native patterns help on Android and iOS |
| Trust | Design and PM came back to you early next time |

#### Model answer (fictional scenario)

- **S:** "On a language-learning app, design proposed a new lesson screen with a fully custom gesture-driven card stack and heavy animations, the same on Android and iOS."
- **T:** "I was the senior engineer on the lesson experience. My concerns were cost (around five weeks per platform), accessibility (custom gestures didn't work with screen readers) and performance on low-end Android devices, our largest market."
- **A:** "I asked the designer what the card stack was meant to achieve: it was momentum, making lessons feel quick. I built a two-day prototype with three variants: the full custom stack, a standard pager with one custom transition, and the pager with haptic feedback and a progress animation. We tested them with five users from the research panel and with TalkBack and VoiceOver (the Android and iOS screen readers) on. The pager with haptics and progress animation felt just as quick to users, worked with screen readers and ran smoothly on a low-end test device. I also suggested that back navigation and haptics should follow each platform's conventions rather than be identical."
- **R:** "We shipped the pager variant in about two weeks per platform. Lesson completion rose 6% in the A/B test, and the designer and I set up a short engineering review at the wireframe stage for future features."
- **Reflection:** "Building the prototype was faster than arguing about estimates, and testing with assistive tech on made the accessibility point without me having to argue it."

#### Turning a disagreement into a decision

```mermaid
flowchart LR
    A["Understand the goal behind the design"] --> B["Make cost and risk visible"]
    B --> C["Prototype 2-3 variants"]
    C --> D["Test with users, devices, accessibility"]
    D --> E["Decide together"]
    E --> F["Process change: earlier engineering input"]
```

**Pitfalls and red flags**
- "Design wanted something unrealistic, so I said no."
- Only talking about effort, never about the user.
- Insisting both platforms look identical, or that they must differ, without a reason.
- No follow-through on the relationship.

**Likely follow-ups**
- *What if the designer still preferred the original?* Agree on a metric and test both, or ship the cheaper version first and invest more if the data supports it.
- *How do you work with a PM who keeps changing requirements?* Make the cost of each change visible, agree a cut-off for the current release, and keep a parking lot for later.

</details>

### 14. Tell me about a time you decided to stop or kill a project.

<details>
<summary>Answer</summary>

**In short:** Killing or pausing work is one of the clearest senior signals because it needs **judgment and courage**: you looked at evidence, recognised sunk cost, proposed stopping, and handled the people side and the clean-up. Show the signal that told you, how you made the case, how you salvaged what was valuable, and what the team did with the freed capacity.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Judgment | You recognised the evidence and ignored sunk cost |
| Courage | You raised it, even though it was your own or a leader's project |
| Communication | You made the case clearly and respectfully |
| Clean exit | Code removed, flags cleaned up, learnings written down |
| Redirection | The capacity went to something more valuable |

#### Model answer (fictional scenario)

- **S:** "Our team on a personal-finance app spent two months building a custom charting library for Android and iOS so spending charts would look identical on both platforms and support future interactive features."
- **T:** "I had proposed the library, and I was leading it."
- **A:** "At the two-month mark I compared progress with the plan: we had line and bar charts, but accessibility support, animations and large-dataset performance were all behind, and the remaining estimate had grown from one month to three. Meanwhile, the platform charting options and an existing open-source library on each platform covered about 90% of what the product needed. I wrote a one-page note to my manager and the PM: what we'd built, what remained, the revised cost, and two options: continue for three more months or switch to the platform libraries with a thin shared styling layer in about three weeks. I recommended switching, said plainly that the original proposal had been mine, and listed what we'd keep: the chart data models, the colour and formatting tokens, and the test datasets."
- **R:** "We switched and shipped the new spending insights a quarter earlier than the custom path would have allowed. We deleted about 9,000 lines of library code across both platforms, and the two engineers on the library moved to the budgeting feature, which became the top-rated part of the next release."
- **Reflection:** "I should have set a checkpoint with explicit stop criteria at the start; then stopping would have been a planned decision, not an uncomfortable one."

#### Signals that a project should stop

| Signal | Example |
|---|---|
| Estimate keeps growing | Remaining work doubled twice |
| Goal no longer matters | The business priority changed |
| Cheaper alternative appeared | A platform API or library now covers most needs |
| Early metrics are flat | Experiment shows no user impact after a fair test |
| Key assumption failed | The backend can't support the required latency |

Pre-agreed **stop criteria** ("if we can't hit X by date Y, we revert to the platform component") make these decisions much easier.

**Pitfalls and red flags**
- A story where someone else killed your project and you are still annoyed.
- "We kept going because we'd already invested so much."
- No clean-up: dead code and flags left behind.
- Blaming the team for the overrun.

**Likely follow-ups**
- *How did the team feel?* Acknowledge the disappointment, credit their work publicly, and make sure the reusable parts are visible.
- *How do you tell when to persevere instead?* When the goal still matters, the remaining risk is shrinking, and there is no cheaper way to get the outcome.

</details>

---

## Ownership, Incidents and Feedback

### 15. Walk me through a production incident you handled and its blameless postmortem.

<details>
<summary>Answer</summary>

**In short:** Tell it in two halves. **During the incident**: detect, limit the blast radius (halt the rollout, turn off a flag), communicate, fix. **After**: a blameless postmortem that asks *how the system allowed this* rather than *who did it*, with a timeline, root and contributing causes, and a few owned action items that actually got done. Mobile adds a twist: you can't roll back a binary already on devices, so mitigation leans on rollout controls, flags and server-side fixes.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Calm, structured response | Mitigate first, investigate second |
| Mobile release knowledge | Rollout halts, flags, server-side mitigation, forced update as last resort |
| Communication | Regular updates to support, PM and leadership |
| Blameless culture | System causes, not individuals |
| Follow-through | Action items closed, not just written |

#### Model answer (fictional scenario)

- **S:** "On a fintech app with 3M monthly users, a release rolled out to 20% of Android users and 10% of iOS users crashed just after launch for users whose accounts were created before an old data migration. Crash-free sessions dropped from 99.8% to 97.5% within hours."
- **T:** "I was the on-call mobile engineer and became incident lead for the mobile side."
- **A:** "I confirmed the spike in our crash reporting tool and saw the same stack on both platforms: the new account model treated a field as required, and the API left that field out for those older accounts, so decoding the account response failed. First, mitigation: I halted the staged rollout in Play Console, so no more Android users would get the build, and paused the phased release in App Store Connect, which stops automatic updates (anyone can still download that version manually). That did nothing for users who already had the build, so we worked with the backend team on a server-side change that returned a default value for the missing field, which stopped most crashes within an hour. I posted updates in the incident channel every 30 minutes for support and the PM. Then I wrote and tested a fix that made the field optional with a safe default and added decoding tests with legacy account data, and we shipped it with an expedited App Review request on iOS (Apple's fast track for critical fixes) and a new staged rollout on Android."
- **R:** "Crash-free sessions were back above 99.7% within a day. Roughly 40,000 users were affected; support had a prepared reply within the first hour."
- **Postmortem:** "I wrote the postmortem in our blameless format. The contributing causes were: no test data for older account types, a model that failed hard instead of falling back, and a rollout that went from 1% to 20% in a day because the crash alert threshold was too loose to fire at 1%. Actions: decoding tests with anonymised fixtures for every account generation, a review-checklist item for any new required field in a network model, and an automated rollout gate on crash-free rate. All three were done within a month, and I checked them off in the follow-up review."
- **Reflection:** "The engineer who wrote the model change felt terrible; the blameless format let us talk about the missing test data instead of the person."

#### Incident response on mobile

```mermaid
flowchart TD
    A["Detect: crash or error spike"] --> B["Mitigate: halt rollout, flip flag, server-side fix"]
    B --> C["Communicate: incident channel, support, status"]
    C --> D["Fix: patch release, expedited review, staged rollout"]
    D --> E["Verify: metrics back to baseline"]
    E --> F["Blameless postmortem"]
    F --> G["Owned action items, tracked to done"]
```

Platform levers worth knowing: halting a Play staged rollout stops any more users from getting the release, but users who already updated stay on that version; an App Store phased release only throttles automatic updates, can be paused for up to 30 days in total, and anyone can still download the new version manually during it, so pausing slows exposure rather than stopping it. See [Xcode, Build & Release Q9](19-xcode-build-release.md), plus [System Design Q11](20-system-design.md) for forced updates, and [Coding & Scenarios Q13](22-coding-scenarios.md) for the debugging side.

#### A blameless postmortem template

| Section | Content |
|---|---|
| Summary | What happened, impact, duration |
| Timeline | Detection, key decisions, mitigation, resolution, in UTC |
| Root cause and contributing factors | Technical and process causes, no names as blame |
| What went well | Detection, communication, tooling |
| What went poorly | Gaps that slowed detection or recovery |
| Action items | Few, specific, owned, dated |

**Pitfalls and red flags**
- Blaming a teammate, QA, or "the backend".
- Fixing forward with no mitigation while users kept crashing.
- A postmortem with fifteen action items and none completed.
- No customer or support communication.

**Likely follow-ups**
- *How do you decide between a hotfix and a server-side mitigation?* Whichever stops user harm fastest with the least risk; often both, in that order.
- *What does "blameless" mean if someone clearly made the mistake?* People act on the information and tools they had; the question is why the system let a reasonable action cause harm.

</details>

### 16. Tell me about a failure or mistake you owned.

<details>
<summary>Answer</summary>

**In short:** Pick a **real** mistake with real consequences (not a disguised strength), own your part without excuses, show how you limited the damage and told people quickly, and spend a good share of the answer on **what changed afterwards** in how you or the team work. At senior level, a mistake in judgment (a wrong technical bet, a missed risk) is often a better story than a typo-level bug.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Honesty | A real failure, plainly stated |
| Ownership | "I" for the mistake, no deflection |
| Speed of disclosure | You raised it early, before being asked |
| Learning | A specific, lasting change in behaviour or process |
| Proportion | Neither dismissive nor self-flagellating |

#### Model answer (fictional scenario)

- **S:** "On a messaging app, I led the move from a home-grown local database layer to the platform-recommended persistence library on Android, and I advised the iOS team on a matching approach."
- **T:** "I owned the migration plan and estimated it at six weeks."
- **A:** "I tested the migration against a fresh install and against our largest test account, but not against databases that had been through several older schema versions. That was my judgment call to save time. Two weeks into the staged rollout, we saw a small rise in reports of missing message history on long-lived installs. I told my manager and the PM the same day that it was likely the migration and that the gap was in my test plan. I paused the rollout, wrote a recovery that re-imported messages from the old tables, which we had kept for exactly this reason, and wrote down exactly which schema paths I'd skipped."
- **R:** "No data was permanently lost, but about 0.5% of users on that build saw missing history for a few days, and the full migration took ten weeks instead of six. I added multi-version upgrade testing to our migration checklist, with real anonymised schema snapshots from each past version."
- **Reflection:** "The lesson I carry: when a migration touches user data, the slowest test is the one you can't skip. Keeping the old tables for a release was the one thing that saved us, and I now plan rollbacks for every data migration."

#### Structure for failure stories

| Part | Emphasis |
|---|---|
| What went wrong | One or two sentences, plain language |
| Your part in it | Specific decision you got wrong |
| Damage control | How quickly you disclosed and limited impact |
| Fix | What you did to recover |
| Lasting change | The process or habit that changed, with evidence it stuck |

**Pitfalls and red flags**
- "My biggest weakness is that I care too much."
- A mistake that was really someone else's.
- Minimising impact ("it wasn't a big deal").
- No change afterwards.
- A failure so severe and recent that it raises concerns without showing growth.

**Likely follow-ups**
- *How did your manager react?* Be honest; good answers show you told them before they found out.
- *Has the lesson been tested since?* Give a later example where the new habit caught a problem.
- See [Coding & Scenarios Q19](22-coding-scenarios.md) for the shorter, entry-level version of this question.

</details>

### 17. Tell me about a time you gave difficult feedback.

<details>
<summary>Answer</summary>

**In short:** Show that you gave feedback **early, privately, specifically and kindly**, focused on behaviour and impact rather than personality, listened to the other person's side, agreed on a next step, and followed up. Feedback to a peer or someone more senior is a stronger senior signal than feedback to a junior, because you had no authority to fall back on.

#### What the interviewer is assessing

| Signal | What a strong answer shows |
|---|---|
| Courage | You raised it instead of hoping it would go away |
| Care | You wanted the person to succeed |
| Specificity | Concrete examples and impact |
| Listening | You learned something from their side |
| Follow-through | You checked in and the situation improved |

#### Model answer (fictional scenario)

- **S:** "On a health-tracking app, a very capable senior Android peer often left blunt review comments that discouraged two newer engineers; one had started avoiding submitting pull requests to our module."
- **T:** "I wasn't their manager, but I worked closely with them and cared about both the team and our working relationship."
- **A:** "I asked for a private chat and used a simple structure: situation, behaviour, impact. I said: 'In the last few weeks, on the sync and settings pull requests, several comments said things like "this is wrong, redo it" without an explanation. I've noticed the newer engineers are now waiting days to ask for reviews, which slows us down.' Then I asked how they saw it. They said they were overloaded and writing reviews quickly between meetings, and they hadn't realised the effect. We agreed they'd use 'blocking' and 'nit' labels with a one-line reason, and I'd take over half their review load for a month. I also suggested the team adopt shared review guidelines so it wasn't about one person."
- **R:** "Within a month, review turnaround on the module improved, and the newer engineers were submitting regularly again. The peer later said the conversation helped and asked me to flag anything else directly."
- **Reflection:** "I waited about three weeks before speaking up; I'd raise it after the first week now."

#### A feedback structure (SBI: Situation, Behaviour, Impact, plus a next step)

| Step | Example |
|---|---|
| Situation | "In last Tuesday's design review..." |
| Behaviour | "...you cut in before the iOS lead finished three times." |
| Impact | "They didn't share their concern about the API, which we found later in QA." |
| Ask and listen | "How did it look from your side?" |
| Next step | Agree one concrete change and a check-in |

See [Coding & Scenarios Q23](22-coding-scenarios.md) for giving feedback in code review specifically.

**Pitfalls and red flags**
- Feedback given publicly or by escalating first.
- Vague feedback ("be nicer").
- No listening: the other person's view is missing from the story.
- A story where the feedback was really a complaint about personality.

**Likely follow-ups**
- *What if they had rejected the feedback?* Restate the impact once, respect their view, and if the impact continued, involve their manager transparently, telling them first.
- *Tell me about receiving difficult feedback.* Have a matching story where you changed something because of it.

</details>

---

## Senior vs Staff Expectations and Closing

### 18. How do senior and staff expectations differ in these rounds?

<details>
<summary>Answer</summary>

**In short:** Both levels need strong ownership and collaboration. The difference is **scope and leverage**: a senior engineer is expected to lead a feature area or project and make the people around them better; a staff engineer is expected to shape direction across several teams, find and frame problems nobody owns, and create leverage (platforms, standards, decisions) that outlasts any single project. Pick stories, and frame them, at the level you're interviewing for.

#### Expectations by level

| Dimension | Senior | Staff |
|---|---|---|
| Scope | A feature area, a module, one or two teams | Multiple teams, the mobile platform, cross-org initiatives |
| Problems | Solves well-defined but hard problems | Finds and defines the problems, sets the agenda |
| Time horizon | Weeks to a quarter | Quarters to years |
| Influence | Peers, PM, design, the other platform | Engineering leadership, multiple teams, sometimes outside the company |
| Technical output | Designs and builds key parts | Writes the direction; reviews and unblocks many designs |
| Growing others | Mentors individuals | Grows senior engineers, shapes hiring and standards |
| Typical story | "I led the offline sync rewrite across Android and iOS" | "I identified that five teams were building sync differently and drove a shared approach" |

#### How to frame the same story at each level

```text
Senior framing:
"I led the migration of our checkout to the new UI toolkit on Android and
coordinated with the iOS lead so both shipped in the same quarter."

Staff framing:
"I noticed every team was migrating to the new UI toolkit differently, with
duplicated components and no shared accessibility rules. I wrote the
migration strategy for all six feature teams, set up a shared component
library owned by the platform team, and defined the readiness criteria that
leadership used to plan the quarter."
```

#### What staff interviewers often probe

- **Problem finding**: "How did you know this was the most important problem?"
- **Organisational navigation**: "Who did you need to convince, in what order?"
- **Trade-offs at business level**: "What did the company give up?"
- **Durability**: "What happened after you moved on?"
- **Saying no**: "What did you decide not to do?"

Company levelling varies: the same title can mean different scope in different places. Ask the recruiter how the role is levelled and which competencies the panel covers.

**Pitfalls and red flags**
- A staff candidate with only feature-level stories.
- A senior candidate overclaiming staff scope, then struggling with follow-ups.
- Focusing on technical brilliance with no evidence of multiplying others.

**Likely follow-ups**
- *What if I'm doing staff-level work with a senior title?* Tell the stories at the scope they really had; scope is what's assessed, not the title.
- *Is staff a management track?* No. It's usually an individual contributor track, though it involves a lot of influence and communication.

</details>

### 19. What questions should you ask the interviewer at senior level?

<details>
<summary>Answer</summary>

**In short:** Ask questions that show you think about **impact, team health and how decisions get made**, and that help you decide whether the role fits. Tailor them to the interviewer (an engineer, an engineering manager, a PM, a director), prepare a few per round, and listen to the answers: they tell you as much as the job description.

#### Questions by interviewer

| Interviewer | Good questions |
|---|---|
| Engineer on the team | What does a typical change look like from ticket to production? What part of the codebase do people avoid, and why? How are Android and iOS kept in sync on a feature? |
| Engineering manager | What would success look like for this role in six and twelve months? How is the mobile team structured (feature teams, platform team)? How do you decide between tech debt and features? How do senior engineers grow here? |
| PM or designer | How early is engineering involved in shaping features? How do you measure whether a feature worked? Tell me about a recent trade-off between scope and quality. |
| Director or leadership | What are the biggest bets for mobile in the next year? How do mobile and backend priorities get aligned? What's the hardest problem the mobile org hasn't solved yet? |

#### Questions that reveal engineering culture

- How often do you release, and how are rollouts and feature flags managed?
- What happened in your last significant incident, and what changed afterwards?
- How are technical decisions made and recorded (design docs, reviews)?
- What does on-call look like for mobile engineers?
- How much code or logic, if any, is shared between Android and iOS, and how did you decide?
- What's the ratio of senior to junior engineers, and how is mentoring handled?

#### Red flags to listen for in the answers

| You hear | It may mean |
|---|---|
| "We don't really do postmortems" | Incidents repeat; blame culture |
| "Product decides, we build" | Little engineering influence |
| "Android and iOS teams don't talk much" | Divergent apps, duplicated work |
| No clear answer on success criteria | The role may be poorly defined |
| "Everything is a priority" | Overload, frequent context switching |

**Pitfalls and red flags**
- "No questions, you've covered everything."
- Questions answered on the careers page.
- Only asking about perks or remote policy in a technical round (save those for the recruiter).
- Asking a long list without listening to the answers.

**Likely follow-ups**
- *When should I ask about compensation?* With the recruiter, not in technical or behavioral rounds.
- *How many questions should I prepare?* Three or four per round, in priority order, as time is usually short. See [Coding & Scenarios Q19](22-coding-scenarios.md) for a basic list.

</details>

---

[⬅ Previous: Company-Wise Questions](25-company-wise-questions.md) · [⬅ Back to index](../README.md) · [Next: Payments & Subscriptions ➡](27-payments-storekit.md)
