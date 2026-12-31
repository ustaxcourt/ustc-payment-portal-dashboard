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

### next 15.5.31 → 16.5.3 — deferred as a migration (2026-07-27, reason revised 2026-12-09, re-confirmed 2026-12-29)

- **Current:** `15.5.31` (pinned exactly, not a range). **Available latest:** `16.5.3`.
- **Reason:** Moving to Next 16 is a migration, not a dependency bump, so it is too
  big for a dependency-update ticket. Amplify Hosting now supports it (see History),
  but three things have to be changed and verified on an Amplify build:
  - Next 16 makes Turbopack the default build engine, so a plain `next build`
    produces `▲ Next.js 16.x (Turbopack)` with no opt-in. On 15.5.x the build runs
    on webpack. The Amplify issue _"Next.js 16.1 build fails with EEXIST error:
    Turbopack creates symlinks in `.next/node_modules` that Amplify bundler cannot
    handle"_ (aws-amplify/amplify-hosting#4074) was closed as completed on
    2026-02-17, but users reported the same failure on Next 16.2.9 as late as
    2026-07-03, so it has to be re-verified against Amplify's current adapter.
  - The [Amplify Next.js support
    page](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html)
    documents behavior that changes between 15.5 and 16.2: `proxy.ts` (the Next 16
    replacement for `middleware.ts`, which is this app's auth gate) only works on
    16.2 and later, and `revalidateTag` semantics differ.
  - The TypeScript 7 deferral below is tied to Next 15's `next.config.ts` loader, so
    it should be re-tested in the same change.
- **Plan:** Do the migration under its own ticket
  ([PAY-520](https://ustaxcourt-team.atlassian.net/browse/PAY-520)), targeting 16.2 or later as Amplify recommends, and verify it on a branch preview
  build before merging. Until then the pin stays exact rather than `^15` so the
  major cannot drift in through a lockfile refresh, and 15.5.x security patches are
  taken promptly (see Note). **This pin is contingent on the Amplify hosting
  decision (ADR 0001 open question 3); if the team selects OpenNext instead,
  re-evaluate rather than assuming the pin is still required.**
- **History:**
  - **2026-07-27 to 2026-11-09:** deferred because Amplify Hosting documented Next.js
    support only "up through Next.js 15" (compute-managed SSR for "versions 12
    through 15"), and its issue tracker carried the Turbopack `EEXIST` failure above
    plus open reports of WEB_COMPUTE builds stuck in provisioning and SSR compute
    hangs. From 2026-11-09 the deferral rested on the documented support alone.
  - **2026-12-09:** that reason no longer holds. The Amplify support page now says
    Amplify "supports Next.js through a single adapter that works across all
    supported Next.js versions (15.5.15 and later, with 16.2 and later
    recommended)." Re-scoped to the migration described above.
- **Note:** Staying on 15.x is not the same as staying still. Patch releases on
  the 15.5 line should continue to be taken promptly while Next 16 remains
  deferred. Because the pin is exact, `npm outdated` never shows a newer 15.5.x, and
  `npm audit` can miss advisories published only on the Next.js repository. Check
  `npm view next dist-tags.backport` on each dependency update.
  - **15.5.28 (2026-10-14, PAY-494):** GHSA-2464-fhr4-w9xw (critical,
    unauthenticated RCE in the Image Optimization API when processing SVGs) and
    GHSA-p3m5-59mp-jv5r (high, App Router Server Actions DoS). This app is in scope
    for the first: `src/app/page.tsx` uses `next/image`, and `src/middleware.ts`
    excludes `_next/image` from the auth gate, so the optimizer endpoint is
    reachable without login.
  - **15.5.29 (2026-11-03, PAY-507):** three moderate advisories. When PAY-507
    took this patch they were published only on the Next.js repository, so
    `npm audit` did not flag them. By 2026-12-09 they had reached the global
    advisory database, and `npm audit` lists all three against `next@15.5.28`.
    - GHSA-7qx7-33qx-rqx2 (SVG rejection bypass in image optimization): **in
      scope**, for the same reason as GHSA-2464-fhr4-w9xw.
    - GHSA-pc58-hwjq-p385 (response desync when a route handler returns a fetched
      upstream response unchanged): **not in scope**. `src/app/api/transactions`
      and `src/app/api/totals` read the upstream body and build a new
      `NextResponse`, so upstream framing never reaches the client.
    - GHSA-f3mh-rxg3-f5g2 (HttpOnly cookies duplicated into an internal header
      when an Edge runtime route handler sets them through `NextResponse`): **not
      in scope**. No route handler sets `runtime = "edge"`. The session cookie is
      set by the NextAuth handler on the Node runtime, and `src/middleware.ts` only
      reads it.
  - **15.5.31 (2026-12-29, PAY-524):** eight advisories (five high, three moderate),
    published 2026-12-15. `npm audit` listed none of them against `next@15.5.29` on
    2026-12-28. No vulnerable path was found in this app:
    - GHSA-4f2j-f7g9-g3gf (high, credential disclosure through Server Action
      redirects): the app has no Server Actions.
    - GHSA-rq6j-fh97-5944 (high, `distDir` inside a public folder): `distDir` is not
      set.
    - GHSA-88fg-wmqf-r2vf (high, DoS through `HEAD` on streaming route handlers): no
      route handler streams a response.
    - GHSA-8887-pcm3-cj28 (high, image optimizer DoS through a crafted TIFF): needs a
      same-origin route that serves attacker-controlled bytes, and the app has none.
      `/_next/image` itself is reachable without login.
    - GHSA-7v27-pfr2-q832 (high, image optimizer DoS through a remote PNG):
      `images.remotePatterns` is not set.
    - GHSA-v7pf-f7p7-pj9g (moderate, XSS through link prefetch): on Next 15 it needs
      `experimental.clientSegmentCache`, which is not enabled.
    - GHSA-v3w4-h9c5-whmh (moderate, middleware bypass through repeated query
      parameters): the `src/middleware.ts` matcher has no query conditions.
    - GHSA-ccxq-p9j9-rxm5 (moderate, font downloads under Turbopack):
      `src/app/layout.tsx` uses `next/font/google`, but neither `next dev` nor
      `next build` runs with Turbopack here. Re-check with the Next 16 migration, which
      makes Turbopack the default.

### typescript 5.9.3 → 7.1.2 — deferred (2026-09-17, re-confirmed 2026-12-29)

- **Current:** `^5.9.3`. **Available latest:** `7.1.2`.
- **Reason:** TypeScript 7 is the native port, and it breaks `next build` on
  Next 15.5 (first seen on 15.5.25, still failing on 15.5.31). `tsc --noEmit` and the full unit suite both pass on 7.0.2, so the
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

- **Re-checked 2026-11-09 and 2026-12-09:** Same failure on `next@15.5.29` with
  `typescript@7.0.2`.

- **Re-checked 2026-12-29:** Same failure on `next@15.5.31` with `typescript@7.1.2`.
  Re-test it as part of the Next 16 migration above.

- **Plan:** Revisit when Next.js supports the TypeScript 7 compiler API for
  `next.config.ts` loading. Tied to the Next 16 entry above: check both together,
  and re-test with `npm run build`, not just `npm run tsc` — a passing typecheck
  hides this failure entirely.

### @types/node 24.19.5 → 26.6.12 — deferred (2026-09-17, re-confirmed 2026-12-29)

- **Current:** `^24.19.5` (resolves to `24.19.5`). **Available latest:** `26.6.12`.
- **Reason:** `@types/node` majors track Node.js majors. This app runs Node 24 —
  `.nvmrc` pins `24.24.0`, `package.json` `engines` requires
  `>=24.24.0 <25.0.0`, and CI resolves its Node version from `.nvmrc`.
  Amplify does too: `amplify.yml` runs `nvm install` before `npm ci` (strict via
  `.npmrc` `engine-strict`), and Amplify runs the app on the Node major it was
  built with (Node.js version support for Next.js apps). Before 2026-10-22 it
  skipped this and built on the image default, Node 22.18.0. Only the major
  carries over, and AWS picks the patch version. Installing Node 26 type
  definitions against a Node 24 runtime would let the typechecker accept APIs
  that do not exist in production, which is worse than being a major behind.
- **Runtime patch check:** Because AWS picks the patch, a Node security release
  is not fixed in production when `.nvmrc` moves. AWS's rollout of 24.22.1 lagged
  the 2026-10-21 release (aws-amplify/amplify-hosting#4111). `src/instrumentation.ts`
  logs `[dashboard] Node.js runtime v24.x.y` once per server start, so list the
  versions seen in the last week with:

  ```sh
  aws logs filter-log-events --no-cli-pager \
    --log-group-name /aws/amplify/<app-id> \
    --filter-pattern '"Node.js runtime"' \
    --start-time $(( ($(date +%s) - 7*86400) * 1000 )) \
    --query 'events[].message' --output text | tr '\t' '\n' | sort -u
  ```

  If any version is older than the fix, add an entry under
  [Accepted vulnerabilities](#accepted-vulnerabilities) until AWS catches up.
  On 2026-11-09 the dev app logged only `v24.22.2`, which closed the
  October 2026 entry. That check covered dev alone: stg and prod have never
  completed an Amplify build, so they serve no SSR traffic and log no runtime
  version. Run the same check against their app IDs once they go live.
- **Node 24.22.3 security release (2026-11-11, PAY-508):** `.nvmrc` moved from
  `24.22.1` to `24.22.3`, the 24.x fix in the November 2026 Node.js security
  release (16 CVEs affecting 24.x, 7 of them high; also updates bundled llhttp,
  undici and sqlite). Release notes:
  <https://nodejs.org/en/blog/vulnerability/november-2026-security-releases>. The
  high-severity items concern the HTTP/2 and TLS server stacks (for example
  CVE-2026-123863 remote crash via HTTP/2 abort, CVE-2026-123864 HTTPS
  use-after-free, CVE-2026-123872 TLS 1.2 renegotiation bypassing client-certificate
  auth). Most only matter if the app terminates HTTP/2 or TLS itself. Here Amplify
  fronts the Node server, so exposure is probably limited, but we take the patch
  anyway. `.nvmrc` governs only local dev, CI, and amplify build: production runs whatever patch AWS
  provides. Dev logged `v24.22.2` on 2026-11-09, but the runtime check above showed
  `v24.22.3` on dev on 2026-11-25, so this release needed no Accepted vulnerabilities
  entry. Run the check against stg and prod too, as it only covered dev.
  `engines` is bumped to `>=24.22.3` to keep devs off vulnerable versions.
- **Node 24.24.0 security release (2026-12-09, PAY-518):** `.nvmrc` and `engines`
  moved from `24.22.3` to `24.24.0`, the 24.x fix in the December 2026 Node.js
  security release (16 CVEs affecting 24.x, 4 of them high; also updates bundled
  OpenSSL, undici, llhttp and zstd). Release notes:
  <https://nodejs.org/en/blog/vulnerability/december-2026-security-releases>. It was
  published the same day, so AWS has not had time to roll it out: see the Accepted
  vulnerabilities entry for the runtime until the check above shows `v24.24.0`.
- **Plan:** Bump in lockstep with the Node runtime, not on its own. When this app
  moves to Node 26, move `@types/node` with it in the same change.

### traverse 0.3.9 → 0.3.10 — held back via override (2026-10-15, re-confirmed 2026-12-29)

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
  dependency update to catch the first case. Re-confirmed 2026-12-29: `0.3.10` is
  still the newest 0.3.x, `npm audit` reports nothing for `traverse`, and
  `exceljs` is still `4.4.0` on `unzipper@^0.10.11`.

### hashicorp/aws 6.74.0 → 6.75.0 and Terraform 1.17.2 → 1.17.3 — held back (2026-12-14, re-confirmed 2026-12-29)

- **Current:** AWS provider `6.74.0` (2026-11-23) and Terraform CLI `1.17.2`
  (2026-11-11), both pinned exactly in the root modules (`terraform/bootstrap`,
  `terraform/environments/{dev,stg,prod}`) and in `TF_VERSION` in
  `.github/workflows/terraform-plan.yml`. **Available latest:** provider `6.75.0`
  (2026-12-03), CLI `1.17.3` (2026-12-02).
- **Reason:** [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-17-2026/78844)
  reports malicious activity in HashiCorp's CI systems, found on 2026-12-05, and is
  still being investigated. HashiCorp says it found no unauthorized release signing
  from 2026-12-04 to 2026-12-08 and has verified its released binaries. Until the
  investigation is complete, it asks customers to "temporarily avoid automated
  upgrades of Terraform, providers, and other HashiCorp software". Both latest
  releases were published just before that review window, and the bulletin does
  not say whether they were checked. The previous releases came out before the
  incident, so we hold at those. The exact CLI pin also stops CI's `TF_VERSION`
  from picking up a new patch release on its own.
- **Re-checked 2026-12-29:** still held. The bulletin (last updated 2026-12-17) now says
  Terraform and its providers were verified as authentic, but it names no versions, its
  release-signing review covers only 2026-12-04 to 2026-12-12, and the advice to avoid
  automated upgrades has not been withdrawn. `6.75.0` and `1.17.3` were still the latest
  releases on 2026-12-28.
- **Plan:** Move to the latest provider and CLI once HashiCorp closes the
  investigation or confirms those releases are clean. When you do, regenerate the
  four `.terraform.lock.hcl` files with `terraform providers lock` for
  `darwin_arm64`, `darwin_amd64`, `linux_amd64` and `windows_amd64`. The modules still allow `~> 6.0` and `~> 1.17.0`, so only
  the root pins and `TF_VERSION` need to change.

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
  remains vendored inside `next@15.5.31` at
  `node_modules/next/node_modules/postcss` (still `8.4.31`). We do not control that
  pin. The only remediation offered by `npm audit` is upgrading to `next@16.5.3`,
  which is currently deferred (see Deferred upgrades). This is also the only reason
  `npm audit` still lists `next` itself (moderate): GHSA-4jqv-mc3x-m676 and
  GHSA-mcj8-r9mp-w47p (SSG/ISR cache poisoning) were resolved by the move to
  `next@15.5.28` on 2026-10-14.
- **Mitigation:** All four advisories require attacker-controlled CSS reaching
  the compiler. This application compiles only first-party CSS during CI/build
  and does not process user-supplied stylesheets.
- **Revisit:** Re-test whenever a new 15.5.x patch is released or when the
  deferred Next 16 upgrade is revisited. Remove this entry once Next ships a
  patched bundled PostCSS version. Re-confirmed 2026-12-29: still `8.4.31` in
  `next@15.5.31`.

### GHSA-2756-j7rr-9464 — unzipper@0.10.14 (high) (2026-12-09, re-confirmed 2026-12-29)

- **Advisory:** "unzipper: Zip Slip Arbitrary File Write via Sibling-Prefix Path
  Validation Bypass". Affects `unzipper <= 0.12.4`; fixed in `0.12.5`.
  (The range was widened after 2026-12-09, when it listed `0.12.4` as the fix.)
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
  releases on `unzipper >= 0.12.5`, or when it is replaced (an evaluation of a
  maintained Excel library needs a ticket; PO to be notified).

### Node.js December 2026 security release — node@<24.24.0 on the Amplify SSR runtime (high) (2026-12-09)

- **Advisory:** [December 9, 2026 security
  releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases),
  fixed in 24.24.0. Severities are from that post; summaries are short, so read the
  post for detail.
  - **High:** CVE-2026-143941 (HTTP/2 `respondWithFD()` use-after-free);
    CVE-2026-143942 (renegotiated client certificate leaves `socket.authorized`
    true); CVE-2026-143943 (incomplete fix for CVE-2026-106072: bracketed IPv6 skips
    IP SAN matching); CVE-2026-143948 (PEM key with DEK-Info headers blocks the
    event loop).
  - **Medium:** CVE-2026-143884, CVE-2026-143936 (HTTP/2); CVE-2026-144275
    (incomplete fix for CVE-2026-123871: proxy credentials in error messages);
    CVE-2026-143937, CVE-2026-143938, CVE-2026-143940, CVE-2026-143947 (TLS server
    SNI, PSK, CRL and session-cache policy); CVE-2026-144276, CVE-2026-144277
    (client hostname verification skipped on session reuse or resume);
    CVE-2026-143949 (`net.Server` `blockList` dropped on Worker transfer);
    CVE-2026-144283 (request handler still runs after the socket is destroyed).
  - **Low:** CVE-2026-123873 (heap snapshot written outside `--allow-fs-write`).
- **Reason it can't be fixed now:** the build is on 24.24.0 (`.nvmrc`, `engines`),
  but AWS chooses the SSR runtime's patch version (see the runtime patch check in
  the `@types/node` entry). Until AWS rolls 24.24.0 out to its Node 24 runtime, the
  deployed app can still be exposed.
- **Mitigation:**
  - **HTTP/2 and TLS server issues (most of the list):** the Next.js server has no
    TLS listener and no HTTP/2 server. Amplify Hosting's CloudFront distribution
    terminates TLS in front of it. The app does not use `http2`, `tls`,
    `https.Agent`, SNI contexts, PSK, CRLs or session caches directly.
  - **TLS client issues (CVE-2026-143943, -144276, -144277):** the server's
    outbound HTTPS goes only to fixed, first-party hosts: the payment-portal backend
    (SigV4-signed), Microsoft Entra ID, and the AWS credential endpoints used for
    signing. It never connects to user-supplied hosts or IP literals.
  - **Not affected:** the app configures no proxy (CVE-2026-144275), parses no PEM
    keys (CVE-2026-143948), runs no `net.Server` in a Worker (CVE-2026-143949), does
    not enable the Permission Model (CVE-2026-123873), and does not refuse
    connections in a `connection` handler (CVE-2026-144283).
- **How to check:** run the runtime patch check in the `@types/node` entry.
- **Revisit:** On each dependency update. Remove this entry once the check shows
  only `v24.24.0` or later.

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
  Re-confirmed 2026-12-29: `exceljs` latest is still `4.4.0`.
