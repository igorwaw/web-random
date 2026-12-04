---
title: "Software supply chain attacks beyond xz"
date: 2026-11-19T00:00:00
draft: true
tags:
  - security
---

In the [reproducible builds post](../reproducible-builds/) I wrote about the xz backdoor - years of patient social engineering to get one malicious build script into one library. It was impressive, but also unusual. Most supply chain attacks are much simpler, much faster, and target the place where modern software is weakest: dependencies. A typical JavaScript or Python project pulls in hundreds of packages, written by people you've never heard of, and updates them automatically. Every one of them is a way in.

Here's a short tour of the main techniques, with real examples, and what actually helps.

## Typosquatting

The simplest one: publish a malicious package with a name similar to a popular one, and wait for someone to make a typo in `pip install` or `npm install`. `reqeusts` instead of `requests`, `colourama` instead of `colorama` (a nice trap for British English speakers). The package usually works - it often just wraps the real one - but also runs a payload on installation, stealing credentials, SSH keys, cryptocurrency wallets or browser data.

Both PyPI and npm remove thousands of such packages every year, and security companies publish reports about new waves almost every week. It's cheap and automated, so attackers can afford a very low success rate.

## Dependency confusion

In 2021 Alex Birsan published research that made many companies nervous. Large organisations often use internal packages, with names like `company-auth-utils`, hosted on a private registry. Birsan noticed that these names leak - in public JavaScript files, error messages, GitHub repositories. He then published packages with the same names on the public npm, PyPI and RubyGems registries, with a higher version number.

Many build systems were configured to check both the private and public registry, and pick the highest version. The public one won. His (harmless) packages ran inside Apple, Microsoft, PayPal, Tesla, Shopify and dozens of other companies - earning him over 130,000 dollars in bug bounties.

It wasn't just a demonstration: in late 2022, PyTorch's nightly builds pulled a malicious `torchtriton` package from PyPI instead of PyTorch's own index, exactly this way.

## Hijacked and handed-over maintainers

Why create a new package when you can take over an existing one?

- **event-stream (2018)** - a popular npm package whose maintainer had lost interest. A volunteer offered to take over, was given publishing rights, and added a dependency containing code targeting one specific Bitcoin wallet application. No account was hacked - the access was given away voluntarily, which is what makes it similar to xz, on a smaller scale.
- **ua-parser-js (2021)** - a package with millions of weekly downloads. The maintainer's npm account was compromised, and malicious versions installing a cryptominer and a password stealer were published. They were live for a few hours.
- **The npm phishing wave (2025)** - a maintainer of `chalk`, `debug` and other basic packages fell for a convincing phishing email from a fake npm support domain. Malicious versions, intercepting cryptocurrency transactions in browsers, were published for packages with billions of weekly downloads combined. Shortly after, the **Shai-Hulud** worm went a step further: it stole npm tokens from developers' machines and used them to publish infected versions of their other packages automatically.

## Build pipelines and CI

The build system is part of the supply chain too, and a very attractive part - it has access to all the secrets.

- **Codecov (2021)** - attackers modified Codecov's Bash uploader script, which thousands of CI pipelines downloaded and ran with `curl | bash`. For two months, it sent the environment variables of every pipeline - full of credentials - to the attackers.
- **tj-actions/changed-files (2025)** - a popular GitHub Action used by over 23,000 repositories. Attackers compromised it and **moved the existing version tags** to point to a malicious commit, which dumped the CI secrets into the build logs. Anyone using `uses: tj-actions/changed-files@v45` got the malicious version, without changing anything. Many of those build logs were public.
- **3CX (2023)** - a desktop phone app signed and shipped to hundreds of thousands of customers with a backdoor. The attackers got into 3CX through another supply chain attack: an employee had installed a trojanised version of a different company's trading software. A supply chain attack inside a supply chain attack.

## Poisoned updates from trusted vendors

Some of the attacks with the widest reach didn't touch open source registries at all. The attackers got into a software vendor and shipped their payload through the vendor's own, properly signed, update mechanism - the one channel every customer trusts by design.

- **NotPetya (2017)** - attackers compromised the update server of M.E.Doc, Ukrainian accounting software used by almost every company doing business in Ukraine. The update delivered a wiper disguised as ransomware, which then spread through internal networks using the leaked NSA exploit EternalBlue and stolen credentials. It escaped Ukraine within hours: Maersk had to reinstall around 45,000 PCs and 4,000 servers, and Merck, FedEx's TNT and Mondelez were badly hit. Estimated total damage: around 10 billion dollars, making it probably the most expensive cyberattack so far.
- **CCleaner (2017)** - a backdoored, validly signed version of the popular cleanup tool was distributed from the official website and downloaded about 2.3 million times. The second stage was installed only on a few dozen machines at large tech companies - the millions of other victims were just collateral.
- **ASUS ShadowHammer (2019)** - a similar pattern: the ASUS Live Update tool, preinstalled on ASUS laptops, delivered a backdoor signed with ASUS's own certificate to possibly a million machines. The payload activated only on around 600 specific computers, identified by hard-coded MAC addresses.
- **SolarWinds (2020)** - attackers got into the build system of SolarWinds Orion, a network monitoring product, and inserted a backdoor (SUNBURST) during compilation. The source code in the repository was clean - the malicious code appeared only in the built and signed binaries. Around 18,000 customers installed the update, including several US government departments, Microsoft and FireEye, which eventually discovered the breach. This is exactly the attack that reproducible builds are designed to catch.
- **Polyfill.io (2024)** - a different flavour. `polyfill.io` was a popular service serving JavaScript compatibility code, embedded directly from its CDN by over 100,000 websites. In early 2024 the domain and the GitHub project were sold to a new owner, and a few months later the CDN started injecting code redirecting some mobile visitors to scam and gambling sites. Nobody installed anything - every site loading a script from a third-party domain had handed control of its pages to whoever owned that domain.

The common thread: a signature only proves who shipped the code, not that it's safe. Almost all of these updates were properly signed, and all of them came from the place they were supposed to come from. Polyfill.io didn't even need a signature - the domain itself was the trust.

## What actually helps

There's no single fix, but there are many cheap measures that would have stopped most of the attacks above.

**Lock files with hashes.** `package-lock.json`, `poetry.lock`, `uv.lock`, `Cargo.lock` record not just versions but checksums of each package. Install with `npm ci`, `pip install --require-hashes` or equivalent, so a build can't silently pick up a new version or a modified file.

**Don't update instantly.** Most malicious versions are found and removed within hours or days. Several package managers can now refuse versions newer than a given age (e.g. pnpm's `minimumReleaseAge`, uv's `exclude-newer`). A few days of delay would have avoided most of the npm incidents above. Dependabot and Renovate can also be configured to wait - and since July 2026 Dependabot waits 3 days by default before proposing a version update.

There's a tradeoff with security updates, though. When a fix for an actively exploited vulnerability is released, waiting a few days means staying exposed for those few days - and attackers are quick to start exploiting a vulnerability once the fix (and the diff showing what was fixed) is public. So the delay is a sensible default for routine updates, but security fixes deserve an exception - after a quick look at what actually changed. Dependabot, for example, doesn't apply its cooldown to security updates.

**Scan your dependencies.** There are two kinds of tools here. Vulnerability scanners - `npm audit`, `pip-audit`, `cargo audit`, OSV-Scanner, Trivy, Grype, GitHub's Dependabot alerts - compare your lock file against databases of known vulnerabilities (CVEs, GitHub advisories, OSV). They're cheap to add to CI, but they only know about problems that have already been reported, and they tend to be noisy. The second kind - Socket, GuardDog, OpenSSF's package-analysis - look at the packages themselves: new install scripts, network access, obfuscated code, a sudden change of maintainer. That's the kind of signal that could flag a malicious release before anyone files an advisory about it. Neither would have caught xz, but they make the lazier attacks much less likely to succeed.

**Pin GitHub Actions by commit hash**, not by tag:

```yaml
# Tags can be moved:
- uses: actions/checkout@v4
# Commit hashes can't:
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
```

(Copy the real hash from the action's release page - the one above is an example of the format.) And give workflows the minimum `permissions:` they need, so a compromised step can do less damage.

**Configure private registries properly.** Use scoped packages (`@company/auth-utils`) on npm, and a single index that proxies the public one, instead of checking several and picking the highest version. That kills dependency confusion.

**Trusted publishing.** PyPI and npm can accept new releases only from a specific CI workflow, authenticated with OpenID Connect, with no long-lived tokens that can be stolen. Combined with provenance attestations (see my [post on signing software](../signing-software/)), you can check that a package was built from a specific repository, by a specific workflow.

**Mandatory 2FA** for maintainers, preferably phishing-resistant (security keys or passkeys). PyPI requires 2FA for all publishers. npm has been tightening the rules since the 2025 incidents: classic tokens were revoked, publishing tokens enforce 2FA by default, and tokens that bypass 2FA are being stripped of their powers, with direct publishing scheduled to go in early 2027. It wouldn't have stopped event-stream or xz, but it would have stopped most account takeovers.

**SBOMs** (Software Bill of Materials, in SPDX or CycloneDX format) - a list of everything that went into your build. It doesn't prevent anything, but when the next incident is announced, you can answer "are we affected?" in minutes instead of days.

**Fewer dependencies.** The most boring advice, and the most effective. Every dependency is code you run, written by someone you trust implicitly. Before adding a package for something you could write in 20 lines, it's worth asking whether it's worth it.

## In practice: a small project on GitHub

Here's what this looks like for a small Python project using uv and GitHub Actions - the npm version is almost the same, with `package-lock.json` and `npm ci` instead.

The workflow pins every action by commit hash, gives the job read-only access, and installs exactly what's in the lock file:

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read      # nothing more unless a job really needs it

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha> # v6.0.1
        with:
          persist-credentials: false   # don't leave the token lying around for later steps
      - uses: astral-sh/setup-uv@<sha> # v10.3.2
      - run: uv sync --locked          # fail if uv.lock doesn't match pyproject.toml
      - run: uv run pytest

  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha> # v6.0.1
        with:
          persist-credentials: false
      - uses: astral-sh/setup-uv@<sha> # v10.3.2
      - run: uv export --frozen --format requirements-txt -o requirements.txt
      - run: uvx pip-audit==2.10.1 -r requirements.txt --require-hashes --disable-pip
      - run: uvx zizmor==1.26.0 .github/workflows
```

(`<sha>` stands for the full 40-character commit hash.) To get the hash for a tag, `gh api repos/actions/checkout/commits/v6.0.1 --jq .sha` does the job, or a tool like `pinact` can rewrite a whole workflow file for you. The `# v6.0.1` comment isn't decoration - Dependabot reads it and updates both the hash and the comment.

The audit job does two things: `pip-audit` checks every locked dependency against known vulnerabilities, and `zizmor` checks the workflows themselves - unpinned actions, overly broad permissions, script injection through PR titles and the like. Note that the tools are pinned to a version too; `uvx pip-audit` alone would happily run whatever was published five minutes ago. (uv also has its own `uv audit` command, which reads `uv.lock` directly and skips the export step - but at the time of writing it's still a preview feature, so its interface may change.)

Then Dependabot, to keep the pins from going stale, with a cooldown for routine updates:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
  - package-ecosystem: "uv"
    directory: "/"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7
```

Finally, a few clicks in the repository settings: enable Dependabot alerts and security updates (security fixes come as separate PRs, without waiting for the cooldown), and, under Actions permissions, require actions to be pinned to a full commit SHA - so nobody, including future you, can quietly add `@v4` back.

## In practice: your own machine

For personal projects without any CI, your laptop is the build server - and it holds far more interesting secrets than a CI runner: SSH keys, browser sessions, password manager, cloud credentials. Some of the same ideas apply, configured once, globally.

**Delay new releases everywhere.** uv can apply the age limit to every project on the machine:

```toml
# ~/.config/uv/uv.toml
exclude-newer = "7 days"
```

Relative durations like this need uv 0.9.17 or newer - older versions only accept a fixed date. pnpm has the equivalent `minimumReleaseAge` (in minutes - `10080` for a week). When you do need a fresh security fix, override the setting for that one update, deliberately.

**Don't run install scripts.** Most malicious npm packages do their work in a `postinstall` script, the moment you install them. One line in `~/.npmrc` stops that:

```ini
ignore-scripts=true
```

A few packages genuinely need their scripts (native modules, mostly) - you'll notice when they break, and can run them explicitly. pnpm doesn't run dependency scripts by default since version 10, and asks you to approve them instead.

**Commit the lock file** even for a toy project, and install from it (`uv sync --locked`, `npm ci`) rather than re-resolving everything every time.

**Scan everything periodically.** OSV-Scanner can walk a whole directory tree, find every lock file in it, and check them all against the OSV database:

```bash
osv-scanner scan source -r ~/code
```

Put it in a weekly cron job or systemd timer, and old projects you forgot about stop being silent risks. For the malicious-package side, Socket's free `sfw` wrapper (`sfw npm install`, `sfw pip install`) checks packages against Socket's database before they're installed. uv has an opt-in malware check as well, enabled with `UV_MALWARE_CHECK=1`.

**Contain what you can.** Running unfamiliar projects inside a container or a dev container means a malicious dependency sees the project directory, not your home directory. It's the least convenient of these measures, so it's worth it mainly for code you've just cloned from somewhere and don't fully trust.

## SLSA

If you want a framework for all this, **SLSA** (Supply-chain Levels for Software Artifacts, pronounced "salsa") is an OpenSSF specification describing increasing levels of build integrity. It started at Google, based on its internal build practices, and is now a vendor-neutral project.

The central idea is **provenance**: a signed, machine-readable statement saying "this artifact, with this hash, was built from this repository at this commit, by this build platform, using this workflow". Instead of trusting a binary because it came from the right website, you check that it was built from the source you think it was.

The **Build track** has four levels:

- **Build L0** - nothing. Most software in the world.
- **Build L1** - provenance exists. The package comes with a document describing how it was built. It can still be forged or incomplete, but it already helps with mistakes and with answering "what exactly is in this release?".
- **Build L2** - the build runs on a hosted build platform (GitHub Actions, GitLab CI, Google Cloud Build...), and the platform itself signs the provenance. A release built on a developer's laptop and uploaded by hand can't reach this level - which is exactly how many of the account-takeover attacks above worked: a stolen token, and a malicious version published from somewhere other than the project's CI.
- **Build L3** - a hardened build platform. Builds are isolated from each other, nothing persists between runs, and the signing keys are out of reach of the build steps - so even a compromised build step or a malicious maintainer can't produce provenance claiming something false.

Earlier drafts of the specification went up to level 4, with two-person review and hermetic, reproducible builds. Version 1.0 (2023) dropped it to keep the levels achievable, and those requirements are moving into separate tracks instead - version 1.2 (late 2025) added a **Source track**, covering how the source code itself is protected: change history that can't be rewritten, enforced branch protection, and review of every change at the higher levels.

The nice part is that you don't need to implement any of this yourself - it's increasingly built into the tools you already use:

- **GitHub artifact attestations** (`actions/attest-build-provenance`) generate signed SLSA provenance for anything built in a workflow, which gives Build L2 out of the box. Doing the build and attestation in a reusable workflow, isolated from the calling one, gets you to L3. Consumers check it with `gh attestation verify`.
- **npm** packages published from CI with `npm publish --provenance` (or through trusted publishing) carry SLSA provenance, shown as a badge on the package page. `npm audit signatures` checks it for everything in your lock file.
- **PyPI** accepts attestations (PEP 740) for uploads made through trusted publishing, and the official PyPA publishing action generates them automatically.
- **slsa-github-generator** and **slsa-verifier** from the SLSA project itself, for other kinds of artifacts and stricter verification.

Would it have stopped the attacks above? Partly. Build L2 provenance makes a package published with a stolen token stand out - it either has no provenance, or provenance pointing to the wrong place. Build L3 targets exactly the SolarWinds scenario of a build process modified to inject code. But SLSA says nothing about whether the source code is malicious: event-stream and xz were built and published entirely legitimately, from the official repositories. Provenance proves where something came from, not that it's good.

Reproducible builds fit nicely on top of that: SLSA tells you how something was built, reproducible builds let you check it independently, without trusting the build platform at all.

## Should you care?

As a developer: yes, more than about almost any other security topic. Your own code is probably a small fraction of what you ship. Lock files, a short update delay and pinned CI actions take an afternoon to set up, and protect you from the majority of the attacks described here. The xz-style long game is much harder to defend against - but it's also much rarer.

## Sources

- Alex Birsan, [Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies](https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610) (Medium, 2021)
- [Compromised PyTorch-nightly dependency chain between December 25th and December 30th, 2022](https://pytorch.org/blog/compromised-nightly-dependency/) (PyTorch blog, 2022)
- [Details about the event-stream incident](https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident) (npm blog, 2018) and the original [GitHub issue](https://github.com/dominictarr/event-stream/issues/116)
- [Malware Discovered in Popular NPM Package, ua-parser-js](https://www.cisa.gov/news-events/alerts/2021/10/22/malware-discovered-popular-npm-package-ua-parser-js) (CISA, 2021)
- [npm debug and chalk packages compromised](https://www.aikido.dev/blog/npm-debug-and-chalk-packages-compromised) (Aikido, 2025)
- [Widespread Supply Chain Compromise Impacting npm Ecosystem](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem) (CISA, 2025) - the Shai-Hulud worm
- [Codecov Bash Uploader security update](https://about.codecov.io/security-update/) (Codecov, 2021)
- [Supply Chain Compromise of Third-Party GitHub Action, CVE-2025-30066](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-github-action-cve-2025-30066) (CISA, 2025) and [CVE-2025-30066](https://nvd.nist.gov/vuln/detail/CVE-2025-30066) at NVD
- [3CX Software Supply Chain Compromise Initiated by a Prior Software Supply Chain Compromise](https://cloud.google.com/blog/topics/threat-intelligence/3cx-software-supply-chain-compromise) (Mandiant, 2023)
- Andy Greenberg, [The Untold Story of NotPetya, the Most Devastating Cyberattack in History](https://www.wired.com/story/notpetya-cyberattack-ukraine-russia-code-crashed-the-world/) (Wired, 2018), and [Analysis of TeleBots' cunning backdoor](https://www.welivesecurity.com/2017/07/04/analysis-of-telebots-cunning-backdoor/) (ESET, 2017) - the M.E.Doc update mechanism
- [Update to the CCleaner 5.33.6162 Security Incident](https://blog.avast.com/update-to-the-ccleaner-5.33.6162-security-incident) (Avast, 2017)
- [Operation ShadowHammer](https://securelist.com/operation-shadowhammer/89992/) (Kaspersky, 2019)
- [Highly Evasive Attacker Leverages SolarWinds Supply Chain to Compromise Multiple Global Victims With SUNBURST Backdoor](https://cloud.google.com/blog/topics/threat-intelligence/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor) (FireEye/Mandiant, 2020), and [SUNSPOT: An Implant in the Build Process](https://www.crowdstrike.com/blog/sunspot-malware-technical-analysis/) (CrowdStrike, 2021)
- [Polyfill supply chain attack hits 100K+ sites](https://sansec.io/research/polyfill-supply-chain-attack) (Sansec, 2024)
- [pnpm settings](https://pnpm.io/settings) (`minimumReleaseAge`) and [uv settings reference](https://docs.astral.sh/uv/reference/settings/) (`exclude-newer`)
- [Dependabot version updates introduce default package cooldown](https://github.blog/changelog/2026-07-14-dependabot-version-updates-introduce-default-package-cooldown/) (GitHub, 2026) and the [Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)
- Dependency scanners: [pip-audit](https://github.com/pypa/pip-audit), [OSV-Scanner](https://google.github.io/osv-scanner/), [Trivy](https://github.com/aquasecurity/trivy), [Grype](https://github.com/anchore/grype), [GuardDog](https://github.com/DataDog/guarddog), [OpenSSF package-analysis](https://github.com/ossf/package-analysis)
- Trusted publishing: [PyPI](https://docs.pypi.org/trusted-publishers/) and [npm](https://docs.npmjs.com/trusted-publishers)
- [2FA Required for PyPI](https://blog.pypi.org/posts/2024-01-01-2fa-enforced/) (PyPI blog, 2024)
- npm authentication changes: [Our plan for a more secure npm supply chain](https://github.blog/security/npm/our-plan-for-a-more-secure-npm-supply-chain/) (GitHub, 2025), [Strengthening npm security](https://github.blog/changelog/2025-09-29-strengthening-npm-security-important-changes-to-authentication-and-token-management/) (GitHub, 2025), [Restricting npm bypass-2FA granular access tokens](https://github.blog/changelog/2026-07-31-restricting-npm-bypass-2fa-granular-access-tokens) (GitHub, 2026)
- SBOM formats: [SPDX](https://spdx.dev/) and [CycloneDX](https://cyclonedx.org/)
- [zizmor](https://docs.zizmor.sh/) and [pinact](https://github.com/suzuki-shunsuke/pinact)
- [Dependabot integration](https://docs.astral.sh/uv/guides/integration/dependabot/) (uv docs)
- [GitHub Actions policy now supports blocking and SHA pinning actions](https://github.blog/changelog/2025-08-15-github-actions-policy-now-supports-blocking-and-sha-pinning-actions/) (GitHub, 2025)
- [uv audit announcement](https://astral.sh/blog/uv-audit) (Astral)
- [pnpm approve-builds](https://pnpm.io/cli/approve-builds)
- [Socket Firewall Free](https://docs.socket.dev/docs/socket-firewall-free)
- [SLSA](https://slsa.dev/) and the [SLSA v1.2 specification](https://slsa.dev/spec/v1.2/)
- [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) (GitHub docs), [Generating provenance statements](https://docs.npmjs.com/generating-provenance-statements) (npm docs), [PEP 740 - Index support for digital attestations](https://peps.python.org/pep-0740/)
- [slsa-github-generator](https://github.com/slsa-framework/slsa-github-generator) and [slsa-verifier](https://github.com/slsa-framework/slsa-verifier)
