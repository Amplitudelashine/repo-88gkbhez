# Dependency Analysis Report

> Generated: 2026-05-29

## Summary

| Package | Version | License | CVEs | Weekly Downloads | Bundle Size (min+gzip) | Maintenance |
|---------|---------|---------|------|-----------------|----------------------|-------------|
| lodash | 4.18.1 | MIT | 0 | 147.9M | 24.7 kB | Active |
| express | 5.2.1 | MIT | 0 | 102.4M | Server-side only | Active |
| react | 19.2.6 | MIT | 0 | 129.3M | 2.8 kB | Active |

---

## 1. Known CVEs / Vulnerabilities

**`npm audit` result: 0 vulnerabilities found**

| Severity | Count |
|----------|-------|
| Critical | 0 |
| High | 0 |
| Moderate | 0 |
| Low | 0 |
| Info | 0 |

All three direct dependencies and their 68 transitive dependencies are free of known CVEs as of the audit date.

---

## 2. Maintenance Status

### lodash@4.18.1
- **GitHub Stars:** 61,235
- **Open Issues:** 144
- **Last Push:** 2026-05-08
- **Archived:** No
- **npm Last Publish:** 2026-04-01 (v4.18.1)
- **Status:** Actively maintained. The v4.18.x line received recent updates in 2026 after a long gap, indicating renewed maintenance.

### express@5.2.1
- **GitHub Stars:** 69,055
- **Open Issues:** 212
- **Last Push:** 2026-05-17
- **Archived:** No
- **npm Last Publish:** 2026-05-19 (v5.2.1)
- **Status:** Actively maintained. Express 5.x is the latest major version with regular releases.

### react@19.2.6
- **GitHub Stars:** 245,310
- **Open Issues:** 1,314
- **Last Push:** 2026-05-28
- **Archived:** No
- **npm Last Publish:** Recent (v19.2.6)
- **Status:** Very actively maintained by Meta. React 19 is the latest major version.

---

## 3. Bundle Size Impact

| Package | Minified | Min + Gzip | Notes |
|---------|----------|------------|-------|
| lodash | 68.5 kB | 24.7 kB | Full library import; consider `lodash-es` or individual imports (e.g., `lodash/get`) for tree-shaking |
| express | N/A | N/A | Server-side only; not bundled for browsers |
| react | 7.4 kB | 2.8 kB | Lightweight core; `react-dom` adds ~40 kB gzip |

**Total node_modules size on disk:** 9.4 MB (68 transitive packages)

### Recommendations
- **lodash:** If only a few utilities are used, switch to individual imports (`lodash/debounce`, `lodash/get`) or use `lodash-es` for tree-shaking to significantly reduce client bundle size.
- **express:** No browser bundle concern since it runs server-side only.
- **react:** Very small core. Bundle impact is primarily from `react-dom` if used for web rendering.

---

## 4. License Compatibility

**Project License:** MIT

| License Type | Count | Compatible with MIT? |
|-------------|-------|---------------------|
| MIT | 64 | Yes |
| ISC | 4 | Yes |
| BSD-3-Clause | 1 | Yes |

### Direct Dependencies
| Package | License | Compatible |
|---------|---------|-----------|
| lodash | MIT | Yes |
| express | MIT | Yes |
| react | MIT | Yes |

**All 69 packages (direct + transitive) use permissive licenses (MIT, ISC, BSD-3-Clause) that are fully compatible with the project's MIT license.** No copyleft (GPL, LGPL, AGPL) or proprietary licenses detected.

---

## 5. Transitive Dependency Overview

Total transitive dependencies: **43 packages**

Key sub-dependencies include:
- `body-parser@2.2.2` — Request body parsing for Express
- `router@2.2.0` — Express routing engine
- `send@1.2.1` / `serve-static@2.2.1` — Static file serving
- `debug@4.4.3` — Debug logging utility
- `path-to-regexp@8.4.2` — URL pattern matching

No deprecated packages detected in the production dependency tree.
