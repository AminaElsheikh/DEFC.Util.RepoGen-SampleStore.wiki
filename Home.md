# 🏬 SampleStore API – RepoGen Training Project

Welcome to the [**SampleStore**](https://github.com/AminaElsheikh/DEFC.Util.RepoGen-SampleStore/wiki/Step-by-step-practice-sample-guide) onboarding project! This repo demonstrates how to build a robust **.NET 6 Web API** using the `DEFC.Util.RepoGen` CLI tool — to auto-generate repositories, services, DTOs, and controller logic from **SQL Server stored procedures**.

---

## 🚀 Quick Overview

This [project](https://github.com/AminaElsheikh/DEFC.Util.RepoGen-SampleStore/wiki/Step-by-step-practice-sample-guide) features:

- A sample SQL Server database with key entities: `Products`, `Customers`, `Orders`, `OrderItems`, and `ProductCategories`.
- Auto-generated **Repository + Service** layers using stored procedures.
- Clean architecture based on folder structure models (`MODEL_1`, `MODEL_2`, `MODEL_3`, or custom).
- Batch execution for mapping stored procedures using a `.json` config.

---

## 🛠 Prerequisites

- SQL Server installed & running
- [.NET 6 SDK+](https://dotnet.microsoft.com/download)
- Visual Studio

---
## 🖥️ Recommended Execution Environments
You can run the tool using any of the following:

- **Developer PowerShell for Visual Studio** *(`recommended`)* — provides better visualization and output formatting.
- **.NET CLI** from terminal or command prompt *(`recommended`)* — provides better visualization and output formatting.
- **Package Manager Console** in Visual Studio.
---
 
## 🧱 Design Patterns Used
- **Repository Pattern** – abstracts data access and encapsulates business logic interactions.
- **Unit of Work** – coordinates the writing out of changes and maintains transactional integrity.
- **Command Pattern** (CLI-based) – the tool is built around modular command-line operations.
- **Separation of Concerns** – enforces clean boundaries between infrastructure and domain logic.
---

## 📦 Install Required Packages

```bash
dotnet new tool-manifest
dotnet tool install --local DEFC.Util.RepoGen --version 1.0.0-beta
```

---
## ❓ FAQ

Found FAQ [👉 Click Here](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/FAQ)

---
## ✅ Ready to Dive In?

> Start with the [full guide](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki), follow along, and generate clean, testable APIs in minutes!

---

## 📘 Full Walkthrough

🔗 Step-by-step Setup Guide (MODEL_1)
[👉 Click Here](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-guide)

🔧 Custom Architecture Guide (MODEL_CUSTOM)
[👉 Click Here](https://github.com/AminaElsheikh/DEFC.Util.RepoGen/wiki/Step-by-step-practice-sample-with-MODEL_CUSTOM-guide)
