# Security

## Reporting a vulnerability

Email **work@softwaresamurai.net**. Please don't open a public issue for anything
security-relevant — a private report gives a fix a chance to land before the
problem is public.

Tell me what you can:

- What the issue is, and which repository or site it affects
- How to reproduce it
- What an attacker gets out of it

You'll get an acknowledgement within a few days. This organisation is one person,
and some of it is nights-and-weekends work — I'd rather set that expectation
honestly than promise a number I'd miss.

I'll tell you what I've decided to do and roughly when, and I'll credit you when a
fix ships unless you'd rather I didn't.

## Scope

Anything in a repository under this organisation, and the sites they deploy:

- `softwaresamurai.net`
- `superheroes.softwaresamurai.net`

Out of scope: findings against third-party services this org merely uses (GitHub,
Cloudflare) — report those to the vendor. Automated scanner output with no
demonstrated impact isn't much use on its own; show me what it actually does.

## What I ask

Don't run tests that degrade the service for anyone else, don't access, modify or
retain data that isn't yours, and don't use a finding to reach further into a
system than proving it required.
