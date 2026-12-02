# Reflected XSS into HTML Context — PortSwigger Lab

## Vulnerability
Reflected Cross-Site Scripting (XSS). The search parameter reflects
unsanitized user input directly into the HTML response.

## Steps to Reproduce
1. Open the lab search page: `/search?q=test`
2. Replace `test` with the payload: `<script>alert(1)</script>`
3. Observe the payload reflected unescaped in the response:
   `<h1>0 search results for '<script>alert(1)</script>'</h1>`
4. The browser executes the script — alert box appears.

## Proof of Concept
Payload: `<script>alert(1)</script>`
Result: `alert(1)` executes in the victim's browser context.

## Impact
An attacker can craft a link that, when clicked, steals the victim's
session cookie, performs actions as the victim, or redirects them.
CVSS ~6.1 (Medium).

## Fix Recommendation
HTML-encode all reflected user input. Use a templating engine with
auto-escaping enabled (e.g., Jinja2, React, Angular).

## What I Learned
Reflected XSS lives in the response echo. Always test every parameter
that appears in the page — search, error messages, and "not found" pages
are common sinks.
