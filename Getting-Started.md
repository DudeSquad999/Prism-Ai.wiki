# `Getting-Started.md`

```markdown
# 🚀 Getting Started

This guide walks you through setting up Prism-Ai, configuring your python workspace, and running your first multi-rule neurosymbolic verification script.

---

## 📋 Prerequisites & Compatibility

* **Python Version**: `3.10` or higher
* **Supported OS**: Ubuntu/Debian, macOS (Intel/Apple Silicon), Windows 10/11 (WSL2 recommended)
* **Dependencies**: No external database engines required (fully self-contained)

---

## ⚙️ Step 1: Installation Methods

### Method A: Virtual Environment (Standard Setup)

```bash
# Clone repository
git clone [https://github.com/DudeSquad999/Prism-Ai.git](https://github.com/DudeSquad999/Prism-Ai.git)
cd Prism-Ai

# Instantiate virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows PowerShell: .\venv\Scripts\Activate.ps1

# Upgrade pip and install package
pip install --upgrade pip
pip install -r requirements.txt