# DNS and Web Administrator

using cloudflare

1. Site not loading at all

Cause: Cloudflare proxy was ON for the www A/AAAA records pointing to GitHub Pages IPs. Cloudflare intercepted traffic but had nowhere to forward it — just timed out.
Fix: Replaced the 8 proxied A/AAAA records with a single DNS-only CNAME www → rthomazel.github.io.

3. Bare golang.dev.br not resolving

Cause: No redirect from apex to www. The apex CNAME was proxied through Cloudflare but had no rule.
Fix: Added a Cloudflare Redirect Rule: http.host eq "golang.dev.br" → concat("https://www.golang.dev.br", http.request.uri.path).
For rules to work, CloudFlare redirect has to be on.