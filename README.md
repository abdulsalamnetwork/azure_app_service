# ☁️ Azure App Service Web App Deployment

> **3MTT Cloud Computing Learning Program** | Azure PaaS Deployment Assignment

---

## 📌 Live Application URL

🔗 **[https://your-app-name.azurewebsites.net](https://your-app-name.azurewebsites.net)**

> ⚠️ Replace the URL above with your actual deployed application URL from the Azure Portal.

---

## 📖 Project Overview

This project demonstrates modern cloud-native application delivery using **Platform as a Service (PaaS)** on Microsoft Azure. Rather than managing servers or virtual machines (IaaS), the application is hosted on **Azure App Service** — a fully managed platform that handles infrastructure, patching, and scaling automatically.

The focus is on hands-on experience with hosting, configuring, and scaling a web application while applying core **DevOps principles**: automation, continuous deployment, and operational efficiency.

---

## 🎯 Project Goals

| Goal | Description |
|------|-------------|
| **PaaS vs IaaS** | Understand how PaaS reduces operational overhead compared to managing raw VMs |
| **Hosting Configuration** | Create and configure App Service Plans and runtime stacks |
| **Deployment Strategies** | Implement manual uploads or Git-based CI/CD integration |
| **App Configuration** | Manage environment variables and settings without code changes |
| **Cloud Operations** | Gain exposure to scaling, monitoring, and security in Azure |

---

## ✅ Tasks Completed

### 1. 🏗️ Create an App Service Plan
- Defined compute resources (CPU, memory) and selected a pricing tier
- **Pricing Tier:** `[e.g., Free F1 / Basic B1 / Standard S1]`
- **Region:** `[e.g., East US / West Europe]`

### 2. 🚀 Provision an Azure App Service
- Created the web app resource in the Azure Portal
- **Runtime Stack:** `[e.g., Node.js 20 LTS / Python 3.11 / .NET 8]`
- **Operating System:** `[e.g., Linux / Windows]`

### 3. 📦 Deploy the Web Application
- Transferred application code to Azure using the chosen deployment method
- **Deployment Method:** `[e.g., ZIP Deploy / GitHub Actions / Local Git / VS Code Extension]`

### 4. ⚙️ Configure Environment Settings
- Set up environment variables and application settings via the Azure Portal **Configuration** blade
- Managed all sensitive configs without hardcoding into source files

### 5. 🔄 Enable Continuous Deployment *(Optional)*
- Connected a GitHub repository to enable automatic redeployments on code push
- **Repository:** `[https://github.com/your-username/your-repo]`

### 6. 🌐 Verify Accessibility
- Confirmed the app is reachable over **HTTPS** via its public `.azurewebsites.net` URL
- Verified all routes/endpoints respond correctly

### 7. 📊 Review Monitoring and Scaling
- Explored **Metrics** in the Azure Portal (CPU %, memory, request count)
- Reviewed **Log stream** for real-time application logs
- Examined horizontal (scale out) and vertical (scale up) scaling options

### 8. 🔵 Explore Advanced Features
- Reviewed **Deployment Slots** (e.g., staging slot) for zero-downtime releases
- Explored how traffic can be swapped between staging and production slots

---

## 📸 Screenshots

| Screenshot | Description |
|------------|-------------|
| ![App Service Overview](screenshots/app-service-overview.png) | Azure Portal — App Service **Overview** page |
| ![Configuration Blade](screenshots/configuration-blade.png) | Azure Portal — App Service **Configuration** blade |

> 📁 All screenshots are stored in the `/screenshots` folder of this repository.

---

## 🗂️ Repository Structure

```
azure-app-service-deployment/
├── app/                        # Web application source code
│   ├── index.js / app.py       # Main application entry point
│   ├── package.json / requirements.txt
│   └── ...
├── screenshots/
│   ├── app-service-overview.png
│   └── configuration-blade.png
├── summary.md                  # Deployment summary documentation
└── README.md                   # This file
```

---

## 📝 Deployment Summary

> See [`summary.md`](./summary.md) for the full write-up. Key highlights:

- **Runtime Stack:** `[e.g., Node.js 20 LTS]` — chosen for its lightweight footprint and suitability for the sample app
- **Pricing Tier:** `[e.g., Free F1]` — sufficient for learning/demo purposes with no production traffic
- **Deployment Method:** `[e.g., GitHub Actions CI/CD]` — automated pipeline triggered on push to the `main` branch

---

## 🔐 Key Concepts Demonstrated

- **PaaS over IaaS:** No OS-level management; Azure handles patching, availability, and runtime updates
- **Environment Variables:** App secrets and config values injected at runtime, not stored in code
- **HTTPS by Default:** Azure App Service enforces HTTPS via built-in TLS termination
- **Managed Scaling:** Scale rules configured in the portal without application downtime
- **Deployment Slots:** Blue/green deployment strategy for zero-downtime releases

---

## 📚 Resources

- [Azure App Service Documentation](https://docs.microsoft.com/en-us/azure/app-service/)
- [Deploy to App Service using GitHub Actions](https://docs.microsoft.com/en-us/azure/app-service/deploy-github-actions)
- [App Service Plan Overview](https://docs.microsoft.com/en-us/azure/app-service/overview-hosting-plans)
- [Configure App Settings](https://docs.microsoft.com/en-us/azure/app-service/configure-common)

---

## 👤 Author

**Bashir** | CEO & Lead Developer, Bashlaw Global Technologies LTD
🎓 3MTT Cloud Computing Cohort
🔗 GitHub: [@BashLaw-Cyber](https://github.com/BashLaw-Cyber)

---

*Submitted as part of the 3MTT (3 Million Technical Talent) Cloud Computing Learning Program.*
