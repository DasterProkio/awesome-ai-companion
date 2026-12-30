# Contributing

Contributions that improve the accuracy, usefulness, and curation quality of this list are welcome.

## Inclusion Criteria

- The project is open-source, public-source, or openly reusable companion infrastructure.
- It is useful for long-term companion setups rather than only one-shot chatbot interactions.
- **Read the code of every project.** Descriptions state what the code actually implements; core logic, data flow, and how far it really runs must be confirmed in the codebase.
- **New projects are scanned automatically.** When a pull request adds a project, CI runs [ClamAV](https://github.com/Cisco-Talos/clamav) (malware), [GuardDog](https://github.com/DataDog/guarddog) (malicious-code patterns), [OSV-Scanner](https://github.com/google/osv-scanner) (known vulnerable dependencies) and [OpenSSF Scorecard](https://github.com/ossf/scorecard) (project health) on the linked repository and posts the results on the pull request. Malware means rejection; other findings are checked during code review.
- It is maintained, documented, functional, and distinct from existing entries.
- **The free version must be fully usable.** Charging for convenience is fine, such as paid hosting or giving paying users new releases a version or two earlier. Projects whose free version is deliberately limited (for example, history capped at 24 hours, or core features locked behind a subscription) are not listed. Core features here means what an individual uses with their companion; charging for enterprise-only features is fine.
- **No ads in the software.** Sponsor or donation links in the README are fine.
- **Projects that issue or promote their own crypto token are not listed.** This covers token trading links in the README or software, token launchpads, and projects that run on a token. Agent wallets and payment features are reviewed case by case: they can be listed when they are one feature of the project and unrelated to promoting a token.
- **No cold-start promotion or bulk marketing submissions.** We intentionally do not set a fixed minimum star count or repository age, so genuine independent projects are still reviewed on merit. Brand-new repos using this list for launch traffic (especially companion utilities for a closed-source or commercial product), bulk PRs spammed across many awesome lists (including by automated outreach agents), general AI tools outside long-term companionship, and duplicate implementations in saturated sections will be closed.
- Costs outside the project itself, such as model APIs, servers, and hardware, do not count as charging.
- Projects that later add paywalls to core features or add ads will be removed from the list.
- Projects that are unfinished, experimental, or unclear are tagged `verify` or `adapt`. `ready` is reserved for projects that work once installed.

## Examples of Submissions That Will Be Closed

The patterns below come up repeatedly in this repository and are closed right away. If you (or an automated submission agent) are about to open a PR like these, save everyone's time:

- **Brand-new open-source utilities tied to a commercial or closed-source product.** For example, a validator, converter, or receiver repo created a day or two ago with no real usage yet, where the main app or platform is closed-source and the README funnels readers back to the commercial site.
- **Bulk PRs sent across multiple awesome lists, or promo-only repos.** We check the submitter's recent PR history. Promotional PRs blasted to dozens of unrelated lists, or repos that only host a marketing README while the actual code lives behind a closed product or website, are closed immediately.
- **General AI tools outside long-term companionship.** For example, general model pricing directories, coding-agent arenas, general multi-agent task meshes, or full-stack SaaS/ERP multi-model chat frameworks repackaged as "companion workspaces."
- **Inactive communities or undisclosed paywalls.** For example, community sites with no ongoing user activity after launch, or submissions claiming "completely free / no paid tier" when the live site has paid memberships or locked features.
- **Low-differentiation duplicates in already saturated sections.** For example, yet another 3D VRM desktop companion or lightweight subtitle-slicing helper in sections that already list mature, full-featured alternatives, without a clear functional difference.

## Submitting a Change

1. Search the list for duplicates and closely related projects.
2. Inspect the candidate repository's codebase, architecture, license, pricing, release state, and actual viability.
3. Add the entry to the most specific category in `README.md` and keep the description factual and verified against code. Because the list is extensive, each entry description must stay strictly under 200 characters to keep the document concise and easy to scan.
4. Use the existing language, platform, and readiness metadata format.
5. End the entry with proper punctuation and run `npx awesome-lint` before opening a pull request.
6. If you are submitting your own project, say so in the pull request, state whether there is a paid version or commercial affiliation (and what any paid tier adds), and note in one sentence how it differs from existing entries in the same section.
7. **Optional:** If you mainly introduce or demo the project on social media (such as X/Twitter, Reddit, Xiaohongshu, Bilibili, or YouTube), feel free to include a link to that post in the PR description. It stays in the PR (not added to the README) and helps reviewers see real demos and community feedback faster. Skip this if you do not have one; review still relies on reading the code.

Please update `README.zh-CN.md` when you can provide an accurate Chinese translation. Otherwise, call out the missing translation in the pull request so it can be reviewed separately.

Open an issue when proposing a new category or when the right placement is unclear.
