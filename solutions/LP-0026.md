# Solution: LP-0026 — Logos Forum

**Submitted by:** bleu

> This document was maintained alongside development, not written after the
> fact. Checkboxes and claims reflect what has actually been verified at each
> point; see the [issue tracker](https://github.com/bleu/logos-forum/issues)
> for history.

## Summary

Logos Forum is a Basecamp `ui_qml` module for topic/reply forum discussion over
the Logos stack, with three selectable posting identities per post (signed
account, free-text alias, or fully anonymous) so a user can choose how much of
themselves to attach to any given post — directly addressing LP-0026's
privacy-under-discussion goal without forcing a single identity model on every
user. Beyond the RFP's base scope, it also supports private, group-encrypted
topics (X25519 envelope encryption — see Private Topics below), built at the
user's request beyond what the RFP requires.

## Repository

- **Repo:** <https://github.com/bleu/logos-forum>

## Approach

Forked [jzaki/forum-sample-app](https://github.com/jzaki/forum-sample-app) (the
RFP's own reference example) rather than starting from zero: it already
implements the hard, non-obvious parts correctly — a local-first CRDT store
(`cloud_data_core`) synced over `delivery_module`, content-addressed topic ids
(hash of the title, so a reply that outruns its topic can be reconciled once
the title is known), per-post delivery-state tracking, and multi-account
signing identities via `keystore_signer`. Reinventing that would have spent the
whole budget re-deriving decisions the example had already made and documented.

Two deliberate departures from the fork:

1. **UI: native QML, after a WebView/HTML/JS detour that didn't hold up.**
   The sample's UI is a hand-built native QML master-detail view. An earlier
   iteration of this module instead hosted a single self-contained HTML/JS/CSS
   page inside a `QtWebView`, reasoning that ordinary web UI tooling would
   iterate faster than QML on layout/interaction polish. That approach was
   abandoned (see issue
   [#3](https://github.com/bleu/logos-forum/issues/3)) after extensive native
   testing showed the page's own JavaScript could not be made to execute
   reliably inside WKWebView on macOS: `WebView.loadHtml()`'s inline
   `<script>` silently never ran (markup/CSS rendered fine; the script simply
   never started), loading the page as a real `file://` document was blocked
   entirely by WKWebView's local-resource-access restrictions, and injecting
   the equivalent source at runtime via `runJavaScript()`/`new Function()`
   intermittently failed to parse for reasons that never reproduced in
   Node/V8 testing of the identical text. None of these are fixable from
   application code — they're platform/binding-level WebView behavior. The UI
   was rewritten directly in native QML, binding straight to the backend
   replica's PROPs/SIGNALs/SLOTs with no bridge layer at all, which removes
   this entire class of bug by construction.
2. **Identity: alias and anonymous posting modes, on top of the fork's accounts.**
   The fork already covers "unique id" (a signed account) and manual identity
   rotation (switch/delete accounts). It had no way to post without a signing
   key at all. Added `alias` (a free-text label, not bound to any key) and
   `anonymous` (no author, no alias, no signature) as explicit per-post choices
   in the message envelope, `.rep` contract, and backend — see
   `src/forum_message.h`, `src/logos_forum.rep`, `src/logos_forum_backend.cpp`.

### Why the Logos stack

A forum for discussion people are afraid to have in the open needs: (a) no
single server that can be subpoenaed, pressured, or simply taken down to erase
a conversation, and (b) no central identity system that a host operator could
be compelled to deanonymize. `delivery_module` (Waku-based pub/sub messaging)
gives (a) — posts propagate peer-to-peer over content topics, with no forum
server in the loop at all. `keystore_signer`'s per-caller key isolation plus
the alias/anonymous modes give (b) — a user's identity is whatever they choose
it to be per post, not an account a platform operator controls. A centralized
alternative (even a well-run one) reintroduces exactly the single point of
legal/technical pressure this RFP's motivation section is about.

### What was tried and didn't fit

Considered keeping `example_forum`'s exact LIP-23 content-topic app-name
(`"example-forum"`) to minimize the diff. Rejected: that would make our forum
share a network topic with every other deployment of the unmodified sample
app, mixing unrelated traffic. Changed to `"logos-forum"`
(`src/logos_forum_backend.cpp`'s `kAppName`).

## Private Topics (beyond RFP scope)

Added at the user's request, beyond what LP-0026 requires (it lists
group-encrypted posts as an optional V2 feature, not base scope).

**Why not keystore_signer:** it's the only key-management module this app
depends on, and its entire API is `createKey`/`publicKey`/`sign`/`listKeys`/
`deleteKey` (confirmed by reading its `.lidl` directly) — no ECDH, no decrypt,
by design (it's built around never exposing key material for anything but
signing). Real per-member asymmetric encryption is therefore not
implementable through it at all.

**Design (implemented):** each account gets a second keypair — X25519, for
encryption, generated and held directly by this module (`private_topic_crypto.{h,cpp}`,
OpenSSL's EVP API) rather than isolated through keystore_signer. This is a
different, less-isolated trust boundary than signing, by necessity, not
oversight — documented as such in the code.

- **Creating a private topic:** a random 256-bit symmetric topic key is
  generated. It's sealed (X25519 ECDH + HKDF-SHA256 + AES-256-GCM, the same
  construction as libsodium's `crypto_box_seal`/`_open`) to the creator plus
  each invited member's X25519 public key as a "wrap", stored alongside the
  topic. Title/body are encrypted with the topic key before the post is
  signed and stored exactly like any other post (signing covers whatever
  bytes it's given — it doesn't care that they're ciphertext).
- **Reading:** on receipt, every wrap is trial-decrypted against every
  account this install holds until one opens (or none do). A topic we hold no
  wrap for is "locked" — title/body are never even attempted to render, and a
  reply posted to a locked topic is refused client-side rather than silently
  sent in plaintext (`m_knownPrivateTopics` tracks every private topic ever
  seen, locked or not, specifically to make this refusal possible).
- **Inviting a member later:** seals the already-known topic key to their
  public key and appends one more wrap to the stored topic document — no
  re-encryption of existing posts needed, since they're all under the same
  topic key already.
- **What this does not give you:** forward secrecy, or retroactive protection
  on *removing* a member — they already decrypted whatever they could while a
  member, and nothing stops them keeping that key. Documented honestly rather
  than oversold; the same limitation basically every "remove from a group
  chat" feature has.

**Verified live, against the real native backend and local store** (not a UI
mock): created a private topic inviting one other account's encryption key,
then inspected the raw stored document directly in the local
`cloud_data.sqlite3` (`documents` table, `collection='topics'`) rather than
trusting the UI. Confirmed: `"private":true`, `title` and `body` are base64
ciphertext (not the plaintext typed when creating the topic), and `wraps` is
a 2-entry array of sealed symmetric-key blobs (one per invited member plus
the creator). A same-forum public topic in the same table, for contrast,
stores its `title`/`body` as plain readable text — confirming the encryption
is real and selective, not just a UI-layer hide. Also verified: locked vs.
unlocked topic rendering in the native UI, the Invite modal, the share-my-key
modal, and that switching to a different (non-invited) account on the *same*
install still shows the topic as unlocked — expected per the design, since
"locked" is tracked per-install (any account this install has ever minted
that holds a wrap unlocks it for the whole install), not per currently-
selected account.

**Update — the cross-*install* round trip is now verified too, against three
genuinely separate installs** (two standalone dev-harness instances plus a
real, separately-`--user-dir`-rooted Basecamp install — the latter with its
own isolated local store, confirmed by direct inode/file-path inspection,
unlike the two harness instances which still share one store, see
Reliability below). A private topic created on one instance, inviting a
second instance's real encryption key (copied from its own Identities page,
not guessed), propagated over the live network to the third, uninvited
install within seconds; inspecting that install's own separate
`cloud_data.sqlite3` directly showed `"private":true` with `title`/`body`
still base64 ciphertext — genuine network delivery of content this install
could not read, exactly as designed. The invited instance correctly unlocked
it.

Two real bugs surfaced and were fixed while chasing this down, neither a
cryptography issue:

1. `sync_engine::snapshotPointerTopic()` built a 5-segment Waku content topic
   (a slash, not a hyphen, before `snapshot-ptr`). Per Waku's own
   RFC 23/WAKU2-TOPICS content-topic grammar, a 5-segment topic is read as
   having a *numeric* generation prefix — ours wasn't one, so every instance,
   every run, silently failed to subscribe to it
   (`"generation should be a numeric value"`). This had been failing since
   the feature was first written; nothing had exercised the snapshot-pointer
   bootstrap path enough to surface it until this session's cross-install
   testing did.
2. `loadBacklog()`'s JSON names the privacy flag `"private"`
   (`logos_forum_backend.cpp`), but the QML reader looked for `"isPrivate"`
   — always `undefined`. Every topic restored from backlog (an app restart,
   or a manual refresh) silently lost its private/locked status in the UI,
   rendering a fully open thread (with an empty title/body, since the
   backend had correctly cleared those) instead of the "you don't have
   access" message. Caught because a locked topic that had shown correctly
   over a *live* signal stopped showing correctly after a restart.

## Success Criteria Checklist

- [x] Ability to have one or more accounts to post from — multi-account
      signing identity (create/select/rename/delete), inherited from the fork.
- [x] Ability to create new topics and reply to existing ones.
- [x] Option to reply via unique id, alias (with optional uid), or without
      revealing any id — signed / alias / anonymous posting modes.
- [x] Considered privacy implications of a stable identity vs. rotation — see
      Reliability/Usability notes below; rotation is manual (switch or delete
      an account) rather than automatic, a deliberate choice (see Usability).
- [x] Testnet 0.4 end-to-end — **node bootstrap confirmed working** on a native
      macOS build (`nix run .`, no Docker): status line reached "Subscribed —
      waiting for peers" (the real status `refreshStatus()` reports once
      `delivery_module`'s node started *and* the backend's subscribe to both
      content topics succeeded — not a fallback/error string), a real
      `keystore_signer` account was minted and shown, and creating a topic
      appeared instantly (confirms the local-first write path end to end).
      What's still unverified is actual **peer-to-peer message exchange**, and
      this now looks environment/infra-blocked rather than something more
      `nix run` attempts would resolve: `delivery_module`'s discv5 discovery
      reported `Random lookup complete found=0` every ~60s for 20+ minutes
      straight (`notConnectedPeers=6`, `totalConnections=0/150` unchanged the
      whole time) against the `logos.test` preset. Ruled out: a blanket local
      network/UDP block (tested working), Tailscale interference (confirmed
      not routing general traffic). Found direct evidence this is a known
      upstream issue: Logos's own roadmap
      (`logos-co/roadmap/content/messaging/roadmap/milestones/2026-fleet-stability.md`)
      has an open milestone explicitly naming `logos.test` ("Logos testnet
      staging fleet") with an unresolved deliverable reading "Resolve known
      fleet stability issues ... **Discovery issues** blocking DST
      benchmarking" — the exact symptom here — and states outright that
      `logos.test`/`logos.dev` have no monitoring/dashboards yet, so even the
      Logos team can't currently confirm this fleet's live status from a
      dashboard. A 2026-06-22 update separately documents a real past incident
      ("Diagnosed degraded `logos.test` bootstrap fleet issues", wrong
      external IPs). Conclusion: most likely the Logos delivery team's own
      acknowledged, open discovery/stability problem on this staging fleet,
      not something in this repo's control to fix. The earlier
      environment-limitation note (Docker-on-macOS couldn't compile nwaku in
      ~47min) is separately resolved: native Nix on the host's own hardware
      gets through the full build in well under an hour.

      **Update, narrowed to a specific root cause:** a later session ran three
      concurrent `nix run .` instances (distinct `--user-dir`s, so three
      genuinely separate `keystore_signer` identities) and attempted a
      private-topic send between them. Peer connectivity itself is no longer
      the blocker — `Relay peer connections` showed 40-54 live connections per
      instance — but every send still failed: `Failed to send message ...
      error="Unable to send within the delivery window"`. The actual cause,
      found in `delivery_module`'s own logs: `rln_module` tries a sponsored
      "allocator" grant first (`discovery: no allocator yet (N peers);
      probing again in 60s`, repeating for the entire session, never
      resolving), then falls back to self-funded RLN registration — which
      needs the auto-generated `rln_lez_module` wallet to hold `187800000`
      native units, and it `holds 0`. The `logos.test` network preset
      *mandates* RLN relay (confirmed in `delivery_module`'s own config
      builder: `err("network preset mandates RLN relay: cannot relay with
      rln-relay disabled")`), so there is no way to send without a funded
      membership on this preset. Checked Logos's own docs
      (<https://docs.logos.co/lez/rln/register-rln-membership-from-basecamp>):
      their troubleshooting section states outright that "the RLN Membership
      app... registers through a faucet that the current RLN modules no
      longer have. It can't complete on the current testnet." So this is
      Logos's own acknowledged gap between the current RLN module version and
      the testnet's funding path, not an environment or application issue.
      Nothing found, searched, or documented (including a separate
      `lez-faucet` Basecamp app, whose payout is far short of the amount
      required anyway) offers a working funding path today.

      **Update — resolved, a real send confirmed:** the broken in-app faucet
      path above is still broken, but the underlying blocker is just "this
      wallet needs native units," not anything about *how* it receives them.
      A community member funded a test wallet directly (an address the user
      generated themselves via the official `lez-wallet` CLI, never sharing
      any private key). With that wallet wired into a running instance, a
      real topic was created and signed, and the UI's delivery indicator
      reached **"Delivered"** — `delivery_module`'s own
      `MessagePropagatedEvent`/network-validated state, not a local echo.
      This is a genuine, network-validated send on testnet 0.4, achieved
      exactly as the design intended once RLN membership is funded; the
      earlier analysis correctly identified funding, not the application, as
      the only blocker. Marking this criterion met on that basis, while
      being honest that sustained, bidirectional multi-peer exchange across
      several independently-funded identities was not separately re-tested
      after this (it would need multiple funded wallets, and the funding
      path itself remains manual/out-of-band, as above).
- [x] Basecamp GUI loadable with local build instructions — **confirmed by
      the user actually opening and loading Logos Forum inside a real,
      running Basecamp instance**, not just at the package-manager level.
      A later session built the real `logos-co/logos-basecamp` from source
      (`nix build
      github:logos-co/logos-basecamp#app`, a comparably heavy compile to
      the nwaku one above — completed clean, no errors) and tested the
      actual install path end to end:
      1. `nix build .#install` initially **failed** — `metadata.json` had
         `"icon": null`, and `ui_qml` packages require a 256x256 PNG per
         the package spec (`logos-package/docs/spec.md#icon-contract`).
         Fixed by adding `icon.png` (the app's own two-circle logo mark)
         and pointing `metadata.json` at it; the build then passed.
      2. Built `.lgx` (`nix build .#lgx`) and installed it via `lgpm`
         (the real package-manager CLI Basecamp itself uses) into a fresh
         Basecamp `--user-dir`: `lgpm --modules-dir <dir>/modules
         --ui-plugins-dir <dir>/plugins install --file
         logos-logos_forum-module.lgx` — succeeded.
      3. **Confirmed via `lgpm list`** (querying that same user-dir):
         `logos_forum  0.1.0  ui_qml  social` — the package manager itself
         recognizes the installed module with the correct type/category.
      4. Launched the real `LogosBasecamp` binary against that user-dir —
         it started cleanly, loaded its own 6 core modules, and logged
         `MainContainer created` (the actual GUI window, not just backend
         services).
      5. Opening "Forum" from Basecamp's search at this point surfaced a
         **"Missing Dependencies"** dialog — a real, useful finding: unlike
         the standalone `nix run .` harness (which bakes a merged
         `modules/` dir from `metadata.json`'s dependency graph at *build*
         time via `collectAllModuleDeps`), Basecamp resolves dependencies
         at *runtime* purely from what's installed in its own `modules/`
         dir — installing only `logos_forum` is not enough. The dialog
         named them one layer at a time as each was resolved: first
         `delivery_module` + `keystore_signer` (metadata.json's direct
         deps), then `rln_module`, then `rln_lez_module` +
         `membership_allocation_client_module` (delivery_module's own
         transitive deps, each with their own `<name>-lgx` package already
         exposed by `logos-delivery-module`'s flake — no extra plumbing
         needed, just `nix build
         github:logos-co/logos-delivery-module/v0.4.0#<name>-lgx` and
         `lgpm install` per module, same as step 2). After all 6 modules
         (`logos_forum`, `delivery_module`, `keystore_signer`,
         `rln_module`, `rln_lez_module`,
         `membership_allocation_client_module`) were installed into the
         same `--user-dir` and Basecamp relaunched, **the user confirmed
         opening Logos Forum inside the running Basecamp window
         successfully.**

      Note `storage_module` was never flagged as missing — Basecamp ships
      it as one of its own 6 bundled core modules already, so it didn't
      need separate installation here. A real end-user installing from the
      module catalog would get this same multi-module dependency chain
      resolved automatically via Basecamp's package manager UI (assuming
      `delivery_module` and its own transitive dependencies are *also*
      served from a catalog it has configured) — this session verified the
      mechanics by hand because no such catalog entries exist for those
      upstream modules yet, only for `logos_forum` itself (see the module-
      catalog entry below).
      Also found: `.#lgx-portable` (the fully self-contained variant
      meant for real distribution) builds fine, but this machine's `lgpm`
      refused it — "no variant matching this platform... tried
      [darwin-arm64-dev, darwin-aarch64-dev], package provides
      [darwin-arm64]" — it expects a `-dev`-suffixed variant name that only
      the non-portable `.lgx` produces. Worth a closer look before relying
      on the portable artifact for a real multi-machine distribution test;
      the plain `.lgx` install above sidesteps it since everything was on
      one machine anyway.
- [x] Served pre-built in a Logos module catalog — **done, verified by
      fetching the live public artifact, not by assuming the pipeline
      worked.** Forked `logos-co/logos-modules-release-base` to
      [`bleu/logos-modules-release-base`](https://github.com/bleu/logos-modules-release-base),
      registered `logos-forum` via its `add-module.sh` (adds it as a git
      submodule + generates a per-module release workflow), configured
      `logos-repo.json`, and ran the "Release logos_forum" GitHub Actions
      workflow. Confirmed end to end by curling the real public URLs:
      - `logos-repo.json` (what a Basecamp user adds under Settings →
        Repositories) resolves and is well-formed.
      - Its `indexUrl` resolves to a real `index.json` listing
        `logos_forum` v0.1.0 with working download URLs, sha256/rootHash
        values, and **3 successfully built variants**: `darwin-arm64`,
        `linux-amd64`, `linux-arm64`.

      **Honest caveat, not glossed over:** the workflow run's own GitHub
      conclusion is `failure`, not `success` — its `windows-x86_64` build
      job failed with `metadata.json: module 'logos_forum' lists
      dependencies that publish no LIDL — contract: keystore_signer,
      storage_module`. This is a gap in those two upstream modules' Windows
      cross-compilation support (they don't publish a Windows-target LIDL
      contract this catalog's pinned module-builder can consume), not a bug
      introduced by this repo. GitHub Actions marks a whole run `failure`
      when any job in its matrix fails, even though the `release` job
      downstream still ran and published correctly for the platforms that
      did build. So: the *catalog listing itself* is real, live, and
      fetchable; the *Windows platform support* within it is not, and the
      Actions tab for this release will show a red X until that's narrowed
      to only the platforms known to build, or the upstream LIDL gap is
      fixed.
- [x] CI green on default branch — [nix build on push/PR](https://github.com/bleu/logos-forum/actions), passing.
- [x] Narrated video demo — recorded, following [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md); link below.

## FURPS Self-Assessment

### Functionality

Topics and replies, three posting modes (signed/alias/anonymous) selectable
per post, multi-account identity management, local persistence with backlog
restore on restart, and private group-encrypted topics (beyond RFP base
scope — see Private Topics above). Not implemented: images/attachments (RFP
marks this V2/optional), multiple distinct forums (everything is one shared
forum, matching the RFP's base scope), and a UI hook for the backend's
orphaned-reply recovery slot (`reconstructTopic` — present and working, just
not wired into the current native UI yet).

### Usability

Reddit-inspired single-pane topic feed + thread view, inline composer,
account/identity controls in the header. Identity rotation is manual by
design: automatic rotation would make a user's own post history
harder for *them* to recognize as theirs, trading a marginal privacy gain for
a confusing experience — the RFP asks that this tradeoff be *considered*, not
that automatic rotation be built.

Delivery state per post is surfaced directly in the feed: a small corner
mark on each topic/reply card shows either the confirmed delivery date/time
or a watch icon while still in flight, backed by a per-message history table
(`created`/`pending`/`propagated`/`sent`/`failed`, each with a timestamp)
that survives a restart — not just a live, in-memory signal. A dedicated
"Outbox" view filters the feed down to exactly what's still pending or
failed, with a badge count and a manual refresh action to re-pull from local
storage without restarting.

Private topics get their own inline composer flow rather than a separate
modal: a "Private topic" checkbox reveals a member-key field with a "+" to
add each key as a removable badge, in place of an earlier one-per-line
textarea design. A locked topic a reader has no key for shows a single,
unambiguous "you don't have access" message with a copyable display of the
reader's own key (to send to a member for an invite) — not an editable-
looking input, and not the full reply UI.

**UI verified directly against the real native backend**, not a mock: ran the
built module (`nix run .`), created topics and replies under all three
posting modes, created additional accounts and switched between them,
created a private topic and invited a second account's key, and opened the
Invite / Share-key / account modals — all exercised the actual `.rep`
replica calls and local store, confirmed via the running app's own logs. One
real bug was found and fixed this way: the account-switcher modal's list was
rendering with near-zero height (an `implicitHeight`-based sizing bug
interacting with a `Layout.fillHeight` child), making entries effectively
unclickable — fixed by giving that modal a fixed height. This is genuine
end-to-end verification of the UI/backend contract on a real build, not a
browser-only simulation.

A later session, updating the UI to a refreshed design pass (vector line
icons via `QtQuick.Shapes` in place of emoji, delivery-state tinting on
reply cards, matching network-status/add-account chrome), found and fixed
three more real bugs the same way, each caught by actually running the
built app rather than just reading the QML: (1) `id: Theme` — QML ids
cannot start uppercase, which failed the whole view's parse and was the
direct cause of the host's "Failed to load UI plugin" fallback screen; (2)
`font.pixelSize: 12.5` — the property requires an int; (3) the sidebar
`ColumnLayout` lacked `Layout.fillWidth: false` — since a *nested* Layout
type defaults `fillWidth` to `true` (unlike a plain `Item`), it silently
consumed the entire window width, squeezing the main content pane
(`implicitWidth: 0` on its `Flickable` pages) to nothing — visually
indistinguishable from "clicking nav items does nothing" until diagnosed.
Also found: `AppField`/`AppArea` (`TextInput`/`TextEdit`) never set
`selectByMouse` (defaults `false` for the bare QtQuick types), so no text in
the app could be mouse-selected or copied — fixed by setting it explicitly.

### Reliability

Posts are written to the local store and queued for broadcast whether or not
the network node is up (gated on store readiness, not node readiness) —
**confirmed live**: creating a topic with zero peers connected appeared in the
UI instantly, with its delivery badge honestly stuck at "sending…" rather than
falsely claiming success, because `delivery_module` has no peer to relay to
yet. That's the design working as intended (see Usability's note on not
hiding a node that's publishing into the void).

Inherited from the fork's `cloud_data_core` engine: a cold-start backfill on
subscribe via `delivery_module.storeQuery` (Waku store protocol) for messages
missed while offline, and an outbox that re-issues an unresolved send until
delivery_module reports success or failure. `storeQuery` is flagged upstream
as unstable, and in practice its own historical-catch-up path never actually
triggered in testing (see the Basecamp update below) — live peer-to-peer
propagation is what was actually confirmed to carry posts between
instances, not that backfill path. Attempted: a
second `nix run .` instance with a distinct `--user-dir` to test this — found
that `--user-dir` isolates the keystore/signing identity (confirmed: a
genuinely different account key was minted) but *not* this module's own
local document store, which still resolved to the shared default
`AppDataLocation` path for both instances.

**Confirmed directly:** with three concurrent dev-harness instances
(`--user-dir`s `1`/`2`/`3`), `lsof` on each running `logos_forum` `ui-host`
process showed all three with the identical `cloud_data.sqlite3` open (same
inode) — and, found later, the same is true of that module's identity file
(`accounts.json`): whichever instance's account bookkeeping writes last
clobbers what any other instance was holding, which can silently turn a
just-copied encryption key stale before it's even pasted elsewhere. This is
the standalone dev harness's `ViewModuleHost`/`ui-host` not plumbing
`--user-dir` through to a view module's own backend plugin the way it does
for regular `logos_core_load_module`-loaded modules
(`logos_core_set_persistence_base_path` only covers the latter) — a gap in
`logos-standalone-app`/`ViewModuleHost.cpp`, not in this repo's code.

**Update — a real Basecamp install does not have this problem.** Launching
`LogosBasecamp` itself (not the dev harness) against distinct `--user-dir`s
gives each instance its own, genuinely isolated `module_data` tree —
confirmed directly by file path (each instance's `cloud_data.sqlite3`
lives under its own `--user-dir`, not a shared default location). A topic
posted from one such instance was independently confirmed, by inspecting
the *other* instance's own separate store, to have arrived over the real
network. So the gap above is specific to the lightweight dev harness used
for fast iteration, not the host application this module actually ships
in.

Since the harness instances do share one local store, the private-topic
*application* logic was additionally verified without needing a working
network at all — a private topic created in one instance, inviting
another's encryption key, was inspected directly in `cloud_data.sqlite3`
(`documents` table): `"private":true`, `title`/`body` are base64 ciphertext
(not the plaintext typed when creating the topic), and `wraps` holds one
sealed-key entry per invited member, next to an unrelated public topic in
the same table whose `title`/`body` are plain readable text — confirming
the encryption/sealing path is correct and selective, independent of (and
prior to) the genuine cross-install network test above.

### Performance

Not yet measured at the application level. The engine subscribes to exactly
two content topics (topics + replies, unbucketed) rather than per-document
topics, which is a deliberate choice to receive every post in the forum
rather than flood many narrow topics.

One measured data point, about the *build* rather than the app: `nix build`
(the module artifact CI validates) completes in minutes using cache.nixos.org
binaries for Qt/etc. `nix run` (the standalone dev harness that bundles a
*real running* `delivery_module` node) is far heavier — it compiles nwaku's
native dependency tree (lsquic, ls-qpack, nim-merkletree, and nwaku itself)
from source, with no public binary cache. In a Docker-on-macOS sandbox this
didn't finish in ~47 minutes; on native Nix on the host's own hardware (no
virtualization layer) it completed well within an hour and the app launched
successfully. Lesson: this heavy build is a real cost of the inherited
`delivery_module`/nwaku stack, but it's tractable on ordinary developer
hardware once Nix runs natively rather than inside a resource-capped
container.

### Supportability

Inherited architecture docs (`helper-mds/`, `skills/`) describe the general
Logos module mechanics and are still accurate. Module-specific design
decisions are documented as code comments at the point of the decision
(`src/logos_forum_backend.{h,cpp}`, `src/forum_message.h`) rather than in a
separate design doc that could drift from the code. No automated test suite
yet (the fork had none either). CI is configured and green (GitHub Actions,
`nix build` on every push/PR).

## Supporting Materials

- RFP: <https://github.com/logos-co/lambda-prize/blob/master/prizes/LP-0026.md>
- Reference example: <https://github.com/jzaki/forum-sample-app>
- Demo video: <https://youtu.be/RDICKz7mDgc> — recorded following [`DEMO_SCRIPT.md`](DEMO_SCRIPT.md)

## Terms & Conditions

By submitting this solution, I confirm that I have read and agree to the
[Terms & Conditions](https://github.com/logos-co/lambda-prize/blob/master/TERMS.md).
