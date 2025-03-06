# OpsHero.io Python Code Scan 🚀🔵

**An open-source SAST scanner for Python—helping Team Blue defenders detect vulnerabilities before deployment.**

## 🔍 What It Does:
✅ Scans Python code for security flaws (`bandit`)  
✅ Detects outdated or vulnerable dependencies (`pip-audit`)  
✅ Identifies hardcoded secrets (`detect-secrets`)  
✅ Blocks PRs with high-risk security issues 🚨  
✅ Generates security reports for easy review  

## 📦 How to Use (GitHub Action)

Add this workflow to your repo:

```yaml
name: OpsHero.io Python Code Scan

on:
  pull_request:
    branches:
      - main

jobs:
  security_scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run OpsHero.io Python Code Scan
        uses: opshero/python-code-scan@v1
        with:
          input-dir: "./"
          format: "json"
          fail-on-high: "true"
```

## 📜 License
This project is licensed under the [MIT License](LICENSE).

---

👨‍💻 Built by [OpsHero Technologies LLC](https://opshero.io) | 🔵 Defend with **Team Blue**  
