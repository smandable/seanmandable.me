---
title: Projects
description: Shipped and in-progress personal projects across iOS, macOS, and the web.
---

<h2 id="debt-descent" style="display:flex;align-items:center;gap:14px"><img src="/app-icons/debt-descent.webp" alt="" width="48" height="48" style="margin:0;width:48px;height:48px;flex:none" />Debt Descent (iOS &amp; macOS, 2026)</h2>

None of the debt-payoff tools I tried did what I wanted. The free web calculators want one balance and one rate and hand back a single number; the apps that do more want to log into your bank. I wanted to put my actual cards and loans in, run the Snowball and the Avalanche method side by side, and see the payoff dates and the interest each one costs, without any of it leaving my own machine.

Debt Descent is that planner, native on iPhone (iPhone Duo included), iPad, and Mac. You add your debts, or point it at a statement PDF or scan the paper one with the camera and let it read them. Set what extra you can put toward them each month and it runs Snowball (the fast, motivating wins) and Avalanche (the least interest) side by side. Pro adds nine more ordering methods. A loan in deferment (a student loan, say) goes in with the date the deferment ends; it sits out of the plan until then, nothing due, and rejoins on its own. It plots every balance falling to zero, tells you your debt-free date and what each method saves, and lets you model windfalls, refinances, and "what if I paid this down right now" against your own numbers.

It's also built for the months after the plan is made. Log payments (or edit them later) and it tracks your progress, including the interest your paydown has already saved. A debt you've covered this cycle says so instead of asking again. If you can't make a payment one month, you can skip it or move it to the next month, and it shows you what that does to your interest and your debt-free date before you commit. When it's worth showing off, a progress card (or one for your year so far) turns your paydown into an image (percent paid off, the descent line, your debt-free date) sized for a feed post, a square, or a story, with a switch that keeps the dollar amounts off it. Post it, or send it to whoever is cheering you on. If one monthly payment covers several debts, a debt-management plan for instance, you group them and log the payment once. It splits to the cent, follows the servicer's schedule when there is one, and records the fee the plan keeps instead of letting it flatter the projection. When you take a refinance you modeled, you apply it in one step rather than re-entering everything. And a Left over card takes your take-home pay, from one income or several, at whatever cadence each is paid, and the bills the plan doesn't track (rent, insurance), shows what's left by the week, month, or year, and lets you save up for something, with the day it's yours and what charging it to your highest-rate card would cost instead. Tell it your paydays and what's in your accounts, and with Pro, Cash ahead looks eight weeks out and names the first payment that would come up short.

### What's underneath

It's one universal SwiftUI app: a single codebase that builds for iOS, iPadOS, and macOS and forks only where the platforms differ, like a tab bar on the phone, a sidebar on the Mac, and drag-to-reorder on the Mac versus Move up / Move down in a debt's menu on touch. The payoff engine is pure and separated from the UI, and it's frozen against golden test vectors generated from the original reference logic, so the math can't drift from one release to the next.

Statement import runs on device: PDFKit pulls the text from a PDF, VisionKit's document scanner captures a paper statement with the camera (iPhone and iPad; a Mac imports a photo instead, and a Continuity Camera capture counts), Vision handles scanned pages and photos, and Apple Intelligence (FoundationModels) extracts the balance, APR, minimum, and due date, with no upload and no API key. Every figure the model returns has to appear verbatim in the text it was shown, so a blurry photo can't invent a balance. Data lives in SwiftData. The promo-APR handling models a 0%-intro card reverting to its full rate on the day the promo ends, and the deferred-interest tracking warns you before a store-card promo turns into a retroactive interest bill. Exports (PDF, calendar `.ics`, JSON, and a CSV of the payment history) and the due-date reminders are all built on stock Apple frameworks. The plan PDF carries the whole plan as a document-level file attachment, so the PDF is also a backup the app can import. The app reads that attachment through CoreGraphics, since PDFKit doesn't expose embedded files, and writes it as an incremental update to the PDF it renders. The calculators on this site write the same attachment in the browser. The progress card renders through SwiftUI's ImageRenderer against its own fixed dark palette, because adaptive colors resolve against whatever appearance the app happens to be in, and a consistent card has to carry its own.

### Privacy

It has no accounts or analytics, and no servers of my own. Your data lives on your device and, if you're signed in to iCloud, syncs through your own private iCloud, where I can't see it. Statements (PDFs, photos, camera scans) are read on device and never uploaded. The app talks only to Apple: iCloud for your own sync, and the App Store to confirm the one-time Pro purchase. (Full [privacy policy](/debt-descent/privacy/), [terms of use](/debt-descent/terms/), and [support](/debt-descent/support/).)

### Status

Debt Descent is on the App Store (currently v1.26). It's free to use, and the free version lets you add debts, run Snowball and Avalanche, see your debt-free date, import or scan a statement, group the debts one payment covers, back everything up to JSON and import a plan from JSON or PDF, track your progress against the plan, skip or defer a month's payment and see what it costs first, skip or defer a bill, keep a card you pay in full every month out of the plan, save up for something, keep notes on each debt, pay a debt weekly or every two weeks, see what each paycheck has to cover (in the app or on the This paycheck widget), put the number of payments due on the app's icon, keep several incomes and accounts in Money, put debts and bills on autopay, lock the app with Face ID, hide the amounts for a screen share, get a weekly backup in your iCloud Drive, log new charges on a card and see what they cost, catch up on payments you haven't logged, see your plan month by month and export it as a CSV, export your payment history as a CSV, ask Siri for your debt-free date or keep it on a widget that logs your next payment in one tap, search Help offline, and share the progress, year, and payoff cards. A one-time **$14.99 Pro** unlock (no subscription, shared across all your devices) adds nine more payoff methods (among them Hybrid, Deadline, and a custom order you set yourself), the what-if tools (including picking a debt-free date and seeing the extra it takes), planned windfalls, putting more toward debt for one month only, Cash ahead, refinance modeling and one-step apply, amortization schedules, PDF export of your plan, payment history, and month-by-month table, calendar export, due-date, payday, and promo notifications, and statement-day balance checks. It's one app for iPhone, iPad, and Mac (iOS/iPadOS 26 or macOS 26 and later), and it works at your text size and with VoiceOver. Through January 27, the code DESCENT27 takes Pro from $14.99 to $11.99 in the US, with a matching lower price in other countries. [Redeem it on the App Store](https://apps.apple.com/redeem?ctx=offercodes&id=6785269702&code=DESCENT27), or enter it in the app under Settings ▸ Redeem a code.

<p style="display:flex;align-items:center;flex-wrap:wrap;gap:10px 18px;">
<a href="https://apps.apple.com/us/app/debt-descent-payoff-planner/id6785269702" data-umami-event="debt-descent-app-store" target="_blank" rel="noopener noreferrer" style="display:inline-block;"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download Debt Descent on the App Store" width="132" height="44" style="height:44px;width:auto;margin:0;" loading="lazy" /><span class="sr-only"> (opens in new tab)</span></a>
</p>

There are four free calculators that run in your browser, with nothing saved or sent: [Snowball & Avalanche](/debt-descent/calculator/), [deferred interest](/debt-descent/deferred-interest-calculator/), [balance transfer](/debt-descent/balance-transfer-calculator/), and [debt management plan](/debt-descent/dmp-calculator/). There are also write-ups on how it compares with [Undebt.it](/debt-descent/vs-undebt-it/), [Debt Payoff Planner](/debt-descent/vs-debt-payoff-planner/), and [Debt Free](/debt-descent/vs-debt-free/).

---

<h2 id="modern-par" style="display:flex;align-items:center;gap:14px"><img src="/app-icons/modernpar.webp" alt="" width="48" height="48" style="margin:0;width:48px;height:48px;flex:none" />ModernPAR (macOS, 2026)</h2>

MacPAR deLuxe is the Mac app for PAR files. It has held that spot for a long time, mostly because nobody else bothered. PAR files add recovery data to a set of files, so when a piece goes missing or arrives corrupted you can rebuild it instead of starting over. I've used MacPAR deLuxe to verify and repair file sets for years. It's Intel-only, it hasn't shipped an update in a long while, and it stops working once Apple retires Rosetta 2.

ModernPAR replaces it. It verifies and repairs PAR2 and PAR1 sets, creates new recovery sets (subfolders included), checks SFV and MD5 files, and extracts RAR, zip, and 7z archives, including multi-volume, password-protected, and self-extracting RAR sets and split 7z sets. Drop a `.par2` file or its folder on the window and it verifies, repairs any damage, then extracts the archive inside, with per-file status and the "need N more recovery blocks" math along the way. Opening a folder opens every set inside it. It supports drag-and-drop, Open With, Open Recent, and Finder's Services menu, and its completion notifications take you to the file in Finder. The file list sorts by any column, opens files in Quick Look, and reads every status to VoiceOver, and a setting caps how many CPU cores a long PAR2 repair uses. It's arm64 native, built in Swift 6 and SwiftUI.

### What's underneath

The PAR2 work runs on par2cmdline-turbo, the fast fork of the standard PAR2 engine. It's C++, and instead of shipping it as a separate binary and shelling out, I embedded it in-process as a C++ SwiftPM target behind an exception-catching `extern "C"` shim. Swift consumes it as a plain C module, so none of the C++ leaks into the rest of the app. RAR extraction uses RARLAB's UnRAR 7.2.4 the same way, and zip and 7z go through the system libarchive. All three are wrapped as plain C modules, which means no target in the project uses C++ interop at all. A subprocess engine sits behind the same protocol as a designed-in fallback.

There's no modern library for PAR1, so the PAR1 encoder and the read-only parser are pure Swift, including the GF(2⁸) Reed-Solomon math. The output is byte-identical to the original Intel helper, and that helper reads my output back as valid. That comparison is one of the tests, so if the output ever drifts from the reference, the build goes red.

Licensing drove a few of the structural calls. par2cmdline-turbo is GPL, which is fine because ModernPAR is itself GPL-2.0-or-later. UnRAR carries a field-of-use restriction that makes it GPL-incompatible, so it lives in its own separately-licensed component and never merges into the GPL engine's link unit. Every Mach-O in the bundle is arm64-only, including the embedded Sparkle 2 framework, and CI fails the build if anything Intel sneaks in. There are 1,207 tests, counting the byte-for-byte oracle checks and the license-compliance gates.

On the app side, every engine (verify, repair, create, RAR, zip, 7z) streams the same event type through an AsyncStream into one coalesced model on the main actor, so a single window renders all of them. The scene is a WindowGroup keyed on a folder-scoped session instead of a DocumentGroup, because the thing on screen is a long-running session and doesn't fit the document model.

### Licensing

ModernPAR is free software under GPL-2.0-or-later. That's the license that lets it embed the GPL PAR2 engine in-process. The full third-party breakdown is in the repo.

### Installing

v2.0.0 is available as a signed, notarized `.dmg` from GitHub Releases. It's sandboxed, uses the Hardened Runtime, and runs on macOS 14 or later. It updates itself through Sparkle, and I'm still working on it.

<p style="display:flex;align-items:center;flex-wrap:wrap;gap:10px 18px;">
<strong><a href="https://github.com/smandable/ModernPAR" target="_blank" rel="noopener noreferrer" style="text-decoration:none;"><svg viewBox="0 0 16 16" width="15" height="15" fill="currentColor" aria-hidden="true" style="display:inline-block;vertical-align:-2px;margin-right:6px;"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0016 8c0-4.42-3.58-8-8-8z"/></svg><span style="text-decoration:underline;">GitHub</span><span class="sr-only"> (ModernPAR, opens in new tab)</span></a></strong>
<span style="color:#cbd5e1;" aria-hidden="true">·</span>
<strong><a href="https://github.com/smandable/ModernPAR/releases/latest" data-umami-event="modernpar-github-download" target="_blank" rel="noopener noreferrer">Download<span class="sr-only"> ModernPAR (opens in new tab)</span></a></strong>
</p>

---


<h2 id="brown-sign" style="display:flex;align-items:center;gap:14px"><img src="/app-icons/brown-sign.webp?v=2" alt="" width="48" height="48" style="margin:0;width:48px;height:48px;flex:none" />Brown Sign (iOS, 2025)</h2>

You know those brown signs on the highway, the ones that point to state parks, historical sites, scenic overlooks, the occasional mansion or covered bridge? I kept seeing them, wondering what they were, and not doing anything about it. Googling "that brown sign I just passed near Middletown" is not a real workflow. So most of the time I just drove on.

Brown Sign is the app I wanted to exist. Point your iPhone at the sign, tap the button, and a few seconds later you have the Wikipedia article, a map, a summary, a Look Around street-level view, and directions. If you're riding shotgun, import the sign from a photo someone snapped, or just type the name. And because the moment passes at 65 mph, the scanner launches from Siri, Control Center, the Lock Screen, and the Action button. Or skip the signs and open the Nearby tab to see the landmarks around you on a map. The list is curated down to landmarks, so you get the covered bridges and battlefields without the local middle school, and pins accumulate as you pan across a state. It also reads landmark stories aloud as you drive, on the iPhone or in CarPlay. Play nearby goes through the closest landmarks one at a time, and Narrate as I drive stays quiet until you're about to pass one, tells you its story, then hands your music back.

### What's underneath

OCR runs on-device via Apple's Vision framework, sorting multi-line text top-to-bottom by bounding box so "Wadsworth Mansion / 2 MI" stays in the right order. The OCR output goes to Apple Intelligence (FoundationModels, iOS 26+) for normalization, which strips directions and distances and leaves just the landmark name. That cleaned-up name hits a four-source resolver: Wikipedia geosearch within 10 km, Wikipedia text search, NPS as a fallback for historic sites without Wikipedia coverage, and Wikidata for structured enrichment.

Candidates get filtered through three passes: a Wikidata P31 blocklist that drops bands, films, food, hoaxes, and people; a place-indicator allowlist; and a default-reject for anything that doesn't earn its way through. Title-token overlap catches Wikipedia body-text matches that sneak past. Results sort exact-title-match first, then by distance, so "Wadsworth" near Middletown, Connecticut, returns the mansion down the road instead of a city in Ohio. The top candidate gets a second enrichment pass: Apple Intelligence polishes the Wikipedia extract into a 2–3 sentence summary and scores the match confidence, so a shaky match is flagged as one instead of presented as certain. The article image downloads and resizes for offline browsing.

The Nearby tab runs a different pipeline: a curated Wikidata SPARQL query (heritage designations and a landmark-type allowlist, English Wikipedia article required, plus a gate that drops operating schools and hospitals) at a radius you pick, 2 to 25 miles, cached on disk so the tab opens instantly next launch. Landmarks you don't care about can be hidden, and un-hidden when you change your mind.

There are no third-party Swift packages. It uses stock Apple frameworks only: SwiftUI, with UIKit where needed, SwiftData for history, AVFoundation for the camera and the spoken stories, and CarPlay, CoreLocation, MapKit, and SafariServices. Every external call fails silently to nil. The app works end-to-end without API keys, location permission, or Apple Intelligence.

### Privacy

There are no accounts, analytics, ads, or tracking. Camera images are processed on-device. Location is used only to find, rank, and narrate nearby landmarks. Search queries go to Wikipedia, Wikidata, and NPS with no personal identifiers attached.

### Status

Brown Sign is on the App Store (currently v2.1.0), and I'm still working on it because I keep thinking of new features.

<p style="display:flex;align-items:center;flex-wrap:wrap;gap:10px 18px;">
<a href="https://apps.apple.com/us/app/brown-sign/id6762070205" data-umami-event="brown-sign-app-store" target="_blank" rel="noopener noreferrer" style="display:inline-block;"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download Brown Sign on the App Store" width="132" height="44" style="height:44px;width:auto;margin:0;" loading="lazy" /><span class="sr-only"> (opens in new tab)</span></a>
<span><strong><a href="https://github.com/smandable/brown-sign" target="_blank" rel="noopener noreferrer" style="text-decoration:none;"><svg viewBox="0 0 16 16" width="15" height="15" fill="currentColor" aria-hidden="true" style="display:inline-block;vertical-align:-2px;margin-right:6px;"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0016 8c0-4.42-3.58-8-8-8z"/></svg><span style="text-decoration:underline;">GitHub</span><span class="sr-only"> (Brown Sign, opens in new tab)</span></a></strong> (MIT)</span>
</p>

---

<h2 id="rekey" style="display:flex;align-items:center;gap:14px"><img src="/app-icons/rekey.webp" alt="" width="48" height="48" style="margin:0;width:48px;height:48px;flex:none" />ReKey (macOS, 2026)</h2>

Every browser has a "check your passwords" feature now, and so does Apple Passwords. The catch is that each one only looks at its own store. I've used Chrome, then Firefox, then Arc, and now Zen, so the passwords I'd reused for years were spread across four or five different exports, and no single checkup could see across them. The other option is to hand the whole list to a password manager's cloud and let it confirm what I already suspected. I wanted to find the reused and breached ones myself, on my own machine, without uploading anything.

ReKey is a local password health auditor for macOS. You export a CSV from each browser you've used (Chrome, Arc, Firefox, or Apple Passwords for Safari), drop them in, and it finds the reused and compromised passwords, groups them by site worst-first, generates strong replacements, and walks you to each site's change page. You approve every change, and ReKey never changes a password itself. It generates the new one and opens the change page; you make the change, and your browser's own save prompt stores it.

### What's underneath

The whole thing is built so your plaintext passwords never leave the machine. They live in memory only and are never written to disk, logged, or sent anywhere. Each one is held in a small wrapper type whose debug and log output is redacted, so a password can't be printed or interpolated into a log by accident. The single exception is the breach check, which uses Have I Been Pwned's k-anonymity API: ReKey hashes the password with SHA-1 and sends only the first five characters of that hash. The server returns every breached hash sharing those five characters, and the comparison happens locally. The password, the full hash, and the account it belongs to never leave the device.

Import detects each browser's format by its column headers rather than their position, and parses with a full RFC 4180 parser that handles quoted fields, embedded commas and newlines, escaped quotes, and the byte-order mark some exports include. URLs are canonicalized to their registrable domain through a vendored Public Suffix List, so accounts.google.com and mail.google.com group under google.com, and bbc.co.uk resolves correctly instead of collapsing to co.uk. Reuse is found across every imported browser at once, so a password you used in Chrome and again in Firefox shows up as a single cluster.

Replacement passwords come from the system CSPRNG (SecRandomCopyBytes), with rejection sampling so there's no modulo bias and at least one character from each class you've enabled. Length, character classes, an avoid-look-alikes option, and a letters-and-digits-only mode for picky sites are all adjustable, and there's a diceware passphrase mode built on the EFF wordlist.

Getting you to the right change page is its own problem. ReKey tries the site's /.well-known/change-password path, the same convention Safari and Chrome use, but plenty of servers answer 200 to every URL, so a 200 there proves nothing. To catch that, it also requests a random path that cannot exist, and trusts the change page only if the real path succeeds while the nonsense path returns a not-found. If that fails it falls back to a small curated map, and last of all to the site's home page with a note to find the setting yourself. It resolves one site at a time, and only when you choose to fix that one, so importing your accounts never pings every domain on your list. ReKey never asks an LLM for a URL. A wrong change-password link that looks right would be worse than the home-page fallback, so it doesn't guess.

When you approve a fix, the new password goes to the clipboard marked concealed, using the convention that clipboard-history managers like Maccy and Raycast honor, so it stays out of their history. It clears itself about ninety seconds later, and it does that by checking the clipboard's change count instead of reading the contents back, so it neither keeps the plaintext alive for the wait nor trips the macOS prompt for reading the clipboard. If you've copied something else in the meantime, it leaves it alone.

The app is sandboxed and never writes to any browser store or Apple Passwords. The one thing it ever puts in the keychain is a single random key of its own, used to fingerprint its bookkeeping, and never a password. Changing a password usually updates the saved login in place, but sometimes the browser saves a second copy and leaves the old one behind with the dead password. Clearing that out is a separate, opt-in command-line tool called rekey-cleanup, kept outside the sandboxed app and out of the App Store build altogether; it ships with the GitHub `.dmg`. It matches and deletes on the plaintext index fields alone, so it never reads the encrypted password blob or needs any decryption key. It dry-runs by default, refuses to run while the browser is open, backs up the store before touching it, and does its deletes inside a transaction. The app shows and copies the exact command for a site you've fixed, and you run it yourself in Terminal.

Every piece of logic (the parser, the audit, the generator, the breach client, the reset router) is free of SwiftUI and unit-tested on its own. The network clients sit behind protocols, so the engines test with no network and the live clients are wired in only at the app layer. There are 300+ tests, including ones that cover the privacy guarantees.

### Privacy

It has no accounts, analytics, telemetry, or crash reporting. The only network calls ReKey makes are the Have I Been Pwned prefix query and the on-demand lookup of a single change-password URL when you decide to fix that account. App Sandbox is on, with a short list of entitlements: outgoing network, read-write access to the files you pick (so it can securely overwrite and delete the source CSV after import), and a single folder bookmark used only if you turn on the optional auto-import watcher.

### Status

ReKey is on the **Mac App Store** (currently v1.2.2), and v1.2.2 is available as a signed, notarized `.dmg` from GitHub Releases. The App Store version is the auditor, and fixing passwords from the fix queue is a one-time purchase. That version leaves out the destructive cleanup tooling, since a sandboxed app can't write to other apps' data. The GitHub build is the whole app. Both are universal binaries (Apple Silicon and Intel) for macOS 15 or later, written in Swift 6, and the app builds from source with Xcode or a one-command signing script. I built it for my own password cleanup and kept going on it.

<p style="display:flex;align-items:center;flex-wrap:wrap;gap:10px 18px;">
<a href="https://apps.apple.com/us/app/rekey-website-password-audit/id6783031023" data-umami-event="rekey-app-store" target="_blank" rel="noopener noreferrer" style="display:inline-block;"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download ReKey on the App Store" width="132" height="44" style="height:44px;width:auto;margin:0;" loading="lazy" /><span class="sr-only"> (opens in new tab)</span></a>
<strong><a href="https://github.com/smandable/ReKey" target="_blank" rel="noopener noreferrer" style="text-decoration:none;"><svg viewBox="0 0 16 16" width="15" height="15" fill="currentColor" aria-hidden="true" style="display:inline-block;vertical-align:-2px;margin-right:6px;"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0016 8c0-4.42-3.58-8-8-8z"/></svg><span style="text-decoration:underline;">GitHub</span><span class="sr-only"> (ReKey, opens in new tab)</span></a></strong>
<span style="color:#cbd5e1;" aria-hidden="true">·</span>
<strong><a href="https://github.com/smandable/ReKey/releases/latest" data-umami-event="rekey-github-download" target="_blank" rel="noopener noreferrer">Download<span class="sr-only"> ReKey (opens in new tab)</span></a></strong>
</p>

---

<h2 id="saddle" style="display:flex;align-items:center;gap:14px"><img src="/app-icons/saddle.webp" alt="" width="48" height="48" style="margin:0;width:48px;height:48px;flex:none" />Saddle (macOS, 2025)</h2>

My external drives kept making noise. They spun up for no reason, chattered in the background, and asked for attention they didn't need. Most of the time they weren't doing anything at all (I'd go days without reading or writing anything to them), but there they were, audible, occasionally waking from sleep for reasons known only to macOS.

The Finder's answer to this is that you can eject a drive, but you can't mount one. To remount you open Disk Utility, find the drive in the sidebar, and click Mount. Every time. For every drive. And if you have four external drives you want to manage as a group, which I do, it's four round-trips through two apps for something that should be a single click.

Saddle is a macOS menu bar app that fixes this. It puts one icon in the menu bar, shows the mount status of every external drive, and mounts or unmounts one with a click. Group drives together and batch-mount or batch-unmount the whole group. Configure launch actions so drives auto-mount or auto-unmount when the app starts, and again when the Mac wakes from sleep. Drives you unmounted stay unmounted: when macOS remounts one on its own after a USB disconnect, Saddle unmounts it again. Exclude drives you don't want managed. Give drives friendly aliases because "Untitled 3" is not a name.

### What's underneath

It's native SwiftUI with no dependencies, and even the update check is a plain call to the GitHub Releases API. The disk work happens in a small helper the app talks to over XPC, with DiskArbitration callbacks detecting connect and disconnect in real time (no lag between plugging a drive in and seeing it in the menu) and a periodic reconciliation sweep as a backstop. Login item registration goes through macOS ServiceManagement. It's notarized by Apple and runs on macOS 13.5 (Ventura) or later.

Groups, aliases, launch actions, and exclusions all live in a settings window with tabs and forms, and nothing is configured through defaults-write commands or a JSON file. I run it on my own drives every day, so the settings had to be something I'd actually want to use.

### Installing

The current release is 1.4.3. It's available as a signed, notarized `.dmg` from GitHub, or through Homebrew:

```bash
brew tap smandable/tap && brew install --cask saddle
```

<p style="display:flex;align-items:center;flex-wrap:wrap;gap:10px 18px;">
<strong><a href="https://github.com/smandable/Saddle" target="_blank" rel="noopener noreferrer" style="text-decoration:none;"><svg viewBox="0 0 16 16" width="15" height="15" fill="currentColor" aria-hidden="true" style="display:inline-block;vertical-align:-2px;margin-right:6px;"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0016 8c0-4.42-3.58-8-8-8z"/></svg><span style="text-decoration:underline;">GitHub</span><span class="sr-only"> (Saddle, opens in new tab)</span></a></strong>
<span style="color:#cbd5e1;" aria-hidden="true">·</span>
<strong><a href="https://github.com/smandable/Saddle/releases/latest" data-umami-event="saddle-github-download" target="_blank" rel="noopener noreferrer">Download<span class="sr-only"> Saddle (opens in new tab)</span></a></strong>
</p>

---

<h2 id="kelvin-caliper" style="display:flex;align-items:center;gap:14px"><img src="/app-icons/kelvin-caliper.webp" alt="" width="48" height="48" style="margin:0;width:48px;height:48px;flex:none" />Kelvin Caliper (macOS &amp; iOS, on hold)</h2>

Hardware colorimeters cost $170–300 and most people never buy one. Modern iPhone cameras have better sensors than you'd expect and shoot RAW DNG, which exposes enough linear color information to do useful display calibration. Kelvin Caliper is a Mac + iOS app pair built on that observation. It uses the iPhone you already own as the measurement device, matches the white point and gamma across your monitors, and applies the corrections directly.

The headline feature is multi-monitor matching. Pick one display as the reference, match the others to it. Absolute accuracy matters less than making your second and third monitors look like your main one.

### What's underneath

This is the design the spike exists to de-risk. None of it is built yet.

On the Mac, the plan is SwiftUI for the UI, ColorSync for ICC vcgt LUT generation and assignment (the fallback path for displays that don't cooperate), and `IOAVService` for DDC/CI control on Apple Silicon, the same approach used by `m1ddc`, BetterDisplay, and Lunar after Apple broke the public `IOI2CInterface` on M-series Macs. It would use VCP codes 0x10 for brightness and 0x16, 0x18, and 0x1A for red, green, and blue gain.

On the iPhone, the plan is SwiftUI for the UI, AVFoundation for RAW DNG capture with fully locked exposure, white balance, and focus, and the Vision framework for AR-style capture guidance (`VNDetectRectanglesRequest`, which is lighter weight for this use case than full ARKit).

Pairing happens over Multipeer Connectivity, with no cloud, account, or network round-trip. The iPhone captures, sends the measurement to the Mac over the local peer connection, and the Mac does the math: per-device characterization, camera RGB to CIE XYZ, corrections applied as DDC writes or ICC vcgt LUT assignments depending on what the display supports.

### Current state

I ran a validation spike to answer one question, which was whether iPhone-based measurements are repeatable and consistent enough to be useful. It was three throwaway pieces. A SwiftUI Mac app displays full-screen color patches in sequence. A SwiftUI iPhone app captures Apple ProRAW Linear DNGs with locked exposure, white balance, and focus. A Python analyzer (`tifffile` + `imagecodecs` + `numpy` + `exifread`) decodes the DNGs and computes white point and gamma.

The first thing the spike showed is that Apple's ProRAW "RAW" isn't raw. The pixels arrive demosaiced, white-balanced, and already characterized into linear Display P3. Treat them as sensor RGB and apply the embedded ColorMatrix tags and you get garbage, about 9100K with a negative Duv. Treat them as the linear P3 they are and the numbers land: pointed at a factory-calibrated Dell U3224KB, an iPhone 16 Pro read the white point at 6544K, Duv +0.003, against a nominal 6500K D65 target. That's one measurement, but it's the early signal I was looking for.

### Status

I paused it partway through the spike to work on ReKey and Debt Descent. I still plan to sell it on the Mac App Store. The design notes are public, and the code goes there once the spike becomes the app. Please don't fork it for commercial use when it does.

<p style="display:flex;align-items:center;flex-wrap:wrap;gap:10px 18px;">
<strong><a href="https://github.com/smandable/kelvin-caliper" target="_blank" rel="noopener noreferrer" style="text-decoration:none;"><svg viewBox="0 0 16 16" width="15" height="15" fill="currentColor" aria-hidden="true" style="display:inline-block;vertical-align:-2px;margin-right:6px;"><path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27s1.36.09 2 .27c1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.01 8.01 0 0016 8c0-4.42-3.58-8-8-8z"/></svg><span style="text-decoration:underline;">GitHub</span><span class="sr-only"> (Kelvin Caliper, opens in new tab)</span></a></strong>
</p>

---

## Also

**[MovieDB](https://github.com/smandable/moviedb)** is a local movie library cataloging app I built for myself. It has an Angular 21 and TypeScript front end on AG Grid and a PHP/MySQL backend. It reads metadata with FFprobe, finds duplicates across mounted volumes, and normalizes filenames in batches. It's here because I use it to keep my movie collection in order.

I also have five small PHP command-line tools that I wrote to solve specific file-management problems and still use: **[consolidate_movies](https://github.com/smandable/consolidate_movies)** (groups episodic video files across multiple drives and consolidates each title onto a single drive, with space balancing), **[convert_to_mp4](https://github.com/smandable/convert_to_mp4)** (batch video conversion with corruption detection, junk/static detection via entropy analysis, and post-convert validation), **[de-obfuscate](https://github.com/smandable/de-obfuscate)** (renames obfuscated files using their parent directory name), **[delete_low_res](https://github.com/smandable/delete_low_res)** (finds and removes video files below a width threshold), and **[mac-cleanup](https://github.com/smandable/mac-cleanup)** (a safe, single-file macOS cleanup script with per-step reporting). All of them dry-run by default, because I've learned that lesson.
