# Marko Uzelac — Engineering, Software & Digital Products

Independent software engineering and product development focused on practical web platforms, privacy-conscious tooling, audio technology, automation and digital infrastructure.

This repository is the public project and portfolio entry point for work maintained under the **MarkoUzelac** GitHub account.

## Areas of work

- **Audio technology:** browser-native and local-first audio processing, mastering workflows, loudness measurement, DSP and metadata tooling.
- **Digital security and privacy:** security research, evidence literacy, defensive mobile-security references and privacy-oriented software.
- **Web platforms:** Croatian and regional service directories, search, location-aware discovery, administration and SEO infrastructure.
- **Developer infrastructure:** GitHub Actions, Cloudflare Pages and Workers, deployment automation, reproducible builds and operational documentation.
- **Product engineering:** TypeScript, React, Vite, Node.js, Android-oriented tooling, API integrations and data-backed applications.

## Selected projects

| Project | Purpose | Repository |
|---|---|---|
| MasteringLocal.Pro | Audio mastering workstation and DSP platform | https://github.com/MarkoUzelac/mastering |
| MasteringLocal DSP | Local-first mastering and measurement architecture | https://github.com/MarkoUzelac/masteringlocal |
| IstraMajstor | Croatian directory for tradespeople and services in Istria | https://github.com/MarkoUzelac/istramajstor |
| NetSec Violations | Croatian-language digital security and privacy research portal | https://github.com/MarkoUzelac/SecHubPro |
| Sentinel Shield | Mobile/network security and signal-related tooling | https://github.com/MarkoUzelac/sentinel-shield |
| MP3 Metadata Studio | Local-first audio metadata and release preparation | https://github.com/MarkoUzelac/uzy |

## Live services and deployment notes

The following service associations are present in the connected Cloudflare account configuration. A configured project or custom-domain association is not, by itself, proof that the public site is currently healthy or that its latest source revision is deployed.

- Research portal: https://research.markouzelacuzy.com
- Security research site: https://security.markouzelacuzy.com
- Personal domain: https://markouzelacuzy.com
- MasteringLocal.Pro: https://masteringlocal.pro

As of the latest infrastructure inspection on 1 December 2026:
- `research.markouzelacuzy.com` is associated with the Cloudflare Pages project `uzy-digital-security`.
- `security.markouzelacuzy.com` is associated with the Cloudflare Pages project `netsec-violations`.
- The Cloudflare zones for `masteringlocal.pro`, `masteringpro.guru`, `masteringpro.online` and `masteringpro.shop` are pending activation because the observed nameservers still point to the registrar's nameservers rather than Cloudflare's assigned nameservers.
- The IstraMajstor repository documents `https://istramajstor.online` as its intended canonical production domain and cPanel as its production hosting target; live deployment must be independently verified.

## Engineering and evidence standards

- Do not describe a feature as operational unless it has been implemented and tested.
- Distinguish source-code configuration, successful CI, successful deployment, DNS/TLS status and live application health.
- Use primary sources for technical, legal, security and research claims; include dates and limitations.
- Never publish credentials, private user data, device identifiers or secret environment values.
- Do not invent customer counts, certifications, integrations, uptime figures or production capabilities.
- Keep release status explicit: **planned**, **implemented**, **CI-verified**, **deployed**, or **live-verified**.

## Technology

The portfolio includes work using TypeScript, JavaScript, React, Vite, Node.js, Web Audio, AudioWorklet, WebAssembly, Android technologies, Cloudflare, GitHub Actions, Supabase, Firebase and Stripe. The stack varies by project; consult each repository's documentation for its actual implementation.

## Contact and source

- GitHub: https://github.com/MarkoUzelac
- Portfolio domain: https://markouzelacuzy.com

Project-specific documentation and release status are maintained in the corresponding repositories.
