# Bulk SPF and DMARC check

Paste up to 50 domains and see which ones have missing or broken SPF, DMARC and MX records. Free, no sign-up.

**Open it:** https://cardinelabs.github.io/domain-check/

SPF is read in the order a mail server reads it. When a record breaks halfway, the page says where, why, and which senders after that point no longer count. DMARC follows the standard of May 2026 (RFC 9989).

We compared the reading with [pyspf](https://pypi.org/project/pyspf/) on 2,613 real records. Of the 1,476 breaks the page calls certain, pyspf confirmed 1,473. Two of the other domains publish the same record twice, and some DNS services drop the copy. The third has name servers that disagree with each other. When a record depends on who sends the message, the page says so.

We read the first 50,000 domains of the Tranco list the same way: [1,492 of the 36,580 with SPF have a record that stops before the end](https://cardinelabs.github.io/domain-check/broken-spf-records/).

The lookups go from your browser straight to Cloudflare's public DNS. Cardine Labs does not receive the domain names.

Made by [Cardine Labs](https://cardinelabs.github.io/). All rights reserved.
