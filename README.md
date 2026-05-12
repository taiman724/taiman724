# Shunta Hayashi (taiman724)

Freelance software developer based in Fukuoka, Japan.  
Independent contributor to open source software projects through bounty-based engagements.

## About

I provide software development services as an independent contractor.  
My work consists of bug fixes, feature implementations, and security improvements for open source projects on GitHub. Each engagement is structured as a per-task freelance arrangement, with bounties posted publicly by project maintainers and paid through established bounty platforms.

I do not operate any merchant-of-record service or handle customer card information directly. All payments are processed through the bounty platforms listed below, which use Stripe and equivalent processors to disburse funds to contributors.

## Services

- Bug fixes and patches in production OSS codebases
- Feature implementation against maintainer-provided specifications
- Security vulnerability remediation
- Test coverage improvements and code review

## Recent public work

### OSS tooling

- **[gh-pr-trust-scan](https://github.com/taiman724/gh-pr-trust-scan)** — a CLI that scans a GitHub repository for AI-PR rejection signals (trust-gate workflows, AI-ban policies, rejection labels) before you fork. Python 3.10+, MIT-licensed, CI on push and pull requests.

### Writing

- **[Pre-fork due diligence for OSS contributors](https://dev.to/taiman724/pre-fork-due-diligence-for-oss-contributors-3e9o)** — first article in the *AI-assisted OSS contribution* series on dev.to. Walks through the rejection-vector landscape and introduces `gh-pr-trust-scan`.

### Upstream contributions in flight

- ONNX: [PR #7948](https://github.com/onnx/onnx/pull/7948) — fix prefix-collision in `_tar_members_filter` path containment check; aligns with CPython `tarfile.data_filter` (PEP 706) safety pattern.
- Smaller contributions across multiple repositories in good-first-issue / typo / docs / small-fix territory; visible in the [contribution graph](https://github.com/taiman724).

## Approach

All work is performed with AI assistance (Claude Sonnet 4.6 via Claude Code). AI disclosure is included in every PR body, every published article, and every public tool README. Code is reviewed and tested locally before submission. Pre-fork due diligence is dogfooded against my own scanner.

## Bounty Platforms

I take on contracted work through the following platforms:

- **Algora** — https://algora.io/taiman724
- **huntr** — https://huntr.com/user/taiman724 (OSS security)
- **IssueHunt** — https://issuehunt.io
- Direct GitHub issues with publicly posted bounties

## Contact

- GitHub: [@taiman724](https://github.com/taiman724)
- Location: Fukuoka, Japan

---

*This profile serves as the business page for my freelance software development activity. For business inquiries, please reach out via GitHub. Profile content maintained with AI assistance (Claude Sonnet 4.6 via Claude Code).*
