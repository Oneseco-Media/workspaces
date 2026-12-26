# Oneseco Media | Company records

## 2026-12-26 · Oneseco.com domain milestone

Oneseco Media connected its flagship homepage to **[www.oneseco.com](https://www.oneseco.com/)**. Visitors can now use either spelling of the company domain. Kevo confirmed in a browser that [oneseco.com](https://oneseco.com/) forwards to the www address. ChatGPT Sites reported the custom hostname and its HTTPS certificate active.

**The site remains private.** The domain works, but the owner has not approved public access. Keep version 1.0 frozen. Obtain Kevo’s explicit approval before publishing changes or opening access.

## Website project home

[Oneseco-Media/workspaces](https://github.com/Oneseco-Media/workspaces) is the official repository for website documentation, decisions and progress. Start here when connecting ChatGPT to the project. The repository is public. Keep private site files, verification values, account details and credentials out of commits, issues and screenshots.

| Address | Role | Status on December 26, 2026 |
| --- | --- | --- |
| [www.oneseco.com](https://www.oneseco.com/) | Canonical homepage hosted by ChatGPT Sites | Active HTTPS, restricted audience |
| [oneseco.com](https://oneseco.com/) | Cloudflare redirect to the canonical homepage | Browser test passed |
| [github.oneseco.com](https://github.oneseco.com/) | GitHub Pages project hub | Assigned in this repository’s [CNAME](CNAME) |
| [shop.oneseco.com](https://shop.oneseco.com/) | Separate storefront linked from the homepage | Outside the homepage deployment |
| `sites.oneseco.io` | Additional Sites hostname | Certificate validation pending, tracked separately |

Keep the repository’s Pages domain set to `github.oneseco.com`. The homepage has a separate hosting configuration. Connecting this repository to ChatGPT does not authorize a deployment, DNS change or audience change.

## Homepage v1.0

The Houston studio homepage introduces media production, digital projects, store and merchandise, and consulting. Featured projects include Beatin’ Da Block, Drafts Developer Edition and Relay713. Navigation links to the projects, company background, storefront and GitHub organization.

The approved design uses a pixel-art Houston sunset, a rooftop character in a purple coat, a crown logo and four SVG service icons. Preserve the dark background (`#0d091b`), purple (`#bd92ff`), gold (`#ffc550`), Arial and Courier New typography, mobile menu, expandable project descriptions and reduced-motion support.

| Baseline reference | Value |
| --- | --- |
| Hosting project | Oneseco Media, slug `oneseco-media-houston` |
| Sites release | Version 1, designated v1.0 on December 19, 2026 |
| Sites source commit | `75051d70eb1b80358aa2b2c98f265b96b555ca58` |
| Private baseline archive | `Oneseco-Houston-v1.0.zip` in the owner’s ChatGPT Library |
| Private source export | `oneseco-homepage-v1.0.zip` in the owner’s ChatGPT Library |

The commit belongs to the Sites source repository. The public workspace holds the project record. In the private source export, `dist/index.html` contains HTML, CSS, JavaScript and inline SVGs. `dist/houston.png` supplies the artwork. `.openai/hosting.json` specifies the static root. No build step or package installation is required.

## Design consolidation · December 26, 2026

The approved Houston homepage v1.0 is the single active flagship design. Earlier landing-page concepts and site-builder experiments are historical references, not parallel production designs. Retain their originals rather than deleting or redeploying them. Reuse useful ideas only in a separate development copy and only after review against the locked baseline.

- **Phase 1 — Frontend foundation: complete.** Homepage designed, approved, deployed with restricted access, backed up, and connected to the canonical domain.
- **Phase 2 — Functionality and destinations: next.** Inventory all homepage links, resolve unavailable destinations, and develop the linked project and storefront experiences independently without redesigning the homepage.
- **Phase 3 — Public launch: gated.** Every exposed link must reach its intended destination, desktop and mobile navigation must pass click-through testing, and the owner must explicitly approve publication and audience access.

Keep project documentation here; keep private source, assets, credentials and internal task records outside this public repository. Documentation changes do not authorize changes to the website, DNS, hosting or access policy.

## Lessons learned · December 26, 2026

### A network, not a monolith

Use the flagship website as the front door to independently maintained experiences. Each node has a purpose and can evolve without requiring a redesign of the other nodes.

| Node | Responsibility |
| --- | --- |
| [www.oneseco.com](https://www.oneseco.com/) | Flagship brand and navigation |
| [craft.oneseco.com](https://craft.oneseco.com/) | Mobile-friendly content and publishing node |
| [Oneseco-Media/workspaces](https://github.com/Oneseco-Media/workspaces) | Engineering project records and decisions |
| Cloudflare | Domain routing and connectivity |

The Craft root was verified to redirect to the Oneseco Media home page and return HTTP 200. A proposed Mobile Hub footer link was prepared against a separate copy of v1.0; it is not deployed.

### Build, verify, lock, extend

1. **Build:** Deliver a small, useful milestone.
2. **Verify:** Test real destinations and behavior, not just configuration or successful API responses. Read back changed records and ensure unrelated fields remain intact.
3. **Lock:** Record the approved version, preserve a recovery copy, document the source of truth, and obtain approval before changing production.
4. **Extend:** Develop the next function separately, validate it against the locked baseline, and release it only after review.

A live domain is not a public-launch approval. Consolidate previous experiments rather than maintaining competing designs. Separate completed milestones from unfinished release requirements. Treat automated changes as unverified until their expected result has been checked.

## Routing and verification

Cloudflare manages DNS and the root redirect. The `www` CNAME points to `custom-domains.chatgpt.site` with DNS only. The root web record (`@`) uses the Cloudflare proxy. Preserve the verification records and consult the Sites dashboard for their current values.

| Cloudflare single redirect | Configuration |
| --- | --- |
| Match | `(http.host eq "oneseco.com")` |
| Dynamic target | `concat("https://www.oneseco.com", http.request.uri.path)` |
| Response | 301 permanent redirect |
| Preserve query string | Enabled |
| Order | Last, after specific exceptions |

The rule matches the root hostname only. To check the first response without following it, run these commands from a terminal.

```sh
curl -sSI 'http://oneseco.com/'
curl -sSI 'https://oneseco.com/projects?check=1'
```

Expect a 301 and a Location header pointing to the HTTPS www address with the same path and query. The browser test confirmed the hostname change. The status code and path checks above are repeatable tests. A login prompt at the destination is expected while access is restricted.

## Recovery and release checklist

1. Retrieve the private source export and extract it into a new folder. Keep the original ZIP intact.
2. From the extracted folder, run `shasum -a 256 -c SHA256SUMS` on macOS. Stop if any file fails verification.
3. Run `python3 -m http.server 8080 --bind 127.0.0.1 --directory dist` and open [the local preview](http://127.0.0.1:8080/). Check the artwork, mobile navigation, project panels, storefront and GitHub links. Stop with Control+C.
4. Record proposed changes separately. Review desktop and phone layouts against v1.0. Keep draft code and unreleased art private.
5. Obtain explicit owner approval for the exact release and intended audience. After an approved release, record its date, version, source commit, backup and verification results here. Retain the v1.0 recovery point.

## Milestone log

- **2026-12-15** · Published the initial private homepage in ChatGPT Sites (Houston local date).
- **2026-12-19** · Preserved the production baseline and verified the source export.
- **2026-12-26** · Activated the www hostname and HTTPS certificate, confirmed the root redirect and designated this workspace as the website project home. Public launch remains a separate decision.
