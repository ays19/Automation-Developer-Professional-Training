# Automation Developer Professional Training

[![Platform](https://img.shields.io/badge/Platform-UiPath%20Studio-FA4616?style=flat-square&logo=uipath&logoColor=white)](https://www.uipath.com/)
[![Languages](https://img.shields.io/badge/Languages-VB.NET%20%7C%20C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/)
[![Framework](https://img.shields.io/badge/Architecture-REFramework-0A66C2?style=flat-square)](#featured-enterprise-implementations)
[![Projects](https://img.shields.io/badge/Projects-35%20Workflows-2EA043?style=flat-square)](#project-catalog)
[![Target](https://img.shields.io/badge/Target-Windows%20%7C%20Cross--Platform-0078D6?style=flat-square)](#getting-started)

An enterprise Robotic Process Automation (RPA) repository containing **35 UiPath Studio projects** and supporting assets developed through the **UiPath Automation Developer Professional** curriculum. The codebase spans foundational state machines and LINQ data transformations through production-grade **Robotic Enterprise Framework (REFramework)** Dispatcher/Performer pipelines, **C# Coded Workflows**, **AI Computer Vision**, **Orchestrator Queues**, **automated test suites**, and **attended trigger architectures**.

---

## Table of Contents

- [Core Technical Capabilities](#core-technical-capabilities)
- [Featured Enterprise Implementations](#featured-enterprise-implementations)
- [Project Catalog](#project-catalog)
  - [1. REFramework & End-to-End Transactional Solutions](#1-reframework--end-to-end-transactional-solutions)
  - [2. Orchestrator Queues & Operational Monitoring](#2-orchestrator-queues--operational-monitoring)
  - [3. C# Coded Workflows & .NET Interoperability](#3-c-coded-workflows--net-interoperability)
  - [4. State Machines & Attended Automation](#4-state-machines--attended-automation)
  - [5. Data Engineering, LINQ & DateTime Processing](#5-data-engineering-linq--datetime-processing)
  - [6. UI Automation, AI Computer Vision & Autopilot](#6-ui-automation-ai-computer-vision--autopilot)
  - [7. Debugging, Profiling & Diagnostics](#7-debugging-profiling--diagnostics)
  - [8. Supporting Assets, Reusable Modules & Test Harnesses](#8-supporting-assets-reusable-modules--test-harnesses)
- [Recommended Walkthrough Path](#recommended-walkthrough-path)
- [Getting Started](#getting-started)
- [Engineering Standards & Practices](#engineering-standards--practices)

---

## Core Technical Capabilities

| Domain | Technologies & Patterns | Representative Implementations |
| :--- | :--- | :--- |
| **Enterprise RPA Architecture** | UiPath REFramework, State Machine lifecycle, `Config.xlsx` / `Config.json`, retry mechanisms, system vs. business exception routing | `GenerateYearlyReport_Dispatcher`, `GenerateYearlyReport_Performer`, `Calculate_Client_Security_Hash_Assignment_1` |
| **Queue & Multi-Bot Orchestration** | Dispatcher–Performer decoupling, Orchestrator Queues, `Bulk Add Queue Items`, `Should Stop` graceful shutdown, programmatic Alerts | `Queue_Dispatcher`, `Queue_Performer`, `RaiseAlert` |
| **Code-First & .NET Interop** | C# Coded Workflows, Object Repository API, `Invoke Code` (VB.NET), `Invoke Method` (static & instance .NET calls) | `Coded workflow example`, `InvokeCode - Solution Project`, `InvokeMethod Practice Solution` |
| **AI Computer Vision & Autopilot** | `CV Screen Scope`, `CV Extract Table`, CV Recorder, Cross-Platform (Portable) Autopilot for Everyone processes & grounding docs | `Building UI Automation using Computer Vision`, `TableExtractionUsingCV`, `RPASamples.Sales.Opportunities.Extraction.1.0.6` |
| **Data Processing & LINQ** | `DataTable` LINQ (`Where`, `OrderBy`, `Any`, `Max`, `ToDictionary`), CSV/Excel workbook pipelines, multi-timezone `DateTime` math | `Exercise1_Analyzing_Sales_Data`, `FilterInvoiceData`, `LINQ_DataTable_Exercise` |
| **Quality Engineering & Diagnostics** | Data-driven `UiPath.Testing.Activities` test cases, Execution Profiler, Remote Debugging, crash-recovery validation | `REFramework_TabularData_UiDemo_TestCasesImplemented`, `Debugging_ProfileExecution`, `RemoteDebugging_SolutionProject` |
| **Attended & Event-Driven Automation** | UiPath Forms & 23.2+ Local Triggers (UI event handlers, form submissions, text-change listeners) | `Attended Triggers Sample Project` |

---

## Featured Enterprise Implementations

### 1. Generate Yearly Report — Dispatcher & Performer Pipeline
- **Projects:** [`GenerateYearlyReport_Dispatcher`](Process/GenerateYearlyReport_Dispatcher) & [`GenerateYearlyReport_Performer`](Process/GenerateYearlyReport_Performer)
- **Architecture:** Dual-bot **REFramework** solution decoupled via an Orchestrator Queue (`ACME_WI4_Queue`) with externalized configuration (`Config.json`) and modular `System1_*` application components.

```mermaid
flowchart LR
    A["ACME System 1<br/>(Web Portal)"] -->|Paginated Scrape & Filter WI4| B["Dispatcher Bot<br/>(REFramework)"]
    B -->|Enqueue Work Items| C[("Orchestrator Queue<br/>ACME_WI4_Queue")]
    C -->|Consume Transactions| D["Performer Bot<br/>(REFramework)"]
    D -->|Download Monthly CSVs| E["Merge to Yearly Excel<br/>(Yearly-Report-YYYY-TaxID.xlsx)"]
    E -->|Upload Report & Capture ID| A
    D -->|System Exception| F["Screenshot & Email Alert"]
```

- **Key Highlights:**
  - **Dispatcher:** Iterates across paginated ACME Work Items, filters open `WI4` records, and pushes standardized transaction payloads to Orchestrator.
  - **Performer:** Retrieves vendor `TaxID` values, downloads available monthly CSV reports, consolidates them into annual Excel workbooks, uploads the yearly report, and closes each work item with its confirmation hash.
  - **Resilience:** Implements automatic application recovery (`KillAllProcesses` / `InitAllApplications`), exception screenshot capture, email notifications (`Common/SendEmail.xaml`), and Framework test cases.

---

### 2. Calculate Client Security Hash — Transactional REFramework
- **Project:** [`Calculate_Client_Security_Hash_Assignment_1`](Process/Calculate_Client_Security_Hash_Assignment_1)
- **Scope:** End-to-end REFramework process automating ACME System 1 `WI5` verification.
- **Key Highlights:**
  - Clean separation of concerns across `Framework/`, `System1/`, `SHA1/`, `Common/`, and `Tests/`.
  - Extracts open `WI5` items into an in-memory transaction table, retrieves client metadata (`ClientID`, `ClientName`, `ClientCountry`), computes the SHA-1 security hash via a dedicated web module, and updates each work item status to `Completed`.
  - Includes unit and framework test harnesses (`Tests/MainTestCase.xaml`, `ProcessTestCase.xaml`, `GetTransactionDataTestCase.xaml`, `InitAllSettingsTestCase.xaml`).

---

### 3. Tabular-Data REFramework with Full Test Suite (UiDemo)
- **Project:** [`REFramework_TabularData_UiDemo_TestCasesImplemented`](Process/REFramework_TabularData_UiDemo_TestCasesImplemented)
- **Scope:** Adapts the standard queue-backed REFramework to process local Excel `DataRow` transactions against the `UiDemo` desktop application while persisting transaction statuses to `Data/Output/Status.xlsx`.
- **Key Highlights:**
  - Demonstrates framework extensibility for non-queue workloads.
  - Includes implemented verification test cases across both Framework layers and application modules (`UiDemo_OpenTestCase.xaml`, `UiDemo_AddTransactionTestCase.xaml`, `GeneralTestCase.xaml`, `MainTestCase.xaml`) backed by `Tests/Tests.xlsx`.

---

### 4. C# Coded Workflow with Object Repository (UiBank)
- **Project:** [`Coded workflow example`](Process/Coded%20workflow%20example)
- **Scope:** Code-first UiPath automation written in **C#** ([`UiBank_LoanApplication.cs`](Process/Coded%20workflow%20example/UiBank_LoanApplication.cs)).
- **Key Highlights:**
  - Inherits from `CodedWorkflow` and leverages strongly structured **Object Repository** descriptors (`Home`, `LoanScreen`, `LoanApplicationScreen`, `LoanStatusScreen`).
  - Configures explicit UI synchronization via `CheckStateOptions` (`CheckVisibility = true`, `NCheckStateMode.WaitAppear`) to validate loan approval outcomes reliably.

---

## Project Catalog

### 1. REFramework & End-to-End Transactional Solutions

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **Calculate Client Security Hash** | [`Calculate_Client_Security_Hash_Assignment_1`](Process/Calculate_Client_Security_Hash_Assignment_1) | VB.NET / Windows | End-to-end REFramework automation calculating SHA-1 client hashes for ACME `WI5` items with email notifications and test cases. |
| **Generate Yearly Report (Dispatcher)** | [`GenerateYearlyReport_Dispatcher`](Process/GenerateYearlyReport_Dispatcher) | VB.NET / Windows | REFramework Dispatcher scraping paginated ACME Work Items, filtering open `WI4` records, and populating `ACME_WI4_Queue`. |
| **Generate Yearly Report (Performer)** | [`GenerateYearlyReport_Performer`](Process/GenerateYearlyReport_Performer) | VB.NET / Windows | REFramework Performer downloading monthly vendor CSVs, merging yearly Excel reports, uploading, and closing `WI4` work items. |
| **Academy REF — UiDemo** | [`Academy-REF-Uidemo`](Process/Academy-REF-Uidemo) | VB.NET / Windows | Queue-driven REFramework automation for UiDemo with modular `UiDemo_*` workflows and data-driven test cases. |
| **REFramework Introduction (UiDemo)** | [`REFramework Introduction - Process Files`](Process/REFramework%20Introduction%20-%20Process%20Files) | VB.NET / Windows | Foundational REFramework reference project demonstrating the four-state transactional lifecycle on UiDemo. |
| **REFramework Tabular Data (Execution)** | [`REFramework_TabularData_UiDemo`](Process/REFramework_TabularData_UiDemo) | VB.NET / Windows | REFramework customized to iterate over `DataRow` transactions from a local Excel workbook instead of Orchestrator Queues. |
| **REFramework Tabular Data (Test Suite)** | [`REFramework_TabularData_UiDemo_TestCasesImplemented`](Process/REFramework_TabularData_UiDemo_TestCasesImplemented) | VB.NET / Windows | Tabular-data REFramework solution with completed unit, workflow, and end-to-end automated test cases in `Tests/`. |

---

### 2. Orchestrator Queues & Operational Monitoring

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **Points Tracker Dispatcher** | [`Queue_Dispatcher`](Process/Queue_Dispatcher) | VB.NET / Windows | Reads records from `Input/PointsTracker.xlsx` and uploads transactions in batch using `Bulk Add Queue Items`. |
| **Points Tracker Performer** | [`Queue_Performer`](Process/Queue_Performer) | VB.NET / Windows | Consumes queue items, enters records into the Points Tracker web app, computes SHA-256 hashes, updates status, and respects `Should Stop`. |
| **Raise Alert Demo** | [`RaiseAlert`](Process/RaiseAlert) | VB.NET / Windows | Routes and publishes custom Orchestrator operational alerts across severity levels via `Switch` logic. |

---

### 3. C# Coded Workflows & .NET Interoperability

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **UiBank Coded Workflow** | [`Coded workflow example`](Process/Coded%20workflow%20example) | C# / Windows | C# `CodedWorkflow` (`UiBank_LoanApplication.cs`) automating loan submissions via the `uiAutomation` API and Object Repository. |
| **Invoke Code — File Comparison** | [`Invoke Code - Workflow`](Process/Invoke%20Code%20-%20Workflow/InvokeCode%20-%20Demo) | VB.NET / Windows | Compares local files programmatically (`CompareFiles.xaml`) using the `Invoke Code` activity. |
| **Invoke Code — Timezone Difference** | [`InvokeCode - Solution Project`](Process/InvokeCode%20-%20Solution%20Project) | VB.NET / Windows | Computes elapsed time between `DateTime` events recorded across different time zones (`TimeDifference.xaml`). |
| **Invoke Method — Static & Instance** | [`Invoke Method - Workflow (Static and Instance)`](Process/Invoke%20Method%20-%20Workflow%20%28Static%20and%20Instance%29) | VB.NET / Windows | Demonstrates static (`TryParseInInvokeMethod.xaml`) and instance (`ReverseList.xaml`) .NET calls vs. `Assign` limitations (`TryParseInAssign_NotWorking.xaml`). |
| **Invoke Method — List Merge** | [`InvokeMethod Practice Solution`](Process/InvokeMethod%20Practice%20Solution) | VB.NET / Windows | Combines and iterates generic collections via `Invoke Method` (`InvokeMethod- Solution Project.xaml`). |

---

### 4. State Machines & Attended Automation

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **Air Conditioning Controller** | [`Air Conditioning Representation`](Process/Air%20Conditioning%20Representation) | VB.NET / Windows | `StateMachine` (`Idle`, `Heat`, `Cold`, `Turning OFF`) with numeric validation and automatic `15°C–30°C` range clamping. |
| **Automated Payment Engine** | [`State Machines`](Process/State%20Machines) | VB.NET / Windows | `StateMachine` handling initial balance entry, payment validation, balance deduction vs. insufficient-funds denial, and user-driven continuation. |
| **Attended Triggers Sample** | [`Attended Triggers Sample Project`](Process/Attended%20Triggers%20Sample%20Project) | VB.NET / Windows | Event-driven attended automation using UiPath 23.2+ Forms and local triggers (`on form closed`, `on submit clicked`, `on text change`, Notepad monitor). |

---

### 5. Data Engineering, LINQ & DateTime Processing

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **LINQ Collection Fundamentals** | [`LINQ_Exercise`](Process/LINQ_Exercise) | VB.NET / Windows | Filters even integers from collections and computes aggregate sums using LINQ expressions. |
| **LINQ for DataTables** | [`LINQ_DataTable_Exercise`](Process/LINQ_DataTable_Exercise) | VB.NET / Windows | Reads `EmployeeData.xlsx`, applies guarded LINQ filtering with empty-result verification, and calculates column averages. |
| **Sales Data Analytics (LINQ)** | [`Exercise1_Analyzing_Sales_Data`](Process/Exercise1_Analyzing_Sales_Data) | VB.NET / Windows | Multi-query `DataTable` analysis on `SalesData.xlsx`: ascending sort (`OrderBy`), target checks (`Any`), regional `Max` (EMEA), and `ToDictionary` mapping. |
| **Filter Overdue Invoices** | [`FilterInvoiceData`](Process/FilterInvoiceData) | VB.NET / Windows | Combines ACME extraction, LINQ filtering for overdue USD invoices, `Invoke Code` currency stripping, descending sort, and `> $100,000` threshold detection. |
| **Logging & Web Data Extraction** | [`Logging and extracting the data`](Process/Logging%20and%20extracting%20the%20data) | VB.NET / Windows | Structured diagnostic logging paired with authenticated ACME invoice table extraction (`LoginAndExtractData.xaml`). |
| **DateTime Variables** | [`DateTime Variables`](Process/DateTime%20Variables) | VB.NET / Windows | Core `DateTime` initialization, parsing, formatting, and arithmetic operations. |
| **Server Uptime Comparison** | [`DateTime_Practice_Windows_Dominiac`](Process/DateTime_Practice_Windows_Dominiac) | VB.NET / Windows | Parses timestamp strings into `DateTime`, computes total uptime for two servers, and logs the duration delta. |

---

### 6. UI Automation, AI Computer Vision & Autopilot

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **UiBank Loan Application** | [`LoanApplication`](Process/LoanApplication) | VB.NET / Windows | Modular multi-screen web UI automation decomposed into login, navigation, form submission, and approval verification workflows. |
| **ACME WI5 Update via Computer Vision** | [`Building UI Automation using Computer Vision`](Process/Building%20UI%20Automation%20using%20Computer%20Vision) | VB.NET / Windows | End-to-end ACME System 1 login and `WI5` security hash update powered by AI Computer Vision. |
| **Computer Vision Table Extraction** | [`Extracting Tables with Computer Vision`](Process/Extracting%20Tables%20with%20Computer%20Vision) | VB.NET / Windows | Demonstrates structured tabular scraping using `CV Extract Table`. |
| **File Explorer Table Extraction (CV)** | [`TableExtractionUsingCV`](Process/TableExtractionUsingCV) | VB.NET / Windows | Captures desktop File Explorer directory listings via `CV Screen Scope` and exports them to `DataExtractionFile.csv`. |
| **Computer Vision Recorder (UiDemo)** | [`Using Computer Vision Recorder`](Process/Using%20Computer%20Vision%20Recorder) | VB.NET / Windows | Desktop UI recording and playback on UiDemo using the Computer Vision Recorder. |
| **Autopilot Sales Opportunities Extraction** | [`RPASamples.Sales.Opportunities.Extraction.1.0.6`](Process/RPASamples.Sales.Opportunities.Extraction.1.0.6/content) | VB.NET / Cross-Platform | Portable **Autopilot for Everyone** workflow extracting sales opportunity reports from `rpasamples.com/opportunities`. |

---

### 7. Debugging, Profiling & Diagnostics

| Project | Directory | Lang / Target | Summary & Key Techniques |
| :--- | :--- | :--- | :--- |
| **Execution Profiling** | [`Debugging_ProfileExecution`](Process/Debugging_ProfileExecution) | VB.NET / Windows | Excel-to-web-form workflow structured for UiPath Studio Execution Profiler analysis and performance tuning. |
| **Remote Debugging (Starting State)** | [`RemoteDebugging_StartingProject`](Process/RemoteDebugging_StartingProject) | VB.NET / Windows | Baseline RPA Challenge automation containing intentional issues for practicing Remote Debugging inspection. |
| **Remote Debugging (Resolved Solution)** | [`RemoteDebugging_SolutionProject`](Process/RemoteDebugging_SolutionProject) | VB.NET / Windows | Repaired RPA Challenge automation with verified selectors and execution flow post-remote debugging. |

---

### 8. Supporting Assets, Reusable Modules & Test Harnesses

| Asset | Path | Purpose |
| :--- | :--- | :--- |
| **Reusable UiDemo Workflows** | [`Process/Pre-built workflows`](Process/Pre-built%20workflows) | Modular component library (`UiDemo_Open`, `UiDemo_AddTransaction`, `UiDemo_Close`, `UiDemo_ForceClose`). |
| **UiDemo Desktop App & Credentials** | [`Process/UiDemo`](Process/UiDemo) | Local `UiDemo.exe` target application and reference login credentials (`Credentials for UiDemo.txt`). |
| **UiDemo Crash Simulator** | [`Process/Demo1_FilterInvoiceData/UiDemo-Crash`](Process/Demo1_FilterInvoiceData/UiDemo-Crash) | Fault-injection build of `UiDemo.exe` for testing REFramework system exception handling and recovery loops. |
| **Autopilot Grounding Documents** | [`Process/A4E_SystemPrompt_Scenario_CG_Files`](Process/A4E_SystemPrompt_Scenario_CG_Files) | Six financial-advisory PDF reference guides (Risk Assessment, Suitability Matrix, Product Catalog, Compliance, Tax, Special Circumstances) for Autopilot system-prompt scenarios. |
| **Process Whiteboard Template** | [`Process/Process Whiteboard Template.xlsx`](Process/Process%20Whiteboard%20Template.xlsx) | Structured discovery and process-mapping workbook template. |
| **Sample Transaction Dataset** | [`Process/UiDemo-Transactions.csv`](Process/UiDemo-Transactions.csv) | Tabular seed dataset (`CashIn`, `OnUsCheck`, `NotOnUsCheck`) for UiDemo batch and queue runs. |
| **Packaged Exports** | [`Coded workflow example.zip`](Process/Coded%20workflow%20example.zip) / [`RPASamples Sales Opportunities Extraction.uip`](Process/RPASamples%20Sales%20Opportunities%20Extraction.uip) | Original archived and `.uip` packaged project exports. |

---

## Recommended Walkthrough Path

For a structured progression from core workflow mechanics to enterprise multi-bot systems, explore the repository in this order:

1. **Control Flow & State Machines** — Start with [`Air Conditioning Representation`](Process/Air%20Conditioning%20Representation) and [`State Machines`](Process/State%20Machines) to inspect state transitions, guard conditions, and input validation.
2. **Data Engineering & LINQ** — Move through [`DateTime Variables`](Process/DateTime%20Variables), [`LINQ_Exercise`](Process/LINQ_Exercise), [`LINQ_DataTable_Exercise`](Process/LINQ_DataTable_Exercise), [`Exercise1_Analyzing_Sales_Data`](Process/Exercise1_Analyzing_Sales_Data), and [`FilterInvoiceData`](Process/FilterInvoiceData).
3. **UI Automation & AI Computer Vision** — Review modular web automation in [`LoanApplication`](Process/LoanApplication), then examine CV workflows in [`Using Computer Vision Recorder`](Process/Using%20Computer%20Vision%20Recorder), [`TableExtractionUsingCV`](Process/TableExtractionUsingCV), and [`Building UI Automation using Computer Vision`](Process/Building%20UI%20Automation%20using%20Computer%20Vision).
4. **Orchestrator Queues & Monitoring** — Trace producer/consumer decoupling across [`Queue_Dispatcher`](Process/Queue_Dispatcher), [`Queue_Performer`](Process/Queue_Performer), and [`RaiseAlert`](Process/RaiseAlert).
5. **REFramework & Automated Testing** — Progress from [`REFramework Introduction - Process Files`](Process/REFramework%20Introduction%20-%20Process%20Files) to [`REFramework_TabularData_UiDemo_TestCasesImplemented`](Process/REFramework_TabularData_UiDemo_TestCasesImplemented), then inspect the full enterprise builds: [`Calculate_Client_Security_Hash_Assignment_1`](Process/Calculate_Client_Security_Hash_Assignment_1) and the [`GenerateYearlyReport_Dispatcher`](Process/GenerateYearlyReport_Dispatcher) / [`GenerateYearlyReport_Performer`](Process/GenerateYearlyReport_Performer) pair.
6. **Advanced Development & Operations** — Explore code-first automation in [`Coded workflow example`](Process/Coded%20workflow%20example), .NET interop in [`InvokeCode - Solution Project`](Process/InvokeCode%20-%20Solution%20Project) and [`InvokeMethod Practice Solution`](Process/InvokeMethod%20Practice%20Solution), event-driven triggers in [`Attended Triggers Sample Project`](Process/Attended%20Triggers%20Sample%20Project), and diagnostics in [`Debugging_ProfileExecution`](Process/Debugging_ProfileExecution) and [`RemoteDebugging_SolutionProject`](Process/RemoteDebugging_SolutionProject).

---

## Getting Started

### Prerequisites

- **OS:** Windows 10 / 11 (required for `Windows` target framework projects; `Portable` projects also support Cross-Platform execution).
- **IDE:** [UiPath Studio](https://www.uipath.com/) (`22.10+` for foundational projects; `24.10+` / `26.x` recommended for Coded Workflows and modern REFramework projects).
- **Browser Extension:** UiPath Browser Automation extension enabled for Microsoft Edge or Google Chrome.
- **Orchestrator (for Queue & Asset workflows):** Access to [UiPath Automation Cloud](https://cloud.uipath.com/) with Orchestrator connected via UiPath Assistant.

### Setup & Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ays19/Automation-Developer-Professional-Training.git
   cd "Automation-Developer-Professional-Training"
   ```
2. **Open a project in UiPath Studio:**
   Launch UiPath Studio, select **Open a Local Project**, and choose the `project.json` file inside any folder under `Process/`.
3. **Restore dependencies:**
   Allow UiPath Studio to restore the NuGet activity packages defined in `project.json` automatically. *(Note: Projects using preview packages require enabling prerelease feeds in **Manage Packages**.)*
4. **Configure external settings (REFramework & Queue projects):**
   - Review `Data/Config.xlsx` or `Data/Config.json` in the target project.
   - Provision the required Orchestrator Queues (e.g., `ACME_WI4_Queue`) and Credential Assets in your Orchestrator folder.
5. **Run or Test:**
   - Execute the entry-point workflow (`Main.xaml`, or the project-specific main file specified in `project.json`).
   - For projects containing a `Tests/` directory, run individual or batched test cases directly from UiPath Studio's **Test Explorer**.

### Target Applications Used Across Projects

| Application | Endpoint / Location | Used By |
| :--- | :--- | :--- |
| **ACME System 1** | `https://acme-test.uipath.com` | Security Hash, Generate Yearly Report, Filter Invoice Data, CV WI5 |
| **UiDemo** | Local binary ([`Process/UiDemo/UiDemo.exe`](Process/UiDemo)) | REFramework UiDemo series, CV Recorder, Pre-built workflows |
| **UiBank** | `https://uibank.uipath.com` | Coded Workflow Example, LoanApplication |
| **RPA Challenge** | `https://rpachallenge.com` | Remote Debugging projects |
| **RPA Samples** | `https://www.rpasamples.com/opportunities` | Autopilot Sales Opportunities Extraction |

---

## Engineering Standards & Practices

Across the enterprise solutions in this repository, the following RPA development standards are applied:

- **Modular Decomposition:** Application interactions (`Login`, `Navigate`, `Extract`, `Update`, `Close`) are isolated into single-responsibility reusable workflows with explicit `in_` / `out_` / `io_` argument naming conventions.
- **Externalized Configuration:** URLs, queue names, asset keys, retry limits, and file paths are decoupled from workflow logic via `Data/Config.xlsx` or `Data/Config.json` and Orchestrator Assets.
- **Structured Exception Handling:** Clear differentiation between `BusinessRuleException` (non-retryable data/rule violations) and `System.Exception` (retryable application faults with automatic screenshot capture and application reset).
- **Automated Verification:** Framework and application-level test cases (`Given` / `When` / `Then` structure) validate settings loading, initialization, transaction retrieval, and processing logic.
- **Repository Hygiene:** Local runtime caches, screenshots, temporary outputs, and Studio metadata are managed cleanly via [`.gitignore`](.gitignore).
