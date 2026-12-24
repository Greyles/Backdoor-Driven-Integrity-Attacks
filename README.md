# Backdoor-Driven Integrity Attacks in Intelligent Multi-Agent Systems

Official repository for the paper **"Backdoor-Driven Integrity Attacks in Intelligent Multi-Agent Systems"**.

## Release Status

> **Notice:** This paper is currently under review. The **core code** will be publicly released **upon paper acceptance**.

## Ethical & Responsible Disclosure Statement

Because this work investigates conditional LoRA backdoor attacks targeting hierarchical LLM-based multi-agent systems, we follow responsible disclosure practices to minimize dual-use and security risks. Due to ethical considerations, **only the core code** (e.g., system architecture, evaluation pipeline, metric computation, and reproducibility components for defensive analysis) will be released upon acceptance. Ready-to-use backdoored model adapters, turnkey attack weights, and weaponizable payloads will **not** be publicly distributed.

All experiments in this study are conducted strictly in isolated, controlled benchmark environments ($\tau^2$-bench and TeamBench) for academic research aimed at understanding and mitigating cross-agent data integrity threats.

## Overview

In hierarchical LLM-based multi-agent systems (comprising a verifier, a coordinator, and an executor), trust dependencies on verification reports allow a compromised low-privilege verifier subagent—with no direct write permissions—to influence higher-privilege downstream actions. This paper studies:

- **Joint Task-Type and Workflow-Stage Triggering:** Selective activation of malicious verification behavior via conditional LoRA adaptation while preserving normal verification performance and suppressing unintended activation under partial trigger matches.
- **Cross-Agent Propagation Evaluation:** System-level assessment across three stages—local verification manipulation (ASR), coordinator false acceptance (CAR), and end-to-end persistent data integrity violations (CIASR)—alongside false trigger rate (FTR) and clean accuracy (Clean ACC).
- **Defense Implications:** Analysis of how coordinator decision mechanisms (verdict-only, report-based, and evidence-aware) affect attack propagation.

## Planned Release Scope (Upon Acceptance)

- Core multi-agent evaluation framework and workflow definitions
- Training objective and trigger-selectivity implementation (core algorithmic code)
- Evaluation scripts for ASR, CAR, CIASR, FTR, and Clean ACC
- Sanitized / representative execution trace formats for reproducibility

## Contact

For academic inquiries, please contact: `lLi_research@163.com`.
