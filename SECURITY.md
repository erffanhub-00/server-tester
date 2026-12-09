# Security Policy

## Supported versions

Only the latest release (and the current `main` branch) receives security
fixes. Older releases are not patched — please upgrade before reporting an
issue that may already be fixed.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub Security Advisories
(the **Security** tab → **Report a vulnerability**) instead of opening a
public issue, so the problem can be fixed before it is widely known.

Include, as far as you can:

- what the issue is and where it is (file / function),
- steps or a small proof of concept to reproduce it,
- the impact you believe it has.

This is a small personal project maintained on a best-effort basis. Reports
are acknowledged as soon as practical, and confirmed issues are fixed in a
new release. Please allow reasonable time for a fix before disclosing the
issue publicly.

## Scope notes

Server Tester connects to the hosts and ports listed in `categories.json`.
Only run it with configuration files you trust, and only against systems you
own or are authorized to test.
