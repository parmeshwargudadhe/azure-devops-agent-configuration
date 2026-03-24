# Azure DevOps Self-Hosted Agent Setup (Windows)

This guide documents the steps to configure a self-hosted Azure DevOps agent as a Windows service.

---

## 📦 Prerequisites

* Windows machine (VM or physical)
* Azure DevOps organization access
* Personal Access Token (PAT) with:

  * Agent Pools (Read & manage)

---

## 📁 Step 1: Download Agent

1. Go to:

   * Azure DevOps → Project Settings → Agent Pools
2. Select your pool or create one
3. Click **New agent**
4. Download the Windows agent zip
5. Extract to a folder, e.g.:

   ```bash
   C:\agent-your-org-uk-machine
   ```

---

## ⚙️ Step 2: Configure Agent

Open **PowerShell as Administrator**:

```powershell
cd C:\agent-your-org-uk-machine
.\config.cmd
```

### Provide Inputs:

| Prompt      | Value                                     |
| ----------- | ----------------------------------------- |
| Server URL  | `https://dev.azure.com/your-org` |
| Auth Type   | Press Enter (PAT)                         |
| PAT         | `<your PAT>`                              |
| Agent Pool  | `automate-monthly-telemetry-pool`         |
| Agent Name  | `agent-your-org-uk-machine`      |
| Work Folder | Press Enter (`_work`)                     |

---

## 🔄 Step 3: Configure as Service

| Prompt                        | Selection                                    |
| ----------------------------- | -------------------------------------------- |
| Run agent as service?         | `Y`                                          |
| SERVICE_SID_TYPE_UNRESTRICTED | `N`                                          |
| User account                  | Press Enter (`NT AUTHORITY\NETWORK SERVICE`) |

---

## ▶️ Step 4: Service Startup

| Prompt                      | Selection |
| --------------------------- | --------- |
| Prevent service auto start? | `N`       |

👉 This ensures:

* Agent runs in background
* Starts automatically with Windows

---

## ✅ Expected Output

* Agent registered successfully
* Service installed and started:

  ```
  Service vstsagent.<org>.<pool>.<agent> started successfully
  ```

---

## 🔍 Verification

1. Go to:

   * Azure DevOps → Agent Pools → Your Pool
2. Confirm:

   * Agent status = **Online**

---

## 🛠 Useful Commands

Run inside agent folder:

```powershell
# Start service
.\svc start

# Stop service
.\svc stop

# Uninstall service
.\svc uninstall

# Remove configuration
.\config.cmd remove
```

---

## ⚠️ Notes / Best Practices

* Always run setup in **Administrator mode**
* Use **NETWORK SERVICE** unless special permissions are needed
* Use custom account only if:

  * Accessing network shares
  * Using domain resources
* Keep PAT secure and rotate periodically

---

## 🧾 Summary

* Install agent → `config.cmd`
* Choose service mode → `Y`
* Keep defaults for most prompts
* Agent runs in background as Windows service

---

## 👤 Example Agent Details

* Organization: `your-org`
* Pool: `automate-monthly-telemetry-pool`
* Agent Name: `agent-your-org-uk-machine`
* Service Account: `NT AUTHORITY\NETWORK SERVICE`

---
