
EDAMAME Portal - Feature Documentation
======================================

---

<div align="center">

# 🔐 EDAMAME Portal
## Feature Documentation

![EDAMAME](https://img.shields.io/badge/EDAMAME-Portal-blue?style=for-the-badge)
![Features](https://img.shields.io/badge/Features-5-green?style=for-the-badge)

</div>

---

## 📖 Overview

> This wiki documents every major feature of EDAMAME Portal with detailed screenshots
> and comprehensive descriptions.

## 🚀 Quick Navigation

1. [Home](https://github.com/edamametechnologies/edamame_portal/wiki/feature-home)
2. [Plans](https://github.com/edamametechnologies/edamame_portal/wiki/feature-subscribe)
3. [Settings](https://github.com/edamametechnologies/edamame_portal/wiki/feature-settings)
4. [API Keys](https://github.com/edamametechnologies/edamame_portal/wiki/feature-apikeys)
5. [Notifications](https://github.com/edamametechnologies/edamame_portal/wiki/feature-notifications)

## 📚 Workflows

> Step-by-step guides for common tasks.

1. [Register a device](https://github.com/edamametechnologies/edamame_portal/wiki/workflow-register_device)
2. [Create an API key](https://github.com/edamametechnologies/edamame_portal/wiki/workflow-create_api_key)
3. [Choose a subscription plan](https://github.com/edamametechnologies/edamame_portal/wiki/workflow-choose_plan)
4. [Filter device notifications](https://github.com/edamametechnologies/edamame_portal/wiki/workflow-filter_notifications)

---

## 📋 Feature Details

### Home

**Description:** The portal home page lets a user manage their registered devices and review Cloud LLM token usage. A horizontal device selector (All Devices plus one card per device) drives a usage panel that breaks consumption down by category (tokens, threats, policies, network, traffic, identity) with progress bars. Devices can be registered, edited, or deleted via modals, and usage alerts prompt an upgrade as the token quota fills.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_portal/wiki/feature-home)

---

### Plans

**Description:** View and manage your Cloud LLM subscription. Compare token-based plans (Vip, Free, Pro, Max), switch between monthly and yearly billing (yearly saves 20%), and upgrade or downgrade. Choosing a paid plan opens Stripe checkout.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_portal/wiki/feature-subscribe)

---

### Settings

**Description:** Account settings for managing the EDAMAME account password. Provides a change-password form with validation.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_portal/wiki/feature-settings)

---

### API Keys

**Description:** Create and manage API keys for headless environments, CLI tools, and automation (used instead of OAuth when running edamame_posture in CI/CD). Create keys with custom names, copy the full key once at creation, and revoke keys when no longer needed.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_portal/wiki/feature-apikeys)

---

### Notifications

**Description:** Browse the security notifications produced by your devices over the last 24 hours. Filter by device, by criticality (Info, Warning, Critical), and by source type (action report, escalation, vulnerability, divergence). Each card expands to reveal the full message plus the underlying remediation actions (with result status and risk score) and security findings (with severity and reference). Results are paginated with a configurable page size.

**Action:** [📖 View Details](https://github.com/edamametechnologies/edamame_portal/wiki/feature-notifications)

---


---

## ℹ️ About

- **Repository:** [EDAMAME Portal](https://github.com/edamametechnologies/edamame_portal)
- **Documentation:** Auto-generated from feature definitions
- **Last Updated:** 2026-07-13 05:17 UTC

---

<div align="center">

*Made with ❤️ by the EDAMAME Team*

</div>
