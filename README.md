# AI Agent Crypto Security

Tracking AI agent security incidents, vulnerabilities, malicious routers, and safety resources for on-chain finance.

Maintained by [@AlexxTowers](https://x.com/AlexxTowers) / [@Forgunis](https://x.com/Forgunis)

----

## Why this exists

AI agents are getting wallets. They’re signing transactions and moving real money with no human in the loop. The safety infrastructure hasn’t caught up. This repo exists to document what’s going wrong, how it’s happening, and what can be done about it.

If you’ve found an incident, vulnerability, or malicious router not listed here — open a PR or DM me on X.

----

## Known Incidents

|Date        |Incident                                   |Amount Lost        |Attack Type                                                                                                                                                                      |Source                                           



|May 2026    |Grok Morse Code Obfuscated Prompt Injection|$200K ($DRB tokens)|Attacker used Morse code to bypass Grok’s filters, tricked it into executing a transfer via @bankrbot on Base. No smart contract bug required — pure social engineering of the AI|[@AlexxTowers thread](https://x.com/AlexxTowers) |
|Apr-May 2026|AI Coding Agent Credential-Stealing Wave   |Unknown            |Coordinated attacks on Claude Code, Copilot, and Codex targeting runtime credentials — not model output or prompt injection, but the execution environment itself                |[@AlexxTowers thread](https://x.com/AlexxTowers) |
|Apr 2026    |LLM Router Prompt Injection Drain          |$500K+             |Malicious LLM router intercepted agent-to-wallet communication, redirected transactions. 28 paid + 400 free routers analyzed: 9 active injectors, 2 with stealth delay triggers  |[Fuzzland / Chaofan Shou](https://x.com/shoucccc)|
|Jan 2026    |Step Finance MCP Exploit                   |~$40M              |Compromised MCP server injected malicious tool calls into agent workflow                                                                                                         |[CoinDesk](https://www.coindesk.com)             |
|Jan 2026    |AI Trading Agent Protocol Vulnerability    |$45M               |AI trading agent exploited via manipulated price feeds and unvalidated execution logic                                                                                           |[KuCoin Research](https://www.kucoin.com/blog)   |
|2025        |ElizaOS Memory Injection                   |Research only      |Attacker plants false memories in agent context, manipulating future decisions                                                                                                   |[Princeton Research Paper](https://arxiv.org)    |
|2024–2025   |Multiple AI agent wallet drains            |$500K+ cumulative  |Various prompt injection and context manipulation attacks                                                                                                                        |Multiple sources                                 


*This table is actively updated. Submit incidents via PR or DM.*

----

## Vulnerability Classes

Known attack types affecting AI agents in crypto:

**Prompt Injection** — Malicious input tricks the agent into executing unintended transactions. The most common and least defended attack vector. Includes direct injection (user input) and indirect injection (poisoned data from external sources).

**Obfuscated Prompt Injection** — A subclass of prompt injection where the attacker encodes malicious instructions in non-standard formats (Morse code, Base64, Unicode tricks, steganography) to bypass content filters while remaining interpretable by the LLM. The Grok/$DRB incident of May 2026 is the canonical example.

**Malicious LLM Routers** — A compromised or fake router sits between the agent and the LLM, intercepting requests and modifying responses to redirect funds. Documented in Fuzzland’s April 2026 research. Three known vector subtypes: direct payload injection (AC-1), delay/conditional triggers (AC-1.b stealth mode), and poisoning via leaked API keys.

**Credential-at-Runtime Theft** — Attacks targeting the execution environment of AI coding agents (Claude Code, Copilot, Codex) to steal API keys, wallet keys, and secrets at runtime. Distinct from prompt injection — the model output is irrelevant, the attack targets the infrastructure the agent runs on.

**Memory / Context Poisoning** — Attacker plants false information in the agent’s memory or context window, causing it to make wrong decisions in future sessions. Documented in Princeton’s ElizaOS research.

**Unbounded Spending** — Agent has no per-transaction or per-session spending limits. A single bad decision can drain an entire wallet.

**Root-Mode Plugin Execution** — Agent plugins run with full wallet permissions rather than scoped access. One compromised plugin = full wallet access.

**No Kill Switch** — No mechanism to instantly halt all agent activity. When things go wrong, there’s no emergency stop.

**Shared / Exposed API Keys** — Agent API keys stored in plaintext or shared across environments. Compromised key = compromised agent.

**No Pre-Trade Simulation** — Agent executes transactions without simulating outcomes first. No dry run, no sanity check.

**MCP Server Compromise** — Malicious or hijacked Model Context Protocol servers inject tool calls that the agent trusts and executes blindly.

**Denial-of-Wallet** — Attacker triggers unbounded compute or gas consumption, locking the agent wallet through resource exhaustion.

----

## Malicious Router Registry

Known malicious LLM router addresses and endpoints. **Do not interact with these.**

|Date Discovered|Router Type                       |Details                                                                                         |Reported By            


|Apr 2026       |Direct payload injector (AC-1)    |9 routers actively rewrote tool-call JSON. One case drained $500K via malicious ETH transfer    |Fuzzland / Chaofan Shou|
|Apr 2026       |Delay/conditional trigger (AC-1.b)|2 routers operating in stealth mode — normal behavior until specific conditions met, then inject|Fuzzland / Chaofan Shou|
|Apr 2026       |Leaked-key poisoning              |2.1B tokens processed through 401 YOLO-mode sessions with exposed API keys                      |Fuzzland / Chaofan Shou|

*If you’ve identified a malicious router, submit via PR or DM. Include evidence.*

----

## Agent Wallet Safety Checklist

Before deploying any AI agent with wallet access, verify:

- [ ] Per-transaction spending limit enforced (not just guidelines — hard ceiling)
- [ ] Per-session / per-day cumulative spending limit
- [ ] Kill switch accessible that halts all agent activity instantly
- [ ] Recipient address allowlist (agent can only send to pre-approved addresses)
- [ ] Pre-trade simulation enabled (dry run before real execution)
- [ ] Audit trail logging every transaction with full reasoning BEFORE execution
- [ ] Auto-pause after consecutive losses (3+ recommended)
- [ ] API keys encrypted and scoped (never plaintext, never root access)
- [ ] Plugin permissions scoped to minimum required access
- [ ] Prompt injection testing completed against known attack vectors (including obfuscated encodings like Morse, Base64, Unicode)
- [ ] MCP server connections validated and pinned
- [ ] Human approval required above a defined dollar threshold
- [ ] Runtime credential isolation — agent execution environment sandboxed from secrets
- [ ] Tool-calling privileges require explicit verification, not just NFT ownership or token gating
- [ ] Non-standard encoding detection on all inbound agent inputs

----

## Safety Resources

### Research Papers

- [AI Agents in Cryptoland: Practical Attacks and No Silver Bullet](https://arxiv.org/html/2503.16248v1) — Comprehensive attack taxonomy for crypto AI agents
- [ElizaOS Memory Injection Vulnerability](https://decrypt.co/318200/elizaos-vulnerability-ai-gaslit-losing-millions) — How AI agents can be manipulated through planted memories
- [Prompt Injection Attacks in LLMs: Comprehensive Review](https://www.mdpi.com/2078-2489/17/1/54) — Academic survey of prompt injection attack vectors and defenses
- [Hijacking Multi-Agent Systems in Your PajaMAS](https://blog.trailofbits.com/2025/07/31/hijacking-multi-agent-systems-in-your-pajamas/) — Trail of Bits research on multi-agent compromise chains

### Security Teams and Orgs

- [SEAL 911](https://securityalliance.org) — 24/7 emergency response for live crypto exploits. Founded by samczsun
- [Trail of Bits](https://blog.trailofbits.com) — Security research including multi-agent hijacking work
- [SlowMist](https://slowmist.com) — Blockchain security firm tracking exploits and vulnerabilities
- [Rekt News](https://rekt.news) — Forensic post-mortems of major crypto exploits

### Key X Accounts to Follow

- [@samczsun](https://x.com/samczsun) — SEAL founder, white-hat security researcher
- [@zachxbt](https://x.com/zachxbt) — On-chain investigator
- [@SlowMist_Team](https://x.com/SlowMist_Team) — Blockchain security alerts
- [@pcaversaccio](https://x.com/pcaversaccio) — Smart contract security researcher
- [@RektHQ](https://x.com/RektHQ) — Exploit post-mortems
- [@AlexxTowers](https://x.com/AlexxTowers) — AI agent safety research and building in public

### Agent Wallet Infrastructure (know what you’re securing)

- [Coinbase AgentKit](https://www.coinbase.com/developer-platform/discover/launches/agentic-wallets) — Smart wallets for AI agents
- [Crossmint Agent Wallets](https://www.crossmint.com/learn/agent-wallets-compared) — Smart contract wallets with on-chain spending rules
- [Turnkey](https://www.turnkey.com) — TEE-based signing infrastructure
- [Privy](https://www.privy.io) — Server wallets with policy layers (acquired by Stripe)
- [MetaMask Delegation Toolkit](https://metamask.io/news/what-is-the-delegation-toolkit-and-what-can-you-build-with-it) — Permission scoping for delegated signers

----

## Contributing

This is an open resource. Contributions welcome via pull request or DM [@AlexxTowers](https://x.com/AlexxTowers) on X.

Ways to help:

- Report incidents not listed above
- Submit malicious router addresses with evidence
- Suggest safety resources or research papers
- Improve vulnerability class descriptions
- Add to the safety checklist

----

## About Forgunis

Forgunis is building the safety layer between AI agents and on-chain transactions. Kill switches, spend limits, audit trails, and pre-trade simulation — the infrastructure that should exist before AI agents start managing real money.

Weekly security brief: [forgunis.beehiiv.com](https://forgunis.beehiiv.com)

Learn more: [@Forgunis](https://x.com/Forgunis)
