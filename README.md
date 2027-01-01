# Awesome-AI-Application-Security

## Top AI Application Security Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on AI Application Security, LLM Vulnerability Scanning, Red Teaming & Runtime Defense*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Application Security**. These tools protect generative AI applications, RAG pipelines, LLM APIs, and model supply chains from prompt injections, jailbreaks, sensitive data leakage, model serialization exploits, hallucinations, and adversarial attacks.



**Examples** include Palo Alto Networks AI Application Security (Prisma AIRS), Protect AI, Lakera, HiddenLayer, Wiz, CalypsoAI, Robust Intelligence, Arthur Shield, Aporia, and Patronus AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, automated LLM vulnerability scanning, adversarial red-teaming, model artifact auditing, and inline prompt/response firewalls — ideal for AppSec engineers, AI developers, and DevSecOps teams building secure AI applications.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global AI application security market is estimated at **$3.5B–$5B in 2026–2027** and is projected to grow at over **30% CAGR** as enterprises deploy agentic workflows and RAG pipelines into production. The market is **moderately fragmented**, featuring a mix of hyperscale cybersecurity acquirers (Palo Alto Networks, Google/Wiz, Cisco, Check Point, F5) consolidating point solutions alongside specialized, fast-growing startups.

## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Wiz for AI](https://wiz.io)** | Cloud-native AI Security Posture Management (AI-SPM) that discovers shadow AI services, maps toxic cloud-to-AI attack paths, and secures training data and model endpoints. | `$2,000/mo` (`$24k/yr` per 100 workloads) | Guided PoC / API risk assessment | `$1B+ ARR ($32B acq. by Google)` |
| **[Palo Alto Networks AI Application Security (Prisma AIRS)](https://www.paloaltonetworks.com/ai-security/prisma-airs)** | End-to-end enterprise AI security platform providing AI posture management, model supply-chain scanning, automated AI red teaming, and real-time runtime protection across AI applications and agents. | `$2,000/mo` (credit-based NGFW/cloud tier) | Cloud marketplace PoC credits | `$100M+ ARR (PANW parent)` |
| **[Protect AI](https://protectai.com)** | Comprehensive MLSecOps and AI application security platform offering model scanning, AI Bill of Materials (AI-BOM), LLM vulnerability assessment, and runtime defense. | `$2,000/mo` (via Prisma AIRS credits) | Open-source tools (ModelScan / LLM Guard) | `$500M–$700M acq. ($400M val.)` |
| **[Robust Intelligence (Cisco)](https://robustintelligence.com)** | Automated AI validation and runtime firewall solution that stress-tests models and applications for security and integrity flaws prior to production deployment. | `$1,500/mo` (Cisco AI Defense est.) | Guided PoC & red-team assessment | `$400M acq. by Cisco` |
| **[Patronus AI](https://patronus.ai)** | Automated AI evaluation and real-time guardrail platform designed to catch hallucinations, copyright risks, and policy violations in enterprise LLM applications. | `$500/mo` (enterprise eval tier) | Guided demo / limited evaluator calls | `$250M–$500M valuation` |
| **[HiddenLayer](https://hiddenlayer.com)** | Machine learning detection and response (MLDR) platform safeguarding AI applications and models against adversarial manipulation, model theft, and supply-chain tampering. | `$1,500/mo` (enterprise MLDR tier) | Guided PoC & attack simulation demo | `~$35M est. ARR ($200M+ val.)` |
| **[Lakera](https://lakera.ai)** | Low-latency AI application firewall protecting LLM-powered apps against prompt injection, jailbreaks, system prompt extraction, and PII leakage. | `$500/mo` (Pro/Ent); `$0/mo` (Community) | Up to 10,000 requests/mo (~8k tokens) | `$100M–$250M val. (acq. Check Point)` |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and governance suite combining model-agnostic runtime guardrails, continuous red-teaming, and regulatory compliance controls. | `$1,000/mo` (enterprise guardrail tier) | Guided staging PoC & live demo | `$180M acq. by F5 ($15M+ est. ARR)` |
| **[Arthur Shield](https://arthur.ai)** | Real-time LLM firewall and observability layer detecting hallucinations, toxic outputs, PII exposure, and prompt attacks in production AI applications. | `$60/mo` (Premium); `$0/mo` (Free) | Up to 4 use cases, unlimited seats, 7-day retention | `~$65.7M raised` |
| **[Aporia](https://aporia.com)** | Real-time AI guardrails and monitoring platform enabling teams to enforce customizable safety, privacy, and compliance policies across generative AI apps. | `$500/mo` (Starter/Scaler est.) | 14-day free trial (Starter plan) | `$100M val. ($50M acq. by Coralogix)` |





## Open-Source GitHub Projects



- **[NVIDIA garak](https://github.com/NVIDIA/garak)**  

  Open-source LLM vulnerability scanner and red-teaming toolkit featuring dozens of probe families to test AI applications for prompt injection, jailbreaks, data leakage, and hallucination.



- **[Microsoft PyRIT](https://github.com)**  

  Python Risk Identification Tool for generative AI enabling security teams to automate multi-turn adversarial red-teaming campaigns and score model vulnerabilities.



- **[Promptfoo](https://github.com/promptfoo/promptfoo)**  

  Open-source CLI and CI/CD evaluation framework for red-teaming prompts, RAG pipelines, and LLM applications against OWASP LLM Top 10 and MITRE ATLAS risks.



- **[Meta Purple Llama (CyberSecEval & Llama Guard)](https://github.com)**  

  Open-source trust and safety suite providing Llama Guard input/output classifiers, Prompt Guard injection detectors, and CyberSecEval benchmarks for AI applications.



- **[Agentic Security](https://github.com/msoedov/agentic_security)**  

  Open-source agentic LLM vulnerability scanner and fuzzing harness for testing endpoints and MCP servers against prompt injection, data exfiltration, and tool misuse.



- **[DeepEval](https://github.com)**  

  Open-source LLM evaluation and red-teaming framework supporting 50+ vulnerability checks—including bias, PII leakage, SQL injection, and MCP risks—inside pytest CI/CD pipelines.



- **[ModelScan (Protect AI)](https://github.com)**  

  Open-source model serialization scanner that inspects PyTorch, TensorFlow, Keras, and Pickle artifacts for arbitrary code execution and supply-chain backdoors before loading.



- **[Fickling](https://github.com)**  

  Trail of Bits' Python pickle decompiler and static analyzer built to detect malicious payloads hidden inside serialized machine learning models.



- **[LLM Guard (Protect AI)](https://github.com)**  

  Modular open-source security toolkit offering pre- and post-inference scanners for prompt injection, PII anonymization, secrets detection, and toxic output filtering.



- **[Vigil LLM](https://github.com)**  

  Open-source security scanner utilizing vector similarity, transformer classifiers, and heuristics to detect prompt injections, jailbreaks, and risky LLM inputs.



- **[Giskard](https://github.com)**  

  Open-source testing and quality assurance framework that automatically scans LLM and ML applications for prompt injection, sensitive data disclosure, hallucinations, and bias.



- **[NVIDIA NeMo Guardrails](https://github.com)**  

  Programmable open-source toolkit for adding topical, safety, and security rails to LLM-powered applications using Colang workflows.



- **[FuzzyAI](https://github.com)**  

  CyberArk's open-source automated LLM fuzzer implementing diverse jailbreak and adversarial mutation techniques to evaluate AI application resilience.



- **[Promptmap2](https://github.com)**  

  Open-source vulnerability scanner that automatically probes custom LLM applications to test system prompt leakage, rule bypasses, and unauthorized actions.



- **[Tencent AI-Infra-Guard](https://github.com)**  

  Full-stack open-source AI red-teaming and infrastructure scanner covering LLM jailbreak evaluation, MCP scanning, and AI deployment misconfigurations.



- **[Uber ADR](https://github.com)**  

  Open-source AI detection and response framework providing observability, security benchmarking, and prompt-injection threat detection for enterprise AI workflows.



### Additional Strong Open-Source Options



- **[Rebuff](https://github.com)** for multi-layered self-hardening prompt injection detection with canary tokens.

- **[BurpGPT](https://github.com)** for integrating LLM-assisted security analysis into web application penetration testing.

- **[EasyJailbreak](https://github.com)** for modular academic and adversarial jailbreak testing across open and closed models.

- **[LLaMator](https://github.com)** for automated red-teaming and security stress-testing of conversational AI endpoints.

- **[OWASP Top 10 for LLM Applications](https://github.com)** for community threat taxonomies, mitigation checklists, and DevSecOps testing guides.



**Frameworks for building custom systems**: Combine **ModelScan** (supply-chain scanning) with **NVIDIA garak** + **Promptfoo** (CI/CD red teaming) and **LLM Guard** or **Llama Guard** (runtime firewall) for full-lifecycle AI application security.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- AI application security tools reduce attack surface but cannot guarantee 100% immunity against novel adversarial exploits or zero-day prompt injections.

- Self-hosted open-source solutions require proper network isolation, secrets management, and continuous monitoring.



---



**Made for AppSec engineers, AI developers, DevSecOps teams, and open-source builders.**  

Let's make AI applications more secure, transparent, and trustworthy.
