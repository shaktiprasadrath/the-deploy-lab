# 5 exploited security holes and the fix for each: the full list

From the reel "5 security holes attackers are using right now". Free. All five were added to the [CISA Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) in December 2026. The date is when the bug was listed; attacks may have started earlier. Versions come from each vendor's advisory, read 27 Dec 2026: always check the advisory for newer updates.

| # | Bug | Listed | You are affected if | Fixed in | Cannot update today? |
|---|---|---|---|---|---|
| 1 | TeamCity CVE-2026-136858 | 10 Dec | You host TeamCity yourself (all versions). TeamCity Cloud needs no action | 2026.3, 2026.2.3, 2026.1.7 | Install the security patch plugin (2021.2 or later) and limit access to trusted networks |
| 2 | Vite CVE-2026-140097 | 11 Dec | Your dev server is open to the network (`--host` or `server.host`) | 8.3.7, 8.2.6, 8.1.7, 7.3.8, 6.4.6 (vite-plus 1.5.1) | Run the dev server without `--host` |
| 3 | VMware vCenter CVE-2026-123903 | 15 Dec | An attacker can reach your vCenter over the network | 9.1.2, 9.0.2.0300, 8.0 U3m (Cloud Foundation 5.x: 5.2.5) | The vendor lists no workaround. Keep vCenter on a closed admin network until you patch |
| 4 | Linux kernel CVE-2026-52910 | 9 Dec | You run a kernel from 4.5 on without the fix, and someone can run code on the machine | 7.1, 7.0.13, 6.18.36, 6.12.94, 6.6.143, 6.1.176, 5.15.210, 5.10.259 | Limit who can log in or run code. Your distro may ship the fix under another version number: check its security page |
| 5 | Next.js CVE-2025-29927 | 16 Dec | You host Next.js yourself and check logins in middleware. Sites on Vercel are protected | 15.2.3, 14.2.25, 13.5.9, 12.3.5 | Block outside requests that carry the `x-middleware-subrequest` header |

## Check what you run

```
npm ls vite next      # versions in a JavaScript project
uname -r              # the kernel that is running now (a new one needs a reboot)
```

**TeamCity: were you attacked?** JetBrains says to search `teamcity-server.log` for `of the existing agent, but different authorization token "<token>"`. A token that is not empty may mean an attempt.

## Who found it, and what happened

Company names were not published, so they are not here.

| Bug | Who found it | What is known about the attacks |
|---|---|---|
| vCenter | mochazz and Qi Qin (depthfirst); VulTeam and XGTP (ThreatBook) | Fix out 24 Nov 2026. On 29 Nov an unpatched server in Japan was attacked: fake admin account added, signing keys and 1,500+ directory entries taken ([Hive Pro](https://www.hivepro.com/threat-advisory/ai-driven-actor-hijacks-vcenter-sso-via-cve-2026-123903)) |
| Linux kernel | Eulgyu Kim | 4 Oct 2026: tried 3 times inside a US logistics company, likely failed. The attacker likely got in through Apereo CAS, a login system, and copied the user directory ([CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)) |
| Vite | g2hsec, spansh, martinpriest, zooyeon (GitHub names) | Attacks seen by Unit 42 and Lupovis; one kit looks for AI tool and cloud logins ([StepSecurity](https://www.stepsecurity.io/blog/vite-cve-2026-140097-dev-server-rce)). About 40,000 web addresses ran a Vite dev server on 15 Dec, not all of them unsafe ([Censys](https://censys.com/advisory/cve-2026-140097/)) |
| TeamCity | Jiawei Guo | Public 2 Dec, tried on watchTowr's trap servers 3 Dec. No victim published ([Help Net Security](https://www.helpnetsecurity.com/2026/12/03/teamcity-vulnerability-cve-2026-136858-fixed/)) |
| Next.js | Rachid Allam and Yasser Allam | Reported Feb 2025, fixed March 2025, on the US exploited list since 16 Dec 2026. No victim published ([Vercel](https://vercel.com/blog/postmortem-on-next-js-middleware-bypass)) |

## After you patch: check who got in

- **vCenter:** look for admin accounts you don't know (the Japan attacker used `svcmon`). If it was open to the internet, replace the signing certificate and reset admin passwords. Patching does not remove a planted account.
- **Vite:** if your dev server was open, treat the machine as broken into. Stop the server, update, then replace the keys and tokens stored on it.
- **Next.js:** check the login inside each page and API too, not only in middleware.

## Not a developer?

1. Turn on automatic updates on your phone, laptop, router and website.
2. If a company you use says it was attacked, follow its notice, and be careful with messages that pretend to be from it.
3. If you have a website, ask the person who runs it: "Do we use any of these five, and are they updated?"

## Official pages

1. https://blog.jetbrains.com/teamcity/2026/12/cve-2026-136858
2. https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7
3. https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39626
4. https://nvd.nist.gov/vuln/detail/CVE-2026-52910
5. https://github.com/vercel/next.js/security/advisories/GHSA-f82v-jwr5-mffw

Follow @thedeployailab on Instagram and The Deploy Lab on YouTube.
