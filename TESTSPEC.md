# TEST SPEC — SLH Prompt Studio v1.0 (full pass on the live app)
2026-12-08 · per the Coach's 18:02 request: test everything, report exact results.

## Scope: https://slh13hawk.github.io/slh-prompt-studio/ (live), headless Chrome
A. Detection (13 cases): Darija sport, FR medical (+disclaimer), stats, social, dev,
   engineering, HR, finance, marketing, education, design, sales, unknown->general.
B. Prompt completeness: 7 skeleton sections present in AR and in FR.
C. Refinements: domain/task override, tone, format, length, answer language, extra
   details (score must rise), live regeneration.
D. Safety: HTML/JS injection in the idea must render as inert text.
E. Edge cases: empty input (toast, no navigation), 1 word, 1000-char input.
F. History: save, reopen identical, delete; team pack import valid/invalid + export;
   persistence of history + language across reload.
G. Share/copy/AI buttons: copy fallback works, share falls back to copy on desktop,
   ChatGPT/Claude/Gemini buttons copy then open.
H. UI: RTL in AR, LTR in FR, dark/light toggle, language toggle.
I. PWA: manifest + icons + sw.js served (200), service worker registers, app shell
   renders OFFLINE (cache), installable manifest fields present.

## Method
CDP-driven headless Chrome against the live URL; each check returns PASS/FAIL;
exact counts reported. Any FAIL gets fixed, pushed, and the check re-run.

# TEST SPEC v1.1 — Security, privacy & team readiness (per the Coach's 18:04 request)
S1. Network audit: log EVERY request during a full session (load, generate, refine,
    save, import, export, lang/theme). Expect only same-origin static files. No
    analytics, no beacons, no data leaves the phone.
S2. Injection battery: <script>, javascript: URL, event-handler, template-string,
    and pack-file-borne payloads (title/idea/domain fields) all render inert.
S3. Pack robustness: unknown domain/task ids, oversized file, oversized fields,
    malformed JSON — rejected or safely mapped to general, no crash.
S4. Service worker: scope limited to the app path, caches only same-origin GET,
    no third-party responses cached, version bump refreshes clients.
S5. Headers/third parties: enumerate response headers + external origins contacted
    (GitHub Pages static hosting; no app-level tracking). Honest note on what
    static hosting cannot set (e.g. custom CSP) and the app-level mitigations.
S6. Public repo hygiene: no secrets, tokens, keystores, personal data, kids data.
S7. Team readiness: export a coach's pack on one profile, import on a fresh
    profile, run it — the shared-standard flow works across devices.
