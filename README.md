### Hi, I'm Nick 👋

**Senior Security Engineer, London.** I build detections and defensive tooling, and I practise
on the offensive side (CTFs) so I know how attackers actually work. Looking for detection
engineering roles.

**Focus areas:** detection engineering · ATT&CK mapping · SOC triage automation · forensics · CTFs

#### Public work

| Project | What it is |
|---------|------------|
| [ai-soc-triage](https://github.com/nicksctf-art/ai-soc-triage) | **Detection.** ATT&CK-mapped log detections with time-windowed brute-force logic, Sigma rules and Sysmon / Windows event parsing. Rules own the verdict; an optional LLM summary only explains, guarded against prompt injection. Threat model and tests included. |
| [scope-guard](https://github.com/nicksctf-art/scope-guard) | **Guardrail.** Deny-by-default scope enforcer with per-tool flag allowlists and a tamper-evident audit log for authorized, AI-assisted security testing. Bypass cases are covered by regression tests. |
| [cybercup-2026-ctf-skills](https://github.com/nicksctf-art/cybercup-2026-ctf-skills) | **Attacker-mindset practice.** CTF solver playbooks (forensics, crypto, stego, OSINT, web) with a self-learning loop and a tested scrubber that stops flags, keys and tokens being committed. |

#### How I work
- **Authorized targets only:** CTF-provided infrastructure and lab machines.
- **Methods, not answers:** no flags or writeups for live events.
- **Fail closed, and test the guardrails.**
- I use Claude Code as a development aid and review everything it writes.
