# Week 3 Notes – Check a Website's Security

## Websites Checked (19–21 Dec 2026)
- **flipkart.com** – shopping site
- **github.com** – developer platform
- **www.moderncoe.edu.in** – college website

## Tools Used (free, passive, public checks only)
- **SSL Labs** (ssllabs.com) – grades HTTPS/certificate setup, A+ to F.
- **Security Headers** (securityheaders.com) – grades the security headers a site sends, A+ to F.
- Used the "hide results" option. No attacks or other testing of any website.

## Key Terms
- **HTTPS:** Secure version of HTTP. It encrypts data between browser and website so others cannot read passwords or card details.
- **SSL/TLS certificate:** A digital ID card for a website from a trusted authority. It proves the site is genuine and enables encryption. It expires and must be renewed.
- **Security headers:** Instructions a site sends to the browser to behave safely.
  - **HSTS:** always use HTTPS
  - **Content-Security-Policy:** limits which scripts can run
  - **X-Frame-Options:** blocks hidden framing (clickjacking)
  - **X-Content-Type-Options:** stops file-type guessing
  - **Referrer-Policy / Permissions-Policy:** limit shared information and browser features

## Comparison

| Check | flipkart.com | github.com | www.moderncoe.edu.in |
|-------|--------------|------------|----------------------|
| SSL Labs grade | A | A+ | A |
| TLS 1.3 | Yes | Yes | Yes |
| HSTS | Missing | Enabled (long duration) | Missing |
| Security Headers grade | D | A | F |
| Headers present (of 6) | 1 (Content-Security-Policy) | 5 | 0 |
| Headers missing | HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy | Permissions-Policy | All six |

## Weakest Site: www.moderncoe.edu.in – 2 Improvements
1. **Turn on HSTS:** `Strict-Transport-Security: max-age=31536000; includeSubDomains`
2. **Add the missing protective headers:** X-Frame-Options (SAMEORIGIN), X-Content-Type-Options (nosniff), Referrer-Policy, then a tested Content-Security-Policy.

## Key Takeaways
- HTTPS alone is not enough; certificate setup and security headers matter too.
- All three sites had a strong HTTPS setup (A or A+). The big gap was in security headers.
- Headers are cheap to add through server settings.
