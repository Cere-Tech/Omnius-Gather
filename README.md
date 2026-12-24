<p align="center">
  <img src="banner-github-social.png" alt="Omnius — gold hypercube with a blazing red eye" width="100%">
</p>

# Omnius Gather

**Gather here. Keep your connections.**

Omnius Gather is open-source social media built on a simple idea: people deserve better. No obtrusive ad spam, no harvesting your life to sell to the highest bidder, no friend limits, no stale feed doing less than zero for new connections, no propaganda firehose — just a place that actually helps people find each other and stay connected. Your connections and your data are yours, exportable from day one, and if you ever disagree with how it's run, fork it. That's real freedom.

## What it's for

- **Real connection** — tools that help people make new friendships and keep the ones they have, locally and beyond (Local / Nearby by ZIP).
- **Your data stays yours** — no personal-data harvesting for sale, export from day one, and a ban-recovery bundle so your connections survive any single operator.
- **Fun, never forced** — opt-in gamification (points, levels, spotlight) that's off by default and never pay-to-win.
- **Everyday life in one place** — marketplace listings, community sections, and a clearly separated, warned politics space.
- **Forks welcome** — open protocol and clients; trusted servers, anyone's nodes, plug-in clients. Don't like the rails? Get the fork out.

## Philosophy

Gather follows the Omnius cornerstones: modularity, interconnectivity, and flexibility, alongside ownership and portability ("you put in the work, you get to keep your work"), open source wherever possible, public disclosure, and forks welcome — "Don't like the rails? Get the fork out." Design the whole platform first, reward good-faith and small actors, keep extra fun strictly opt-in, no crypto (internal credits only), fair credit, provenance IDs advertised openly (ownership covers bad behavior too), and measure twice, cut once.

## Omnius Packet Protocol

Gather is planned to speak the shared **Omnius Packet Protocol** — a common envelope with capability negotiation ("announce capabilities, not identity"), a shared timeline, Maxivisor scoped tokens, Collab grants, and signed packets (design stage). Modules degrade gracefully standalone, so nothing is forced to depend on the whole family to be useful.

## Age and safety

Gather is **13+ minimum**. Social media can do real harm to younger kids, and Gather is not built for them — so under-13s are not welcome here, full stop.

That line has to be enforced without turning Gather into an identity checkpoint. Enforcement is privacy-preserving by design:

- **Self-attestation** at signup, plus **privacy-preserving age signals** where available (for example, an age-band signal from the device or platform that says "13 or over" without handing Gather a name, birthdate, or document).
- **Parental consent** where the law requires it for a minor's account or data.
- **No ID upload. No biometric age estimation** — no face scans, no document scans, no building a database of children's identities in the name of protecting them.
- **Jurisdictional variation is expected:** minimum ages and consent rules differ by country and state, and Gather instances must follow the law where their users are. Where a jurisdiction requires more than this baseline, the stricter rule applies there; where a law would require identity collection Gather refuses to do, that feature or region waits rather than the privacy line moving.

Adult material, where any Omnius space offers it at all, is separate from Gather's general social space and held to stricter lines: **18+ for non-generated adult material, 21+ for generated adult material**, behind their own clearly separated, age-restricted gates. Nothing adult belongs in spaces a 13-year-old can reach. Verified SFW generated content may be any age (Gather itself remains 13+); if publicly displayed generated content is reported as not actually SFW, it is always removed from public display pending review, and reinstated only if verified SFW.

## Licensing

Decided 2026-12-23. This licensing policy is for **Gather**; other Omnius projects keep their own licensing.

- **Backend and official frontend / hosted-site / node / server code: AGPL-3.0-only.** If you run a modified Gather as a public service, the people using it can get the source of the version you run. Forks are welcome — they just can't go closed while serving the public.
- **Plugin/theme/API exception:** build on top of Gather through its plugin, theme, and API interfaces and your version is yours — closed, commercial, whatever licensing you choose. Things built through the front door belong to their builders.
- **Bad actors:** derivative platforms that act in bad faith may have their platform access (federation/trust/flagship access) revoked. That's an access policy, not a license condition — anyone may run a node; nobody is entitled to the flagship's trust.
- **Spec/protocol and SDKs: MIT.** Simple on purpose, so anyone can implement or build against Gather.
- **Contributors keep their own work.** DCO sign-off, no CLA. If CereTech likes something you made, we'll either make our own version or reach out for your full permission to use yours.
- Anything already released under MIT stays MIT — grants already made are irrevocable. Exact AGPL-3.0 text and exception wording will ship with the code when code lands; a plain-English summary lives in [Omnius Legal](https://github.com/Cere-Tech/Omnius-Legal/blob/main/LICENSING.md).

## Status

Design and vision stage. Flagship instance first, PWA first, dating deferred. Ad model and v1 scope are still being decided in the open; licensing is settled (see Licensing above).

## The Omnius family

Gather is one part of [Omnius](https://github.com/Cere-Tech) — open tools you own, built by CereTech: Persona (characters), Gather (social), Freeport (game store), Beatstorm (music creation), Tephra (AI-DJ radio), SongSense (music packets for AI), Maxivisor (identity/SSO, credits, messaging, and admin around a hardened core), Collab (the builder's go-between), Vessara (character bodies), and Legal (unified plain-English Terms/Privacy).

Gather backend and official frontend/node/server code AGPL-3.0-only with a plugin/theme/API exception; spec/SDKs MIT (see Licensing above). By CereTech.
