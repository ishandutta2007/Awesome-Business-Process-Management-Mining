# Awesome-Business-Process-Management-Mining

## Top Business Process Management (BPM) & Process Mining Ecosystem

![Awesome Business Process Management & Mining Banner](assets/banner.svg)

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![Awesome](https://awesome.re/badge.svg)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Business-Process-Management-Mining?style=social)](https://github.com/ishandutta2007/Awesome-Business-Process-Management-Mining/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Business-Process-Management-Mining?style=social)](https://github.com/ishandutta2007/Awesome-Business-Process-Management-Mining/network/members)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

</div>



---



# 🚀 Awesome Business Process Management & Mining



> 🌟 A curated directory of leading enterprise Process Mining & Process Intelligence platforms, low-code BPM workflow suites, open-source BPMN 2.0 / DMN execution engines, Python/Java process mining libraries (`PM4Py`, `ProM`, `Apromore`), and visual BPMN modelers for **Process Discovery & Conformance Checking**, **Workflow Orchestration**, and **AI-Driven Operational Automation**.



---



## 📌 Overview



As enterprises combine empirical event-log discovery (**Process Mining & Task Mining**) with executable workflow orchestration (**BPMN 2.0 / DMN / CMMN**), **Business Process Management (BPM) & Process Mining** reveals hidden bottlenecks across ERP/CRM event logs and automates end-to-end order-to-cash, procure-to-pay, and customer onboarding processes.



This repository tracks the end-to-end BPM and process mining stack:

- ☁️ **SaaS / Hosted Platforms**: Enterprise Process Mining & Process Intelligence leaders (**Celonis**, **SAP Signavio**, **IBM Process Mining**, **UiPath Process Mining**) and low-code BPM & workflow automation suites (**Pega Platform**, **Appian**, **Nintex Process Platform / Promapp**, **Pipefy**, **Kissflow**, **ProcessMaker**).

- 🛠️ **Open-Source GitHub Projects**: Cloud-native BPMN 2.0 & DMN workflow engines (**Camunda / Zeebe**, **Flowable**, **Activiti**, **jBPM**, **Kogito**, **SpiffWorkflow**, **Imixs-Workflow**, **Bonita**), open-source process mining suites & Python libraries (**PM4Py**, **ProM**, **Apromore**, **bupaR**), and web BPMN/DMN visual modelers (**bpmn.io / bpmn-js**, **ELK**).

- 📑 **Process & Event-Log Standards**: Open specifications (`BPMN 2.0`, `DMN 1.3`, `CMMN 1.1`, `XES — IEEE 1849`, `OCEL 2.0 — Object-Centric Event Logs`) enabling vendor-neutral process modeling, conformance checking, and multi-object process discovery.



---



## 📑 Table of Contents



- [💡 What is BPM & Process Mining?](#-what-is-bpm--process-mining)

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)

- [📈 Star History](#-star-history)

- [💖 Support](#-support)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚖️ Disclaimer](#️-disclaimer)



---



## 💡 What is BPM & Process Mining?



| Discipline / Layer | Core Standards & Models | Primary Focus |

|:---|:---|:---|

| **Process & Task Mining** | `XES`, `OCEL 2.0`, ERP/CRM Event Logs | 🔍 Reconstructing "as-is" process graphs from real IT system timestamps (`SAP`, `Salesforce`, `ServiceNow`) to detect rework loops, bottlenecks, and SLA breaches. |

| **BPM & Workflow Automation** | `BPMN 2.0`, `DMN` Decision Tables, Case Mgmt | ⚙️ Designing, orchestrating, and automating human + system + AI agent workflows with approval routing, SLAs, and audit trails (`Camunda`, `Appian`, `Pega`). |

| **Open-Source Process Mining & Engines** | `PM4Py`, `bpmn-js`, `Flowable`, `SpiffWorkflow` | 🛠️ Running self-hosted BPMN execution engines and Python/R process discovery algorithms (`Alpha Miner`, `Inductive Miner`, conformance checking) with full source control. |



---



## 📊 Sector Overview & Market Dynamics



> The combined global Business Process Management (BPM) and Process Mining software market exceeds **$20 billion** annually and is rapidly converging around **AI Agent Orchestration** and **Object-Centric Process Mining (OCPM)**. The sector is **moderately concentrated** in enterprise process intelligence—led by **Celonis** ($13B valuation), **SAP Signavio**, **IBM Process Mining**, and **UiPath**—while remaining **moderately fragmented** across low-code BPM suites (**Pega Platform**, **Appian**, **Nintex**, **Pipefy**, **Kissflow**, **ProcessMaker**) and open-source BPMN/workflow engines (**Kestra**, **Temporal**, **Camunda**, **Flowable**, **bpmn-js**, **PM4Py**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial SaaS platforms for Process Mining, Process Intelligence, and Business Process Management (BPM). Companies are **sorted by size (market cap/valuation/revenue, descending)**:



| Product | Company Size (Market Cap / Valuation / Revenue) | Focus & Core Features | Modeling & Mining Capabilities | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[SAP Signavio](https://signavio.com)** | **~$280B+ Parent Market Cap** (NYSE: SAP; €34B+ SAP annual revenue) | 🔵 Enterprise Process Transformation Suite uniting **Process Intelligence** (process mining), **Process Manager** (BPMN 2.0 modeling), Process Governance, and Journey Modeler. | Native SAP S/4HANA & ERP connectors, BPMN 2.0, DMN, conformance checking & simulation | Starts **~$50/user/month** (Essentials; Professional ~$140/user/mo, Premium ~$280+/user/mo + event-log capacity) | **30-day free trial** of SAP Signavio Process Transformation Suite (full suite evaluation) |

| **[IBM Process Mining](https://ibm.com)** | **~$200B+ Market Cap** (NYSE: IBM; $62B+ annual revenue) | 🔷 Enterprise process mining and digital twin of an organization (DTO) platform combining event-log discovery, task mining, and **IBM Cloud Pak for Business Automation**. | Automated process discovery, BPMN export, multi-level process mining & ROI simulation | Starts **$4,250/month** on IBM Cloud SaaS (20 GB storage, 3 business + 1 analyst user; Cloud Pak from ~$2,885/mo) | **30-day free trial** on IBM Cloud (up to 1 GB event-log data, task mining excluded) |

| **[Celonis](https://celonis.com)** | **$13B Valuation** ($1.4B+ raised, Series D unicorn; market leader) | 🌟 The pioneer and market leader in **Process Mining & Process Intelligence** featuring the **Process Intelligence Graph**, Object-Centric Process Mining (OCPM), and AI Action Flows. | 100+ ERP/CRM connectors (`SAP`, `Oracle`, `Salesforce`, `ServiceNow`), PQL & AI agents | **Custom enterprise pricing** (Typically **$50,000–$250,000+/year** based on processes & data volume) | **Permanent Free Academic / Developer Plan** (**Celonis Academic** & **Celonis Free Plan** for learning/POCs) |

| **[UiPath Process Mining](https://uipath.com)** | **~$7B+ Market Cap** (NYSE: PATH; $1.4B+ annual revenue) | 🤖 End-to-end **Process Mining & Task Mining** integrated directly into the UiPath Agentic Automation platform to discover, quantify, and trigger RPA/AI automations. | ERP/CRM log connectors + desktop Task Mining + automated UiPath workflow generation | Automation Cloud Basic starts **$25/month** (Process Mining requires Standard/Enterprise + Platform Units at 1 PU per 625 rows) | **Free Community Edition** (individual developers, single-tenant, forum support; Process Mining via enterprise trial) |

| **[Pega Platform](https://pega.com)** | **~$6B+ Market Cap** (NASDAQ: PEGA; $1.5B+ annual revenue) | 🏛️ Enterprise low-code BPM, dynamic case management, and **Pega Process AI** decisioning suite built for complex banking, insurance, healthcare, and telecom workflows. | Situational Layer Cake architecture, dynamic case management, real-time AI decisioning | **Custom enterprise pricing** (Starts **~$35–$90+/user/month** for basic cases; enterprise tier custom) | **Free Community Edition** (**Pega Platform Community Edition** sandbox for developers) |

| **[Appian](https://appian.com)** | **~$2.5B+ Market Cap** (NASDAQ: APPN; $600M+ annual revenue) | ⚡ Low-code enterprise process automation platform unifying **Appian Process Mining**, BPMN workflow orchestration, RPA, Data Fabric, and generative AI skills. | Integrated Process Mining, Data Fabric virtualization, BPMN 2.0 & case management | **Custom enterprise pricing** (Standard per-user licensing starting **~$75/user/month**; enterprise custom) | **Free Community Edition** (**Appian Community Edition** persistent developer workspace) |

| **[Nintex (Process Platform & Promapp)](https://nintex.com)** | **~$2B+ Valuation** (PE-backed by TPG; global process management leader) | 🧭 End-to-end process intelligence and workflow automation combining **Nintex Process Manager (Promapp)** visual process mapping with low-code workflows and e-sign. | Collaborative process mapping, BPMN export, SharePoint/Salesforce/M365 workflow automation | **Custom / Tiered pricing** (Process Manager starts **~$850–$1,000+/month**; Automation from **~$25K/yr**) | **14-day free trial** with full access to Process Manager (Promapp) and workflow designer |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

| Repository | Category | Description | License |
|:---|:---|:---|:---|
| **[Kestra](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers) | Workflow Orchestration | ⚡ Event-driven, declarative YAML workflow and data orchestration platform with a built-in low-code UI and 500+ plugins. | Apache-2.0 |
| **[Temporal](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers) | Durable Execution | 🔄 Open-source durable execution platform for fault-tolerant, long-running workflows and microservices orchestration. | MIT |
| **[Activiti](https://github.com/Activiti/Activiti)** [![GitHub_Stars](https://img.shields.io/github/stars/Activiti/Activiti?style=social&color=white)](https://github.com/Activiti/Activiti/stargazers) | BPMN 2.0 Engine | ⚙️ Light-weight, cloud-native Java BPMN 2.0 workflow and Business Process Management engine. | Apache-2.0 |
| **[bpmn-js](https://github.com/bpmn-io/bpmn-js)** [![GitHub_Stars](https://img.shields.io/github/stars/bpmn-io/bpmn-js?style=social&color=white)](https://github.com/bpmn-io/bpmn-js/stargazers) | BPMN Modeler | 🎨 Web-based BPMN 2.0 rendering toolkit and visual process modeler for embedding diagrams in any browser app. | bpmn.io |
| **[Flowable](https://github.com/flowable/flowable-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/flowable/flowable-engine?style=social&color=white)](https://github.com/flowable/flowable-engine/stargazers) | BPMN / CMMN / DMN | 🧩 Compact, high-performance Java business process engine supporting BPMN 2.0, CMMN 1.1, and DMN 1.3. | Apache-2.0 |
| **[Camunda](https://github.com/camunda/camunda)** [![GitHub_Stars](https://img.shields.io/github/stars/camunda/camunda?style=social&color=white)](https://github.com/camunda/camunda/stargazers) | Process Orchestration | 🚀 Distributed, cloud-native BPMN 2.0 & DMN process orchestration platform powered by the Zeebe workflow engine. | Camunda / Apache-2.0 |
| **[SpiffWorkflow](https://github.com/sartography/SpiffWorkflow)** [![GitHub_Stars](https://img.shields.io/github/stars/sartography/SpiffWorkflow?style=social&color=white)](https://github.com/sartography/SpiffWorkflow/stargazers) | Python BPMN Engine | 🐍 Pure-Python workflow engine implementing BPMN 2.0 and DMN for executable business processes. | LGPL-2.1 |
| **[jBPM](https://github.com/kiegroup/jbpm)** [![GitHub_Stars](https://img.shields.io/github/stars/kiegroup/jbpm?style=social&color=white)](https://github.com/kiegroup/jbpm/stargazers) | BPM Suite | 🏛️ Flexible Java Business Process Management suite integrating BPMN 2.0, Drools rules, and case management. | Apache-2.0 |
| **[PM4Py](https://github.com/pm4py/pm4py-core)** [![GitHub_Stars](https://img.shields.io/github/stars/pm4py/pm4py-core?style=social&color=white)](https://github.com/pm4py/pm4py-core/stargazers) | Process Mining (Python) | 🔍 Leading Python library for process discovery (`Alpha`, `Inductive Miner`), conformance checking, and OCEL 2.0 analytics. | GPL-3.0 |
| **[Imixs-Workflow](https://github.com/imixs/imixs-workflow)** [![GitHub_Stars](https://img.shields.io/github/stars/imixs/imixs-workflow?style=social&color=white)](https://github.com/imixs/imixs-workflow/stargazers) | Human-Centric BPM | 📋 Open-source Java/Jakarta EE BPMN 2.0 workflow engine specialized in human-centric enterprise workflows. | GPL-2.0 |
| **[Bonita Engine](https://github.com/bonitasoft/bonita-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/bonitasoft/bonita-engine?style=social&color=white)](https://github.com/bonitasoft/bonita-engine/stargazers) | BPM & Low-Code | 🛠️ Extensible open-source BPM and workflow automation engine powering Bonita Studio and enterprise apps. | GPL-2.0 |
| **[Apromore Core](https://github.com/apromore/ApromoreCore)** [![GitHub_Stars](https://img.shields.io/github/stars/apromore/ApromoreCore?style=social&color=white)](https://github.com/apromore/ApromoreCore/stargazers) | Process Mining Suite | 📊 Open-source process mining platform for process discovery, conformance checking, and predictive monitoring. | LGPL-3.0 |
| **[bupaR](https://github.com/bupaverse/bupaR)** [![GitHub_Stars](https://img.shields.io/github/stars/bupaverse/bupaR?style=social&color=white)](https://github.com/bupaverse/bupaR/stargazers) | Process Mining (R) | 📈 Open-source R ecosystem for business process analysis, event-log manipulation, and process visualization. | MIT |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Business-Process-Management-Mining&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Business-Process-Management-Mining&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Business Process Management & Mining**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute your favorite BPM & Process Mining tools
- 📢 **Share** it with your team, colleagues, and the process mining community
- ☕ **Buy me a coffee** on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a Pull Request with new SaaS platforms, open-source BPMN/DMN engines, or process mining libraries.

---

## ⚖️ Disclaimer

Pricing, market caps, valuations, and free-tier limits are compiled from publicly available sources and may change over time. Always verify current terms directly with the respective vendor.
