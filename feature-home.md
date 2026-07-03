
Home
====




* [🔐 Home](#-home)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Device Overview & Cloud LLM Usage](#1--device-overview--cloud-llm-usage)
	* [📚 Workflows](#-workflows)
	* [📋 Contents](#-contents)

---

![Feature: home](https://img.shields.io/badge/Feature%3A%20home-blue)

# 🔐 Home


> **Overview**
> The portal home page lets a user manage their registered devices and review Cloud LLM token usage. A horizontal device selector (All Devices plus one card per device) drives a usage panel that breaks consumption down by category (tokens, threats, policies, network, traffic, identity) with progress bars. Devices can be registered, edited, or deleted via modals, and usage alerts prompt an upgrade as the token quota fills.

## ⚙️ Sub-Features


### 1. 🔧 Device Overview & Cloud LLM Usage


**Description:**
Select a device (or All Devices) to view its Cloud LLM usage. The primary card shows total token consumption with a quota progress bar (green/orange/red), and a breakdown card ranks the top categories by share. Register a new device, edit its name and type, or delete it through dedicated modals. When no usage exists yet, a prompt invites the user to start using the AI Assistant in EDAMAME Security.


---

<div align="center">

![Device Overview & Cloud LLM Usage](https://github.com/edamametechnologies/edamame_portal/wiki/images/01_home_main.png)

*Screenshot of Device Overview & Cloud LLM Usage*

</div>

---

#### 📝 UI Elements & Data


- **Cloud LLM Usage Metrics**
  - Token consumption is reported overall (AllToken) and per category: Threats, Policies, Network, Traffic, and Identity. Values display as token counts with progress bars relative to the plan limit.

## 📚 Workflows


- [Register a device](https://github.com/edamametechnologies/edamame_portal/wiki/workflow-register_device)

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_portal/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_portal/wiki)

---
*This page was automatically generated from feature definitions.*
