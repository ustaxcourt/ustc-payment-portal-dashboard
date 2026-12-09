# Dependency Caveats

This document records dependencies that are intentionally **not** on their latest
version, and vulnerabilities that could not be resolved, along with the reasoning.
It is a required artifact of the recurring dependency-update work.

When you defer an upgrade or accept a vulnerability, add a dated entry below with
enough context that the next person doesn't have to re-derive the decision.

---

## How to use this file

- **Deferred upgrade** → add an entry under [Deferred upgrades](#deferred-upgrades)
  with the package, current vs. available version, the reason for waiting, and a
  link to any follow-up ticket.
- **Accepted vulnerability** → add an entry under
  [Accepted vulnerabilities](#accepted-vulnerabilities) with the advisory ID,
  severity, why it can't be fixed now, and any mitigation.
- **Vulnerability fixed by an `overrides` entry** → add an entry under
  [Vulnerabilities resolved via override](#vulnerabilities-resolved-via-override)
  with the advisory, why the parent cannot reach a fix, and when to remove it.
- If an upgrade is involved enough to warrant its own ticket, cut the ticket,
  notify the PO, and reference it here.

---

## Deferred upgrades

### next 15.5.29 → 16.5.1 — deferred as a migration (2026-07-27, reason revised 2026-12-09)

- **Current:** `15.5.29` (pinned exactly, not a range). **Available latest:** `16.5.1`.
- **Reason:** Moving to Next 16 is a migration, not a dependency bump, so it is too
  big for a dependency-update ticket. Amplify Hosting now supports it (see History),
  but three things have to be changed and verified on an Amplify build:
  - Next 16 makes Turbopack the default build engine, so a plain `next build`
    produces `▲ Next.js 16.x (Turbopack)` with no opt-in. On 15.5.x the build runs
    on webpack. The Amplify issue _"Next.js 16.1 build fails with EEXIST error:
    Turbopack creates symlinks in `.next/node_modules` that Amplify bundler cannot
    handle"_ has not been re-verified against Amplify's current adapter.
  - The [Amplify Next.js support
    page](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html)
    documents behavior that changes between 15.5 and 16.2: `proxy.ts` (the Next 16
    replacement for `middleware.ts`, which is this app's auth gate) only works on
    16.2 and later, and `revalidateTag` semantics differ.
  - The TypeScript 7 deferral below is tied to Next 15's `next.config.ts` loader, so
    it should be re-tested in the same change.
- **Plan:** Do the migration under its own ticket (to be cut; PO to be notified),
  targeting 16.2 or later as Amplify recommends, and verify it on a branch preview
  build before merging. Until then the pin stays exact rather than `^15` so the
  major cannot drift in through a lockfile refresh, and 15.5.x security patches are
  taken promptly (see Note). **This pin is contingent on the Amplify hosting
  decision (ADR 0001 open question 3); if the team selects OpenNext instead,
  re-evaluate rather than assuming the pin is still required.**
- **History:**
  - **2026-07-27 to 2026-10-21:** deferred because Amplify Hosting documented Next.js
    support only "up through Next.js 15" (compute-managed SSR for "versions 12
    through 15"), and its issue tracker carried the Turbopack `EEXIST` failure above
    plus open reports of WEB_COMPUTE builds stuck in provisioning and SSR compute
    hangs.
  - **2026-12-09:** that reason no longer holds. The Amplify support page now says
    Amplify "supports Next.js through a single adapter that works across all
    supported Next.js versions (15.5.15 and later, with 16.2 and later
    recommended)." Re-scoped to the migration described above.
- **Note:** Staying on 15.x is not the same as staying still. PAY-494 moved
  15.5.26 → 15.5.28 within the pin, and PAY-518 moved
  15.5.28 → 15.5.29 (2026-11-03, the `backport` dist-tag). 15.5.29 fixes three
  moderate advisories: GHSA-7qx7-33qx-rqx2 (SVG rejection bypass in the image
  optimizer, in scope for the same `_next/image` reason as below),
  GHSA-f3mh-rxg3-f5g2 (HttpOnly cookie exposure through an internal response header
  on Edge runtime routes; `src/middleware.ts` runs on the Edge runtime in Next 15)
  and GHSA-pc58-hwjq-p385 (cross-client response injection in self-hosted apps that
  forward fetched responses). 15.5.28 (2026-10-14) is a security release:
  GHSA-2464-fhr4-w9xw (critical, unauthenticated RCE in the Image Optimization API
  when processing SVGs) and GHSA-p3m5-59mp-jv5r (high, App Router Server Actions
  DoS). This app is in scope for the first: `src/app/page.tsx` uses `next/image`,
  and `src/middleware.ts` excludes `_next/image` from the auth gate, so the
  optimizer endpoint is reachable without login. Patch releases on the 15.5 line should continue
  to be taken promptly while Next 16 remains deferred.

### typescript 5.9.3 → 7.0.2 — deferred (2026-09-17, re-confirmed 2026-12-09)

- **Current:** `^5.9.3`. **Available latest:** `7.0.2`.
- **Reason:** TypeScript 7 is the native port, and it breaks `next build` on
  Next 15.5 (first seen on 15.5.25, still failing on 15.5.28). `tsc --noEmit` and the full unit suite both pass on 7.0.2, so the
  app's own types are fine — but Next loads `next.config.ts` through the TypeScript
  compiler API, and against 7.x that path throws:

  ```text
  ⨯ Failed to load next.config.ts
  [TypeError: Cannot read properties of undefined (reading 'fileExists')]
  ```

  The build fails before compiling anything. Verified by reverting to 5.9.3 on an
  otherwise identical tree, where the build succeeds — so this is the TypeScript
  major, not anything else in this cycle.

- **Re-checked 2026-10-21:** Same failure on `next@15.5.28` with `typescript@7.0.2`.
  On the same tree with `typescript@5.9.3`, `next build` loads `next.config.ts` and
  proceeds to compile.

- **Re-checked 2026-12-09:** Same failure on `next@15.5.29` with `typescript@7.0.2`
  (still the latest). Re-test it as part of the Next 16 migration above.

- **Plan:** Revisit when Next.js supports the TypeScript 7 compiler API for
  `next.config.ts` loading. Tied to the Next 16 entry above: check both together,
  and re-test with `npm run build`, not just `npm run tsc` — a passing typecheck
  hides this failure entirely.

### @types/node 24.19.4 → 26.6.11 — deferred (2026-09-17, re-confirmed 2026-12-09)

- **Current:** `^24.19.4` (resolves to `24.19.4`). **Available latest:** `26.6.11`.
- **Reason:** `@types/node` majors track Node.js majors. This app runs Node 24 —
  `.nvmrc` pins `24.24.0`, `package.json` `engines` requires
  `>=24.24.0 <25.0.0`, and CI resolves its Node version from `.nvmrc`.
  Amplify does too: `amplify.yml` runs `nvm install` before `npm ci` (strict via
  `.npmrc` `engine-strict`), and Amplify runs the app on the Node major it was
  built with (Node.js version support for Next.js apps). Before 2026-10-22 it
  skipped this and built on the image default, Node 22.18.0. Only the major
  carries over; see the Node.js runtime entry under
  [Accepted vulnerabilities](#accepted-vulnerabilities). Installing Node 26 type
  definitions against a Node 24 runtime would let the typechecker accept APIs
  that do not exist in production, which is worse than being a major behind.
- **Plan:** Bump in lockstep with the Node runtime, not on its own. When this app
  moves to Node 26, move `@types/node` with it in the same change.

### traverse 0.3.9 → 0.3.10 — held back via override (2026-10-15, re-confirmed 2026-12-09)

- **Current:** `0.3.9` (forced by `package.json` `overrides`). **Available latest
  in range:** `0.3.10`.
- **Reason:** `traverse` reaches the production tree only through `exceljs` →
  `unzipper` → `binary` → `chainsaw` (`traverse@>=0.3.0 <0.4`). `0.3.10`
  (2026-10-07) adds no fix for this line; it swaps built-ins for polyfill
  packages, which pulled about 78 extra packages into the production install.
  `0.3.9` has no published advisories (`npm audit` is clean for it).
- **Verification:** `npm ls traverse` shows `traverse@0.3.9 overridden` under
  `chainsaw`. Re-test the Excel export when this override changes.
- **Remove when:** an advisory is published against `traverse` 0.3.x, or
  `exceljs` stops depending on `unzipper@0.10`. Re-run `npm audit` on each
  dependency update to catch the first case. Re-confirmed 2026-12-09: `0.3.10` is
  still the newest 0.3.x, `npm audit` reports nothing for `traverse`, and
  `exceljs` is still `4.4.0` on `unzipper@^0.10.11`.

### @aws-crypto/sha256-js 5.2.0 → 6.0.0 — deferred (2026-12-09)

- **Current:** `^5.2.0`. **Available latest:** `6.0.0` (published 2026-12-08).
- **Reason:** `6.0.0` breaks `next build`. `npm run tsc`, the full unit suite
  (including `src/lib/paymentPortalApi.test.ts`, which signs real requests with
  mocked credentials) and a direct hash/HMAC comparison against `node:crypto` all
  pass on 6.0.0, but the production build fails in webpack's module hashing:

  ```text
  TypeError: Cannot read properties of undefined (reading 'length')
      at WasmHash._updateWithBuffer (node_modules/next/dist/compiled/webpack/bundle5.js)
  Next.js build worker exited with code: 1
  ```

  Verified by bisecting on an otherwise identical tree: the build succeeds on
  `5.2.0` and fails on `6.0.0`, reproducibly. The only change listed in the 6.0.0
  changelog is "pin @aws-sdk/types & tslib to minor". In practice that nests old
  copies under `@aws-crypto/sha256-js` and `@aws-crypto/util`: `@aws-sdk/types@3.413.0`,
  `@smithy/types@2.12.0` and `tslib@2.6.3`, next to the app's `@aws-sdk/types@3.975.x`
  and `tslib@2.9.x`. 5.2.0 has no published advisories, so staying on it costs nothing
  for now.
- **Plan:** Re-test with `npm run build`, not just `npm run tsc`, when a 6.0.x patch
  or 6.1 ships, or when the Next 16 migration is done (it changes the bundler). If
  the failure persists on a later release, report it upstream to
  `aws/aws-sdk-js-crypto-helpers`.

<!-- Format:
### <package> <current> → <available> — deferred (<date>)

- **Current:** `<version/range>`. **Available latest:** `<version>`.
- **Reason:** ...
- **Plan:** ... (link a follow-up ticket if one is cut; flag the PO if pursued)
-->

---

## Accepted vulnerabilities

### GHSA-qx2v-qp2m-jg93, GHSA-6g55-p6wh-862q, GHSA-fxqj-rqcc-2cmp, GHSA-r28c-9q8g-f849 — postcss@8.4.31 (high)

- **Reason it can't be fixed now:** These four advisories together cover
  `postcss <= 8.5.22`. Our direct dependency tree is already clear —
  `@tailwindcss/postcss` resolves a patched PostCSS version. The flagged copy
  remains vendored inside `next@15.5.29` at
  `node_modules/next/node_modules/postcss` (still `8.4.31`). We do not control that
  pin. The only remediation offered by `npm audit` is upgrading to `next@16.5.1`,
  which is currently deferred (see Deferred upgrades). This is also the only reason
  `npm audit` still lists `next` itself (moderate): GHSA-4jqv-mc3x-m676 and
  GHSA-mcj8-r9mp-w47p (SSG/ISR cache poisoning) were resolved by the move to
  `next@15.5.28` on 2026-10-14, and GHSA-7qx7-33qx-rqx2, GHSA-f3mh-rxg3-f5g2 and
  GHSA-pc58-hwjq-p385 by the move to `next@15.5.29` on 2026-12-09.
- **Mitigation:** All four advisories require attacker-controlled CSS reaching
  the compiler. This application compiles only first-party CSS during CI/build
  and does not process user-supplied stylesheets.
- **Revisit:** Re-test whenever a new 15.5.x patch is released or when the
  deferred Next 16 upgrade is revisited. Remove this entry once Next ships a
  patched bundled PostCSS version. Re-confirmed 2026-12-09 on `next@15.5.29`:
  still `8.4.31`.

### GHSA-2756-j7rr-9464 — unzipper@0.10.14 (high) (2026-12-09)

- **Advisory:** "unzipper: Zip Slip Arbitrary File Write via Sibling-Prefix Path
  Validation Bypass". Affects `unzipper <= 0.12.3`; fixed in `0.12.4`.
- **Reason it can't be fixed now:** `unzipper` reaches us only through `exceljs`.
  `exceljs@4.4.0` is the latest release (unchanged since December 2024) and depends
  on `unzipper@^0.10.11`, which cannot reach a fix. The only remediation `npm audit`
  offers is downgrading to `exceljs@1.7.0`, which is not real remediation. Forcing
  `unzipper@0.12.x` with an override is a major-version jump under a package nobody
  is maintaining, for code we never run (below), so it is not worth the risk.
- **Mitigation:** The vulnerable code is never executed.
  - The app uses `exceljs` only to _write_ workbooks: `workbookBuilder.ts` calls
    `writeBuffer`, and its only caller is `exportWorkbook.worker.ts`, which runs in
    a browser Web Worker. In `exceljs` itself, `unzipper` is used only by the
    streaming reader (`lib/stream/xlsx/workbook-reader.js`, `unzip.Parse`), which
    the app never imports. Nothing extracts an archive to disk.
  - The browser bundle uses `exceljs/dist/exceljs.min.js` (the package's `browser`
    field), which contains no `unzipper` code.
  - The server build does contain a copy. Webpack also compiles the
    `new Worker(new URL("./exportWorkbook.worker.ts", …))` entry for the server,
    without the `browser` field, so the `exceljs` Node build (with `unzipper`) lands
    in one `.next/server/chunks/` file. That chunk is referenced only by that
    `new Worker(…)` call, which runs on an Export click in the browser, never
    during SSR. Node has no global `Worker`, so the chunk is never loaded on the server.
- **How to check:** after `npm run build`, search for `unzipper`'s code rather than
  its name. Webpack drops package names from the bundle, so `grep unzipper` finds
  nothing even where the code is present. `forceStream` (unzipper's `Parse` option,
  which `exceljs`'s reader passes) and `fstream` (an `unzipper` dependency) do
  survive:
  - `grep -rlE 'forceStream|fstream' .next/static` returns nothing.
  - `grep -rlE 'forceStream|fstream' .next/server --include=*.js` returns exactly
    one chunk, `.next/server/chunks/<id>.js`.
  - `grep -oE 'new Worker\(new URL\([^)]*\)' .next/server/app/page.js` shows
    `c.u(<id>)` with that same chunk id. It is the only reference to the chunk.
- **Revisit:** On each dependency update. Remove this entry when `exceljs`
  releases on `unzipper >= 0.12.4`, or when it is replaced (an evaluation of a
  maintained Excel library needs a ticket; PO to be notified).

### GHSA-c6wh-w8c3-cv3g — glob@7.2.3 (moderate) (2026-12-09)

- **Advisory:** "Glob: Absolute `ignore` pattern silently bypassed when
  `root`/`cwd` path contains braces". Affects `glob <= 14.0.5`; fixed in `14.0.6`.
- **Reason it can't be fixed now:** `glob@7.2.3` reaches us only through
  `exceljs@4.4.0`: `archiver@5` → `archiver-utils` → `glob`, and `unzipper@0.10` →
  `rimraf@2` → `glob`. The fix is seven majors away, and `archiver-utils@2`/`rimraf@2`
  use the `glob@7` callback API, so an override would break them. `npm audit`
  again offers only `exceljs@1.7.0`.
- **Mitigation:** The vulnerable path needs a filesystem glob with an absolute
  `ignore` pattern under a `root` or `cwd` that contains braces. The app never
  globs the filesystem: `exceljs` builds workbooks in memory in the browser worker,
  and `archiver`'s directory-globbing helpers are not called. The same server-build
  copy described in the `unzipper` entry applies, and it is never loaded.
- **Revisit:** Together with the `unzipper` entry above.

### CVE-2026-106069, CVE-2026-106072, CVE-2026-105483, CVE-2026-105482, CVE-2026-111497, CVE-2026-105481, CVE-2026-106074, CVE-2026-106073 — node@<24.22.1 on the Amplify SSR runtime (high) (2026-10-22)

- **Advisory:** [Node.js October 21, 2026 security
  releases](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases).
  Fixed in 24.22.1. Severities are from the advisory, not the release notes, which
  group CVE-2026-106069 and CVE-2026-106072 under one "High" line:
  - CVE-2026-106069 (high): TLS hostname bypass when the host loosely resolves to an IP.
  - CVE-2026-105483 (high): TLS hostname bypass for IPs written in fullwidth digits.
  - CVE-2026-105482 (high): `dns.resolve` truncates names containing a NUL character.
  - CVE-2026-111497 (high): Brotli decoder out-of-bounds write permits remote code execution.
  - CVE-2026-106072 (medium): DNS SANs can authenticate non-canonical IPv4 endpoints.
  - CVE-2026-105481 (medium): a keep-alive socket can process a response written
    before its request was sent.
  - CVE-2026-106074 (medium): `crypto` random caches are saved into startup snapshots
    and single executable applications.
  - CVE-2026-106073 (low): Permission Model bypass with `fs.realpathSync`.
- **Reason it can't be fixed now:** `.nvmrc`, `engines` and `amplify.yml` put the
  build on 24.22.1 or later (24.24.0 since 2026-12-09), and the build fails on
  anything older. The SSR compute runtime is
  different: Amplify picks it by the build's Node **major** only
  ([Node.js version support for Next.js
  apps](https://docs.aws.amazon.com/amplify/latest/userguide/node-version-support-ssr.html)),
  and AWS chooses the patch version. Until AWS rolls 24.22.1 out to its Node 24
  runtime, the deployed app can still be exposed to these CVEs. We have no setting to
  force a patch version.
- **Mitigation:**
  - **TLS, DNS and HTTP (CVE-2026-106069, -105483, -106072, -105482, -105481):**
    all affect outbound connections. Browsers reach the app through Amplify Hosting's
    CloudFront distribution, which terminates TLS, so the Next.js server has no TLS
    listener of its own. The server's outbound calls go only to fixed, first-party
    hostnames: the payment-portal backend (SigV4-signed), Microsoft Entra ID, and the
    AWS credential endpoints used for signing. It never resolves or connects to
    user-supplied hosts or IP literals.
  - **Brotli (CVE-2026-111497):** this is the one that matters. Server-side `fetch`
    decompresses `br` response bodies automatically, but only from the first-party
    endpoints above. Exploiting it would need one of those upstreams to be
    compromised first. It is the main reason to confirm AWS's rollout promptly.
  - **Not affected:** CVE-2026-106074 needs a Node startup snapshot or single
    executable application, and the app uses neither. Its one `crypto.randomUUID()`
    call (`src/components/ui/toast-context.tsx`) runs in the browser. CVE-2026-106073
    needs the Node permission model, which the app does not enable.
- **How to check:** Amplify build logs show only the _build_ Node version.
  `src/instrumentation.ts` logs the _runtime_ version once per server start, as
  `[dashboard] Node.js runtime v24.x.y`. Search the app's `/aws/amplify/<app-id>`
  CloudWatch log group for that line.
- **Revisit:** On each dependency update. Remove this entry once AWS's Node 24 SSR
  runtime is confirmed to be on 24.22.1 or later.

### Node.js November and December 2026 security releases — node@<24.24.0 on the Amplify SSR runtime (high) (2026-12-09)

- **Advisories:** [November 11, 2026 security
  releases](https://nodejs.org/en/blog/vulnerability/november-2026-security-releases)
  (fixed in 24.22.3) and [December 9, 2026 security
  releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)
  (fixed in 24.24.0). Severities are from those posts. Summaries are short; read the
  posts for detail.
  - **November, high:** CVE-2026-123863, CVE-2026-123865, CVE-2026-123866,
    CVE-2026-123874 (HTTP/2 session and stream lifetime bugs, including a
    use-after-free); CVE-2026-123864 (zero-length TLS write re-enters the HTTP
    parser); CVE-2026-126051 (remotely triggerable TLS server crash);
    CVE-2026-123872 (TLS 1.2 renegotiation changes `servername`, bypassing
    client-certificate auth).
  - **November, medium:** CVE-2026-123828, CVE-2026-123868, CVE-2026-123875
    (HTTP/2); CVE-2026-123867 (SNI context CA fallback); CVE-2026-123871 (proxy
    credentials in error messages); CVE-2026-123877 (`https.Agent` TLS session reuse
    across policies).
  - **November, low:** CVE-2026-123829, CVE-2026-106071 (Permission Model);
    CVE-2026-123862 (zlib `params()` after `destroy()`).
  - **December, high:** CVE-2026-143941 (HTTP/2 `respondWithFD()` use-after-free);
    CVE-2026-143942 (renegotiated client certificate leaves `socket.authorized`
    true); CVE-2026-143943 (incomplete fix for CVE-2026-106072: bracketed IPv6 skips
    IP SAN matching); CVE-2026-143948 (PEM key with DEK-Info headers blocks the
    event loop).
  - **December, medium:** CVE-2026-143884, CVE-2026-143936 (HTTP/2);
    CVE-2026-144275 (incomplete fix for CVE-2026-123871); CVE-2026-143937,
    CVE-2026-143938, CVE-2026-143940, CVE-2026-143947 (TLS server SNI, PSK, CRL and
    session-cache policy); CVE-2026-144276, CVE-2026-144277 (client hostname
    verification skipped on session reuse or resume); CVE-2026-143949
    (`net.Server` `blockList` dropped on Worker transfer); CVE-2026-144283 (request
    handler still runs after the socket is destroyed).
  - **December, low:** CVE-2026-123873 (heap snapshot written outside
    `--allow-fs-write`).
- **Reason it can't be fixed now:** the build is on 24.24.0 (`.nvmrc`, `engines`),
  but as in the October entry above, AWS chooses the SSR runtime's patch version.
  Until AWS rolls 24.24.0 out to its Node 24 runtime, the deployed app can still be
  exposed.
- **Mitigation:**
  - **HTTP/2 and TLS server issues (most of the list):** the Next.js server has no
    TLS listener and no HTTP/2 server. CloudFront terminates TLS in front of it
    (see the October entry). The app does not use `http2`, `tls`, `https.Agent`,
    SNI contexts, PSK, CRLs or session caches directly.
  - **TLS client issues (CVE-2026-143943, -144276, -144277, -123877, -123864):**
    outbound HTTPS goes only to the fixed first-party hosts listed in the October
    entry, never to user-supplied hosts or IP literals.
  - **Not affected:** the app configures no proxy (CVE-2026-123871, -144275),
    parses no PEM keys (CVE-2026-143948), runs no `net.Server` in a Worker
    (CVE-2026-143949), does not enable the Permission Model (CVE-2026-123829,
    -106071, -123873), and does not refuse connections in a `connection` handler
    (CVE-2026-144283).
- **How to check:** the same CloudWatch log line as the October entry.
- **Revisit:** On each dependency update. Remove this entry once AWS's Node 24 SSR
  runtime is confirmed to be on 24.24.0 or later.

<!-- Format:
### <advisory-id> — <package>@<version> (<severity>)

- **Reason it can't be fixed now:** ...
- **Mitigation:** ...
- **Revisit:** <condition or date>
-->

---

## Vulnerabilities resolved via override

### GHSA-w5hq-g745-h8pq — uuid < 11.1.1 (moderate) — overridden to `11.1.1` (2026-09-18, documented 2026-10-14)

- **Advisory:** `uuid` before 11.1.1 is missing a buffer bounds check in v3/v5/v6
  when a `buf` argument is provided.
- **Why an override:** `exceljs@4.4.0` (the latest release, unchanged since
  December 2024) depends on `uuid@^8.3.0`, which cannot reach a fixed version.
  `package.json` `overrides` forces `"uuid": "11.1.1"` for the whole tree;
  `next-auth@4.24.15` (`uuid@^11.1.1`) dedupes onto the same copy. Added in PAY-455.
- **Verification:** `npm ls uuid` shows `uuid@11.1.1 overridden` under `exceljs`,
  and the Excel export works. Re-test export when this override changes.
- **Remove when:** `exceljs` publishes a release that depends on `uuid >= 11.1.1`.
  Drop the override then, rather than moving it to a newer `uuid` major.
  Re-confirmed 2026-10-21: `exceljs` latest is still `4.4.0`.
