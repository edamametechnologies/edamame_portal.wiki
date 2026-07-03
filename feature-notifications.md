
Notifications
=============




* [🔐 Notifications](#-notifications)
	* [⚙️ Sub-Features](#-sub-features)
		* [1. 🔧 Device Security Notifications](#1--device-security-notifications)
	* [📚 Workflows](#-workflows)
	* [📋 Contents](#-contents)

---

![Feature: notifications](https://img.shields.io/badge/Feature%3A%20notifications-blue)

# 🔐 Notifications


> **Overview**
> Browse the security notifications produced by your devices over the last 24 hours. Filter by device, by criticality (Info, Warning, Critical), and by source type (action report, escalation, vulnerability, divergence). Each card expands to reveal the full message plus the underlying remediation actions (with result status and risk score) and security findings (with severity and reference). Results are paginated with a configurable page size.

## ⚙️ Sub-Features


### 1. 🔧 Device Security Notifications


**Description:**
Lists device security notifications from the last 24 hours with device, criticality, and type filters. Each card summarizes a notification (source, hostname, security score, timestamp) and expands to show its full message, remediation actions with status and risk score, and findings with severity. The list is paginated with a selectable page size (10/20/50).


---

<div align="center">

![Device Security Notifications](https://github.com/edamametechnologies/edamame_portal/wiki/images/05_notifications_main.png)

*Screenshot of Device Security Notifications*

</div>

---

#### 📝 UI Elements & Data


- **Criticality levels**
  - Notifications are classified by criticality (Info, Warning, Critical), which sets the card accent color and can be used to filter the list.

- **Notification types**
  - Notifications come from four sources: action reports and escalations (summarizing remediation actions via auto-resolved, confirmation, escalated and failed counts), vulnerabilities (listing findings with severity and reference), and divergences. The list can be filtered by any of these types.

## 📚 Workflows


- [Filter device notifications](https://github.com/edamametechnologies/edamame_portal/wiki/workflow-filter_notifications)

## 📋 Contents


---
## 🏠 Navigation

- [← Back to Feature Overview](https://github.com/edamametechnologies/edamame_portal/wiki)
- [📖 Full Documentation](https://github.com/edamametechnologies/edamame_portal/wiki)

---
*This page was automatically generated from feature definitions.*
