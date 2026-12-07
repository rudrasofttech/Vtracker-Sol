# Security policy

## Reporting a vulnerability

Please don't report security problems in public issues, discussions or pull requests.

Report them privately through GitHub instead:

1. Go to the repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Describe the problem, how to reproduce it and what an attacker could do with it.

We aim to reply within 7 days and to keep you updated until the problem is fixed. Once a fix is released, we're happy to credit you unless you'd rather stay anonymous.

## Supported versions

Security fixes are made on the `master` branch, which is what runs on [webstats.co.in](https://www.webstats.co.in). Older versions, including the obsolete `VTracker` project, are not supported.

## Scope

Examples of what we'd like to hear about:

- Ways to read another website's reports or data without permission
- Ways to add, remove or change websites without a valid login
- Injection through tracked data (page addresses, referrers, link text) into report pages
- Leaks of secrets, keys or visitor data
