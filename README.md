# Website security basics

The outside checks every business website should pass, why each one matters, and how to fix it.
These are the same checks the AIMBEX Security free website check runs. Everything here is **passive**: it is what any browser or mail server can already see.

> Test changes on a staging copy first. A wrong security header can break parts of a site (most often embedded videos, chat widgets or payment forms).

| # | Check | Why it matters | Weight |
|---|---|---|---|
| 1 | [HTTPS with a valid certificate](#1-https-with-a-valid-certificate) | Without it, logins and forms travel in plain text | Must pass |
| 2 | [http:// redirects to https://](#2-http-redirects-to-https) | Old links and typed addresses stay safe | High |
| 3 | [HSTS](#3-hsts) | Browsers refuse to fall back to plain http | High |
| 4 | [Content-Security-Policy](#4-content-security-policy) | Limits damage if a script gets injected | Medium |
| 5 | [Click-jacking protection](#5-click-jacking-protection) | Stops your site being hidden inside another page | Medium |
| 6 | [X-Content-Type-Options](#6-x-content-type-options) | Stops files being disguised as other file types | Medium |
| 7 | [Referrer-Policy](#7-referrer-policy) | Keeps private page addresses out of other sites' logs | Low |
| 8 | [Hide software versions](#8-hide-software-versions) | Attackers search for sites running old versions | Medium |
| 9 | [Cookie flags](#9-cookie-flags) | Makes session cookies harder to steal | Low |
| 10 | [SPF](#10-spf) | Says which servers may send email as you | High |
| 11 | [DMARC](#11-dmarc) | Tells mail servers what to do with fake email in your name | High |

---

## 1. HTTPS with a valid certificate
**Check:** the site loads on `https://` with a certificate that matches the name, isn't expired, and uses TLS 1.2 or 1.3.
**Fix:** free certificates from [Let's Encrypt](https://letsencrypt.org) (for example with `certbot`), or your host's / Cloudflare's built-in certificates. Set a reminder or auto-renewal: expired certificates are one of the most common outages.

## 2. http:// redirects to https://
**Check:** `http://yourdomain.com` answers with a permanent redirect (301 or 308) to `https://`.
**nginx**
```nginx
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}
```
**Apache** (`.htaccess`)
```apache
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```
**Cloudflare:** SSL/TLS → Edge Certificates → *Always Use HTTPS*.

## 3. HSTS
**Check:** the `Strict-Transport-Security` header is sent over HTTPS with `max-age` of at least 6 months (15552000 seconds).
```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```
```apache
Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
```
Only add `includeSubDomains` once **every** subdomain works on HTTPS. Start with a short max-age (for example 300) and raise it once you're sure.

## 4. Content-Security-Policy
**Check:** a `Content-Security-Policy` header is present.
Start in report-only mode so nothing breaks, watch the browser console, then switch to the enforced header:
```nginx
add_header Content-Security-Policy-Report-Only "default-src 'self'; img-src 'self' data: https:; frame-ancestors 'self'" always;
```
Every site's policy is different: list the outside domains your site really loads scripts, fonts and frames from.

## 5. Click-jacking protection
**Check:** `X-Frame-Options` or a CSP `frame-ancestors` rule is present.
```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
```

## 6. X-Content-Type-Options
```nginx
add_header X-Content-Type-Options "nosniff" always;
```
```apache
Header always set X-Content-Type-Options "nosniff"
```

## 7. Referrer-Policy
```nginx
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

## 8. Hide software versions
**Check:** the `Server` and `X-Powered-By` headers don't show version numbers (like `nginx/1.18.0` or `PHP/7.4`).
- **nginx:** `server_tokens off;`
- **Apache:** `ServerTokens Prod` and `ServerSignature Off`
- **PHP:** `expose_php = Off` in `php.ini`
- **Express (Node):** `app.disable('x-powered-by')`

Hiding versions doesn't replace updating, but it stops you showing up in automated searches for old software.

## 9. Cookie flags
**Check:** cookies set by the home page carry `Secure`, `HttpOnly` and `SameSite`.
Session and login cookies should always have all three. Some analytics or chat tools need JavaScript access (no `HttpOnly`); check with the tool before changing theirs.

## 10. SPF
**Check:** exactly **one** TXT record starting with `v=spf1`, ending in `~all` or `-all`.
```
v=spf1 include:_spf.google.com ~all
```
Use the include line your email provider gives you. Two SPF records = SPF fails.

## 11. DMARC
**Check:** a TXT record at `_dmarc.yourdomain.com`.
```
v=DMARC1; p=none; rua=mailto:dmarc-reports@yourdomain.com
```
Start with `p=none` and read the reports for a few weeks, then move to `p=quarantine`, then `p=reject`. Set up SPF and DKIM first, or your own real email may be rejected.

---

## About grades
Very large sites sometimes skip some of these on purpose, for their own reasons. For most business websites they are standard, low-cost advice.

## Want help?
**AIMBEX Security** can check and fix these for you, and keep watching. Email **cto@aimbex.com**.
We only test systems we have written permission to test.

MIT licensed. Corrections welcome: open an issue.
