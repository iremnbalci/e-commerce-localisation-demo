# E-Commerce App Localization Demo (EN ➔ TR)

## 📌 Project Overview
This repository demonstrates an end-to-end software localization workflow for an e-commerce mobile application. It showcases source file preparation, TMS configuration, placeholder variable protection, and target file export verification.

## 🛠️ Tech & Tooling Stack
* **Source & Target Formats:** JSON (`shop_en.json`, `shop_tr.json`)
* **TMS (Translation Management System):** Crowdin
* **Editor & Syntax Control:** Visual Studio Code
* **Version Control:** Git & GitHub

## 🔑 Key Engineering Considerations
1. **Placeholder Preservation:** Ensured critical runtime variables like `{code}` and `${amount}` were protected during translation to prevent software execution errors.
2. **TMS Workflow & QA:** Configured custom export filters and approval logic within Crowdin to validate target string builds before integration.
3. **Syntax Integrity:** Maintained valid JSON key-value formatting across source and target assets.

## 📁 Repository Structure
* `shop_en.json` — Source English strings
* `shop_tr.json` — Localized & validated Turkish strings
