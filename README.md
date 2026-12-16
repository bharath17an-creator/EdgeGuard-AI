
# EDGEGUARD AI
### The Autonomous Self-Defending Cybersecurity Platform

**Tagline:** Detect. Defend. Respond. Recover. Evolve.

EdgeGuard AI is an AI-assisted website security platform designed to identify suspicious web activity, explain potential threats, recommend defensive actions, and verify recovery steps.

The project combines a locally developed security monitoring prototype with an Adaption-trained Mixtral LoRA model.

## 1. Problem Statement

Web applications face threats such as SQL injection, suspicious login attempts, and abnormal request patterns. Security teams need tools that can identify suspicious events, explain why they are risky, and support safe defensive decisions.

EdgeGuard AI aims to make this process easier through a multi-agent architecture.

## 2. Architecture — Six Agents

| Agent | Responsibility | Current Status |
|---|---|---|
| Sentinel | Collects and normalizes security events | Implemented |
| Investigator | Analyzes incidents and correlates evidence | Implemented |
| Intelligence | Provides threat assessment and explanations | Rule-based prototype |
| Guardian | Evaluates defensive actions | Simulation only |
| Recovery | Simulates recovery and integrity verification | Simulation only |
| Auditor | Records and reviews security activities | Implemented |

## 3. AI Model Development

An Adaption-trained LoRA adapter was developed using:

- Base model: Mixtral-8x7B-Instruct-v0.1
- Fine-tuning: Supervised Fine-Tuning (SFT)
- Adaptation: LoRA
- Training epochs: 2
- Learning rate: 0.00005
- LoRA rank: 16
- LoRA alpha: 32

The model was trained on a custom synthetic website-security dataset containing 1,000 prompt-completion examples.

The trained model is published on Hugging Face and Kaggle.

**Important:** The trained model is not yet integrated into the live dashboard inference pipeline. The current dashboard Intelligence component uses rule-based analysis.

## 4. Model Evaluation

Adaption AutoScientist evaluation reported:

- Base model win rate: 30
- Adapted model win rate: 70

This indicates an improvement under the platform's evaluation setup. These values are not threat-detection accuracy percentages.

Independent evaluation on real-world security traffic is still required.

## 5. Technology Stack

- Python
- FastAPI
- SQLite
- HTML, CSS and JavaScript
- Mixtral-8x7B LoRA adapter
- Adaption model-training workflow
- Kaggle
- Hugging Face

## 6. Safety and Limitations

EdgeGuard AI is currently a prototype.

- Guardian actions are simulation-only.
- Recovery operations are simulation-only.
- No real firewall or external security system is modified.
- Testing should only be performed on systems owned by the developer or where explicit authorization has been granted.
- Production deployment requires further security testing, independent model evaluation, and integration work.

## 7. Project Resources

### Kaggle

- **Notebook:** https://www.kaggle.com/code/bharathroboticsai/notebookada5414f3b
- **Model:** https://www.kaggle.com/models/bharathroboticsai/edgeguard-web-security-mixtral-17an
- **Dataset:** https://www.kaggle.com/datasets/bharathroboticsai/adaption-web-security-threat-detection

### Hugging Face

- **Dataset:** https://huggingface.co/datasets/quanatarabharath17/adaption-web-security-threat-detection
- **Model:** https://huggingface.co/quanatarabharath17/adaption_web_security_threat_detectio

## 8. Project Goal

Our goal is to develop a safer and more explainable AI-assisted cybersecurity platform that helps detect threats, support defensive decisions, and verify recovery procedures.

---

**Project:** EdgeGuard AI  
**Category:** Adaptive Intelligence | AI | Cybersecurity  
**Status:** Working prototype
