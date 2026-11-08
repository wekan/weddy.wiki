Security issues found in, and fixed in, [Weddy](https://github.com/wekan/weddy) itself -
its build, release and test scripts. Its parts have their own: the Hall of Fame of
[caddy-wekan-plugin](https://github.com/wekan/caddy-wekan-plugin/wiki/Hall-of-Fame) and of
[caddy-gitea-plugin](https://github.com/wekan/caddy-gitea-plugin/wiki/Hall-of-Fame). The
same columns as [WeKan's Hall of Fame](https://wekan.fi/hall-of-fame/). Report a
vulnerability privately as described in
[WeKan's SECURITY.md](https://github.com/wekan/wekan/blob/main/SECURITY.md); stars follow
[WeKan's star audit](https://github.com/wekan/wekan.fi/blob/main/hall-of-fame/Audit-Stars.md).
Findings of automatic scanners have no stars.

| CVE | Icon | Vulnerability name | Date | [Responsible Security Disclosure](https://github.com/wekan/wekan/blob/main/SECURITY.md) by | Stars | Process | Vulnerabilities |
|-----|------|--------------------|------|----------------------------------|-------|---------|-----------------|
| - | 🔍⏳🩸 | **BacktrackBleed** | 2026-11-08 | **GitHub CodeQL and xet7** | - | <details><summary>Process</summary>Code scanning alert #1 (py/redos) at tests/wekan/sync-from-wekan.py.</details> | <details><summary>Details</summary>The pattern that finds `path.join(__dirname, '...', '...')` in WeKan's tests, to copy the files they read, repeated a group of quoted parts, which backtracks exponentially on an unclosed call: 24 parts took 2.45 s, and each two more four times as long. It reads only WeKan's own test files, so nobody could feed it input, but it is linear now - the arguments as one run without parentheses, the quoted parts taken from that - and copies the same 475 files. tests/syncFromWekan.test.py reads thousands of parts at once. Fix: [commit](https://github.com/wekan/weddy/commit/90f1439a41c532f0df37b92a46a25ca39958076e).</details> |
| - | 🔑🧪🩸 | **TestCostBleed** | 2026-11-08 | **GitHub CodeQL and xet7** | - | <details><summary>Process</summary>Code scanning alert #2 (js/insufficient-password-hash) at tests/wekan/weddy-specs/helpers.cjs.</details> | <details><summary>Details</summary>The test helper that gives a seeded user a password hashed it with bcrypt cost 4. Test-only - it never hashes a real password - but it now uses Meteor's cost of 10, so a test user's hash is like a real one, and tests/syncFromWekan.test.py keeps it at 10 or more. Fix: [commit](https://github.com/wekan/weddy/commit/90f1439a41c532f0df37b92a46a25ca39958076e).</details> |
