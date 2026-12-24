<div align="center">

# Matt Grofsky, D.Eng., CISSP

**AI Safety & Security Strategist**

CISO, Sharpen Technologies<br>
Runs and manages R&D and IT across Sharpen, Plum Voice, Webtext, and Ytel<br>
Professorial Lecturer & Doctoral Advisor, The George Washington University

<a href="https://mgrofsky.github.io/"><img src="https://readme-typing-svg.demolab.com?font=Figtree&weight=600&size=22&duration=3200&pause=900&color=F2B705&center=true&vCenter=true&width=620&lines=Democratizing+Cybersecurity;Advancing+the+Mission+Through+Security;AI-Assisted+Security+Automation;Threat+Modeling+with+Generative+AI;Autonomous+Security%2C+With+Guardrails;AI-Driven+Incident+Investigation;Machine+Learning+for+Alert+Triage;Scaling+Security+Pipelines;Real-Time+Security+Metrics;PCI+DSS%2C+HIPAA+%26+SOC+2+Compliance;Secure+API+%26+MCP+Platforms;Google+Cloud+%26+AWS+Security;Secure+by+Design" alt="Rotating headline: Democratizing Cybersecurity. Advancing the Mission Through Security. AI-Assisted Security Automation. Threat Modeling with Generative AI. Autonomous Security, With Guardrails. AI-Driven Incident Investigation. Machine Learning for Alert Triage. Scaling Security Pipelines. Real-Time Security Metrics. PCI DSS, HIPAA and SOC 2 Compliance. Secure API and MCP Platforms. Google Cloud and AWS Security. Secure by Design."></a>

<a href="https://mgrofsky.github.io/"><img width="18" height="18" src="icons/portfolio.svg" alt=""> Portfolio</a>&nbsp;&nbsp;&nbsp;
<a href="https://www.linkedin.com/in/mattgrofsky"><img width="18" height="18" src="icons/linkedin.svg" alt=""> LinkedIn</a>&nbsp;&nbsp;&nbsp;
<a href="https://scholar.google.com/citations?user=SQpoICUAAAAJ"><img width="18" height="18" src="icons/google-scholar.svg" alt=""> Google Scholar</a>&nbsp;&nbsp;&nbsp;
<a href="https://orcid.org/0009-0004-7540-391X"><img width="18" height="18" src="icons/orcid.svg" alt=""> ORCID</a>&nbsp;&nbsp;&nbsp;
<a href="https://medium.com/@mgrofsky"><img width="18" height="18" src="icons/medium.svg" alt=""> Medium</a>

</div>

<img src="icons/divider-gold.svg" width="100%" alt="">

## About

Technology and security leader with an operator’s mindset and an architect’s curiosity, comfortable moving from executive strategy into system design, threat modeling, AI security, and technical validation.

Applies machine learning, generative AI, and agentic workflows to engineering and security problems. Work includes bespoke internal tools, customer-facing developer platforms, and applied research, with an emphasis on reducing operational toil, making security capabilities more accessible, and defining clear boundaries for AI-assisted and autonomous workflows.

Chief Information Security Officer at Sharpen Technologies. Runs and manages R&D and IT across Sharpen, Plum Voice, Webtext, and Ytel, with responsibility for engineering, CloudOps, and product management. Also serves as Professorial Lecturer & Doctoral Advisor in Cybersecurity Analytics at The George Washington University.

Previously spent 15 years as CTO at Ytel, responsible for the entire technology organization, including software engineering, platform architecture, infrastructure, operations, and security.

Early work at NQL in 2001 involved intelligent agents and content aggregation.

<img src="icons/divider-magenta.svg" width="100%" alt="">

## Selected Work

| Project | What it is |
| --- | --- |
| **AegisShield** | Public AI threat modeling and workflow testing, developed from doctoral research. Specialist-agent review, ATT&CK/ATLAS mapping, four model providers, NeMo safeguards, and garak scans. Published safeguard results use a simulated model. [Code on GitHub](https://github.com/mgrofsky/AegisShield) · [Read the praxis](https://www.proquest.com/docview/3233915741) |
| **AegisShield for Healthcare** (private) | Healthcare-focused security assessment with organization-specific context, assessment history, and traceable evidence. [Project overview](https://mgrofsky.github.io/#aegisshield-healthcare) |
| **Boundary Lab** | **Redline** checks chatbot answers against rules. **Dye** traces tool-call values back to source text. **Latch** checks permissions, approvals, and limits before calls run. [Redline](https://github.com/mgrofsky/boundary-lab/tree/main/redline) · [Dye](https://github.com/mgrofsky/boundary-lab/tree/main/tools/dye) · [Latch](https://github.com/mgrofsky/boundary-lab/tree/main/tools/latch) |
| **Momus** | Self-hosted vulnerability scanning with established open-source tools, risk prioritization, finding history, and an optional AI analyst. Proposed annotations require human review. [Code on GitHub](https://github.com/mgrofsky/momus) · [Scan → findings → review](https://mgrofsky.github.io/#momus) |
| **Winnie the Agent** | Multi-protocol deception sensor extending Cisco Talos's DECEIVE SSH honeypot. Captures suspicious activity, matches known tools and behavior patterns, and adds OSINT context for investigation, with human-approved response workflows. Each triage record pairs the sensor’s [MITRE Engage](https://github.com/mgrofsky/winnie-the-agent/blob/main/docs/engage.md) activities with the visitor’s ATT&CK techniques. [Code on GitHub](https://github.com/mgrofsky/winnie-the-agent) · [Session → triage record → operator decision](https://mgrofsky.github.io/#winnie-the-agent-details) · [Detection rules & sources](https://github.com/mgrofsky/winnie-the-agent/tree/main/detections) |
| **Large-Scale APIs & MCP** | An omnichannel communications developer platform with a secure MCP layer: 15 curated tools and discovery across 216 REST endpoints. [API documentation](https://api-docs.ytel.com/) |
| **Pentest Arsenal** (private) | Autonomous red-team and blue-team operations inside hard guardrails: target validation, allowlists, phase budgets, audit records, and regression tests. |
| **Cloud Detection & AI-Assisted Investigation** | Custom cloud and identity log pipelines, Wazuh detection, person-specific network baselines, and Claude on Bedrock for analyst-guided investigation. [Project overview](https://mgrofsky.github.io/#alert-triage) |
| **Incident Investigator** (private) | An AI investigation workspace that hunts service outages and security incidents across live sources, then turns closed cases into ranked precedents. |
| **PCI, HIPAA & SOC 2 Mock Auditor** (private) | A read-only AI assessor that audits live cloud, infrastructure as code, and application repos against PCI DSS, HIPAA, and SOC 2, separating documented policy from operating evidence. |

**Live scan example, December 1, 2026:** An authorized Momus scan triggered Winnie's cross-service chain and single-probe rules without a Momus-specific signature. Review confirmed the traffic came from the scanner; nothing was blocked.

<img src="icons/divider-gold.svg" width="100%" alt="">

## Recent Research & Writing

- **2025** · [AegisShield: Democratizing Cyber Threat Modeling with Generative AI](https://www.proquest.com/docview/3233915741) · Doctoral praxis, The George Washington University
- **2025** · [Freshness and the Limits of Heuristic Trend Detection in Temporal RAG](https://arxiv.org/abs/2509.19376) · Preprint, arXiv · [Code on GitHub](https://github.com/mgrofsky/rag-time)
- **2023** · [Decoding Security: Leveraging Generative AI to Transform SAST Results into Actionable Insights](https://infosecwriteups.com/decoding-security-leveraging-generative-ai-to-transform-sast-results-into-actionable-insights-d3669efa4858) · InfoSec Write-ups
- **2023** · [Just-in-Time Access in Google Cloud: Enhancing Security with Real-Time Alerts](https://infosecwriteups.com/just-in-time-access-in-google-cloud-enhancing-security-with-real-time-alerts-935de53cb8d3) · InfoSec Write-ups
- **2020** · [Analyze Your Call Recordings with Google AI](https://medium.com/swlh/analyze-your-call-recordings-with-google-ai-6e15ddcdac1d) · The Startup

More on [Google Scholar](https://scholar.google.com/citations?user=SQpoICUAAAAJ) and [Medium](https://medium.com/@mgrofsky).

<img src="icons/divider-magenta.svg" width="100%" alt="">

## Threat Intelligence Boards

Five public dashboards I curate and use in my own security work:
[Cyber Threat News](https://start.me/p/aNr8d0/cyber-threat-news) ·
[Vendor Intelligence](https://start.me/p/ARqK5R/cyber-threat-vendor-news) ·
[Government Sources](https://start.me/p/bprrP8/cyber-threat-government) ·
[Research Tools](https://start.me/p/n7OBjD/cyber-threat-research-tools) ·
[AI/ML Threat Intelligence](https://start.me/p/kv9qQE/ai-ml-threat-intelligence)

<img src="icons/divider-gold.svg" width="100%" alt="">

## Credentials & Community

D.Eng. in Cybersecurity Analytics and M.Eng. in Cybersecurity Policy and Compliance from The George Washington University. CISSP. Co-inventor of U.S. Patent 7,831,028. Member of InfraGard, CR-ISAC, IEEE Computer Society, and ACM.

<br>

<img src="icons/divider-magenta.svg" width="100%" alt="">

<div align="center">

**Democratizing Cybersecurity**

<sub>SECURE&nbsp;BY&nbsp;DESIGN</sub>

</div>
