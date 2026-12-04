---
title: "The state of post-quantum cryptography at the end of 2026"
date: 2026-12-03T22:00:00
draft: false
tags:
  - security
---

In December 2024 I wrote [a post about the state of post-quantum cryptography](/posts/post-quantum-2024/). Back then the standards had just been approved, adoption was low but rising. Since then we had two years of slow but steady progress, and then this week everything exploded. So here's an update.

## The Anthropic announcement

Let's deflate the hype first. Late last week rumours and leaks appeared: supposedly Anthropic was about to announce that AI had broken encryption. On November 30 the company published four theoretical papers with machine-checked proofs. A yet unreleased Claude model found a quantum algorithm that, in theory, solves some of the maths problems behind ML-KEM and ML-DSA faster than any previously known method.

Now, honest disclaimer: I don't understand them. The papers describe structured lattices, module learning with errors and Lean 4 proofs. I know what each individual word means. What they mean together, in this context - not necessarily. But I can read what independent cryptographers say, and they were remarkably unanimous. An independent group of 21 cryptographers (the Cryptography Incident Review Group, formed after Anthropic shared the results with some of them in mid-November) published an assessment the same day: against ML-KEM and ML-DSA as actually standardised, the new attack costs vastly more than the best attacks already known - and those were already far away from practical. Their words: "the scale of the new attack is galactic". Breaking even the weakest real-world parameter sets would take something like 2^1000 quantum operations. Sophie Schmieg at Google put it nicely: the end of the universe catches up with you in either case.

Even Anthropic says the findings change nothing for systems in use today, that ML-KEM and ML-DSA are still among the strongest asymmetric algorithms available. The UK's NCSC explicitly told everyone to carry on with their migration plans unchanged. So: overhyped announcement designed to catch people who read the title and nothing else (that is, almost everyone). An interesting theoretical result, wrapped in a week of the worst cryptography journalism I've seen in a while. Though I'll admit the announcement was great advertising for the very standards it was rumoured to break.

## Big Tech finally catches up

Then, on December 2, the NSA, CISA and the Office of the National Cyber Director issued a joint statement saying that AI advances present "a significant threat to cryptographic systems protecting sensitive information". And also that there is no "immediate and widespread threat". So, should we be afraid or everything is fine? Yes.

Later that day Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle issued a rare joint statement urging everyone to move to the NIST post-quantum standards and "accelerate the migration as soon as possible".

Well, nice of them to finally catch up. I wrote exactly this two years ago: the standards existed, harvest-now-decrypt-later was a real threat, and the sensible move was to switch as soon as possible. Apparently this advice only becomes urgent when an AI company has something to announce. And of course the market loved it - quantum-adjacent stocks jumped 6-10% in premarket trading, Cloudflare itself up 10%. Fear is good for business.

To be fair, the statement is fine advice. It's just funny that it took a press cycle for eight of the biggest companies on the internet to say in public what NIST, the NSA and various boring bloggers have been saying for years. And there are specific recommended dates: NCSC says the highest-priority systems should be migrated by 2031 and everything by 2035, Germany's BSI wants high-risk systems done by 2030. Personally, I think you can just update to a 2026 distro and be ready today.

## The standards

Two years ago the first three NIST standards were out and "more were coming". They are, but very slowly. In March 2025 NIST selected HQC as the second KEM running on completely different maths from the lattice-based ML-KEM - so in case a weakness is found in one of them, we have a backup. A decision that aged rather nicely this week: the current attack means nothing, despite the hype, but that doesn't mean ML-KEM is safe forever. The draft standard is expected in 2026, the final one in 2027. Meanwhile FIPS 206 (FN-DSA, based on Falcon) is still not final. That's because the signing process relies on floating-point Gaussian sampling, which is hard to implement safely (again, I'm not pretending I understand the maths behind it, I'm just quoting people who do), and the final standard is now expected in early 2027.

Signatures are lagging behind. ML-DSA and SLH-DSA exist, and private PKI can already use ML-DSA (some well-known providers that have it: AWS Private CA, Active Directory Certificate Services on Windows Server 2025), but there is still no publicly trusted post-quantum certificate of any kind. The CA/Browser Forum hasn't approved ML-DSA for public TLS - a ballot proposal was closed without a merge in October 2026 - and the industry can't even agree on the approach: Merkle tree certificates, pure ML-DSA chains and composite signatures are three competing proposals. So your traffic can already be quantum-safe end to end, while the certificate vouching for the server is still RSA or elliptic curves. But, as I wrote before: properly encrypting traffic as soon as possible is important to protect against harvest-now-decrypt-later attacks, while protecting current signatures against future attacks is much lower on the priority list.

## Cloudflare stats

Back to the stats, which tell a more satisfying story. When I last checked, post-quantum TLS traffic at Cloudflare was 13% in December 2024 (up from just 2% in January 2024). In September 2026 it was 70% (that's for the visitor-to-Cloudflare part). To be honest, I don't understand why it's not close to 100%, since all major browsers support ML-KEM since 2024. But still, in two years the curve went from "early adopters" to "the default".

The part between Cloudflare and their customers' origin servers is only at about 10% (up from under 1% at the start of 2025). So, just like before, servers lag behind clients.

Since the large share of webservers are behind Cloudflare, Fastly or a similar service, the traffic that's generally visible is mostly post-quantum TLS. We essentially outsourced internet encryption to CDN companies. As a fan of self-hosting I'm torn: it's wrong on general principles, but hey, it works. And apparently many people think that servers behind a reverse proxy don't need to be updated.

## Server software

In 2024, mainstream server software didn't support post-quantum standards. That has changed in 2025:

- OpenSSL 3.5, released in April 2025, has native support for ML-KEM, ML-DSA and SLH-DSA, and the default keyshares are now X25519MLKEM768 and X25519. Two OpenSSL 3.5 endpoints negotiate post-quantum key exchange with zero configuration. And since nginx, Apache, HAProxy and most of the Linux world sit on OpenSSL, upgrading the library upgrades half the internet.
- liboqs and the OQS providers, which two years ago were the only way to get any of this into OpenSSL, have been rendered obsolete by official support. Which is exactly what the project wanted.
- Go's standard library, my runner-up for "most common TLS server on the internet", got ML-KEM in February 2025.
- OpenSSH 10.0, released April 2025, made mlkem768x25519-sha256 the default key exchange, dropped DSA entirely and removed finite-field Diffie-Hellman from the server defaults. Since version 10.1 the client actively nags you: connect to a server without post-quantum key exchange and you get a big warning. Debian 13 and Ubuntu 26.04 ship versions new enough for all of this.

I don't have anything as old on my network, so I started Alpine 3.20 in a Docker container just to get this screenshot:

![SSH client warning against non-quantum-safe algorithm](ssh.png)

### The servers are still behind

Many companies tend to keep their servers (or their container images) on the same version of the distro for years. Debian 12 and Ubuntu 24.04 LTS, the most common distros on the internet, are still on OpenSSL 3.0.x and will be forever.

The software is now available and you just need to upgrade - Debian to 13, Ubuntu to 25.10, RHEL to 10.2 (Red Hat gets credit here: they backported the new OpenSSL to the old release). Which, of course, is sometimes impossible. In the past, I sometimes supported legacy systems that were 10+ years old. Those things happen with the enterprise systems, and even more with industrial devices.

## How to check common software for post-quantum support

- Browser: you can still go to [Cloudflare Research Post-Quantum](https://pq.cloudflareresearch.com/) but there's no need (unless you run a browser from 2024, in which case the lack of ML-KEM is the least of your worries)
- SSH client: type `ssh -Q kex` and look for a line starting with mlkem
- SSH server: connect with the `-vv` option and check "peer server KEXINIT proposal" (as a bonus "local client KEXINIT proposal" will show what your client supports). Alternatively, `nmap --script ssh2-enum-algos -sV -p 22 your.ssh.host`. In any case, look for mlkem.
- OpenSSL: `openssl list -kem-algorithms` and look for mlkem or kyber.
- The internet at large: [Cloudflare Radar](https://radar.cloudflare.com/post-quantum) tracks post-quantum adoption live.

## Verdict

Two years ago the story was "the standards are ready, now somebody please deploy them". The deployment largely happened. The first scare about the new standards turned out to be a theoretical result that independent cryptographers waved off within hours, and the collective response of governments and tech giants was to recommend the thing that was already happening. I'd call that a win.

## Sources

- [Discovering cryptographic weaknesses with Claude](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) (Anthropic, 2026)
- [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) (CIRG, 2026)
- [Forget the hyperbole. Here's what Anthropic's encryption paper really means.](https://arstechnica.com/security/2026/12/forget-the-hyperbole-heres-what-anthropics-encryption-paper-really-means/) (Ars Technica, 2026)
- [AI Broke a NIST Candidate. Not Your Encryption](https://postquantum.com/security-pqc/ai-cryptanalysis-hawk-aes/) (2026)
- [NCSC statement on recent post-quantum cryptography research](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research) (NCSC, 2026)
- [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) (CISA, 2026)
- [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) (2026)
- [Amazon, Apple, OpenAI, Anthropic and other top AI and tech companies urge moving to stronger encryption 'as soon as possible' in rare joint statement](https://fortune.com/2026/12/03/amazon-apple-openai-anthropic-and-other-top-ai-and-tech-companies-urge-moving-to-stronger-encryption-as-soon-as-possible-in-rare-joint-statement/) (Fortune, 2026)
- [Tech giants urge shift to post-quantum encryption after US gov't warning](https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html) (CNBC, 2026)
- [Timelines for migration to post-quantum cryptography](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) (NCSC, 2025)
- [Securing the Nation Against Advanced Cryptographic Attacks](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/) (Executive Order, 2026), coverage at [Cybersecurity Dive](https://www.cybersecuritydive.com/news/quantum-cryptography-white-house-executive-order/823530/)
- [NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption) (NIST, 2025)
- [ML-DSA Certificates Use X.509, But Aren't Yet For Public TLS](https://quantumzeitgeist.com/ca-browser-ml-dsa-certificates-use/) (2026)
- [Cloudflare targets 2029 for full post-quantum security](https://blog.cloudflare.com/post-quantum-roadmap/) (Cloudflare Blog, 2026)
- [Post-Quantum Encryption Worldwide](https://radar.cloudflare.com/post-quantum) (Cloudflare Radar)
- [Bringing more transparency to post-quantum usage, encrypted messaging, and routing security](https://blog.cloudflare.com/radar-origin-pq-key-transparency-aspa/) (Cloudflare Blog, 2026)
- [Post-Quantum TLS Adoption: What the Data Shows](https://edufabtech.com/blog/post-quantum-tls-adoption-data-cloudflare-ietf) (EduFabTech, 2026)
- [OpenSSL 3.5 Final Release](https://openssl-library.org/post/2025-04-08-openssl-35-final-release/) (OpenSSL Library, 2025)
- [Go 1.24 Release Notes](https://go.dev/doc/go1.24) (2025)
- [2026 update: The road to quantum-safe cryptography in Red Hat OpenShift](https://www.redhat.com/en/blog/road-to-quantum-safe-cryptography-red-hat-openshift) (Red Hat, 2026)
- [OpenSSH 10.0 Release Notes](https://www.openssh.com/txt/release-10.0) (OpenSSH, 2025)
- [OpenSSH: Post-Quantum Cryptography](https://www.openssh.com/pq.html)

