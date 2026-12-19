### Hi, I'm nicksctf 👋

I play CTFs and build tooling that helps AI agents solve them **safely**: inside the
challenge scope, with methods shared and flags never leaked.

**Focus areas:** forensics · cryptography · steganography · OSINT · web · agentic CTF tooling

#### Public work

| Project | What it is |
|---------|------------|
| [ai-soc-triage](https://github.com/nicksctf-art/ai-soc-triage) | *Built with Claude Code.* **Defense.** ATT&CK-mapped log detections plus a prompt-injection-guarded Claude summary. Rules own the verdict, the LLM only explains. Threat model included, 19 tests. |
| [scope-guard](https://github.com/nicksctf-art/scope-guard) | *Built with Claude Code.* **Authorized-testing guardrail.** Deny-by-default scope enforcer with per-tool flag allowlists and a tamper-evident audit log for AI-driven recon tooling. 53 tests, including 26 bypasses found in an independent review. |
| [cybercup-2026-ctf-skills](https://github.com/nicksctf-art/cybercup-2026-ctf-skills) | *Built with Claude Code.* Nine CTF solver playbooks (Claude-skill format) plus a self-learning loop. Lessons are recorded and synced back, and a tested scrubber blocks flags, keys and tokens from ever being committed. 38 tests, CI on every push. |

#### Security practice
- **Authorized targets only:** CTF-provided infrastructure and lab machines in scope.
- **Methods, not answers:** no flags or writeups for live events.
- **Fail closed:** the secret/flag scrubber refuses to run outside a git repo, and renamed files can't dodge it.
- **Test the guardrails:** reproducible suites, and independent review of the security-critical code.

<!--
TODO (owner): add ONLY items that are true and verifiable, then delete this comment.

#### Credentials & profiles
- CTF profile: <CTFtime / HTB / TryHackMe / picoCTF link>
- Certifications: <e.g. Security+, eJPT, OSCP — with credential/verification link>
- Employment / education in security: <role, org, or course>
- LinkedIn: <link>
- Disclosures / CVEs / bug bounty: <links, if any>
-->
