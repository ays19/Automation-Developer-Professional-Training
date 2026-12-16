# Generate Yearly Report — Complete UiPath REFramework Solution Guide (Dispatcher + Performer)

This guide implements **100% of the PDD and Exercise Hints** for UiPath Academy's **Generate Yearly Report** assignment using the **Producer–Consumer model** (two REFramework projects), tailored to your setup (**Google Chrome** + **UiPath Orchestrator**).

> [!IMPORTANT]
> **Ready-to-Use `Config.xlsx` Files Generated for You:**
> - **Dispatcher:** [Dispatcher/Data/Config.xlsx](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/GenerateYearlyReport/Dispatcher/Data/Config.xlsx) (`MaxRetryNumber = 2`)
> - **Performer:** [Performer/Data/Config.xlsx](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/GenerateYearlyReport/Performer/Data/Config.xlsx) (`MaxRetryNumber = 0`)
> - **Completed PDD Appendix 5.1:** [Appendix_5_1_Process_Details.md](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/GenerateYearlyReport/Appendix_5_1_Process_Details.md)

---

## Architecture Overview (Producer–Consumer Model)

```mermaid
flowchart LR
    subgraph Dispatcher["Project 1: Dispatcher (REF without Queue Items | Int32)"]
        D1["Init: Login + Go to Work Items"]
        D2["GetTransactionData:\nCheck if Page N exists\n(Int32: N or 0)"]
        D3["Process:\n1. Open Page N\n2. Scrape Current Page\n3. Filter WI4 + Open\n4. Add Queue Item"]
        D1 --> D2 --> D3
        D3 -->|"Next Page"| D2
    end

    Q[("Orchestrator Queue:\nACME_WI4_Queue\n(Max Retries = 2)")]

    subgraph Performer["Project 2: Performer (REF with Queue Items | QueueItem)"]
        P1["Init: Login to ACME"]
        P2["GetTransactionData:\nGet Transaction Item\n(Default REF)"]
        P3["Process:\n1. Navigate to WI Details -> Get TaxID\n2. Download Monthly CSVs (2025, Jan-Dec)\n3. Merge CSVs -> Yearly-Report-2025-TaxID.xlsx\n4. Upload Yearly Report -> Get UploadID\n5. Update Work Item: Completed +\n   'Uploaded with ID {UploadID}'"]
        P1 --> P2 --> P3
        P3 -->|"Next QueueItem"| P2
    end

    D3 -->|"Dispatches WI4 items"| Q
    Q -->|"Consumed one by one"| P2
```

---

## Part 1: Prerequisites (Do These First!)

### 1.1 Check ACME System 1 Test Data (Do NOT Break Assignment 1!)
> [!CAUTION]
> **If Assignment 1 (*Calculate Client Security Hash*) is still waiting for grading, DO NOT click "Reset Test Data"!** Assignment 1 only uses `WI5` items and Assignment 2 only uses `WI4` items, so all your `WI4` items should already be `Open`. Only click **Reset Test Data** after Assignment 1 shows **Passed / 100%** (and ONLY if your `WI4` items are no longer `Open`).

### 1.2 Create the Orchestrator Queue
1. Go to https://cloud.uipath.com → **Orchestrator** → select the **same Folder** where `ACME_System1_Credential` lives and where UiPath Studio is connected.
2. Go to **Queues** → **Add Queue** → **Create a new queue**.
3. Configure:
   - **Name:** `ACME_WI4_Queue`
   - **Unique Reference:** `No` *(or `Yes` — if `Yes`, re-running Dispatcher won't add duplicates, though if you retry a full test run you'd need to clear the queue first; `No` is easier during testing)*
   - **Auto Retry:** **ON**
   - **Max # of retries:** **`2`** *(required by Hints Section 3.1!)*
4. Click **Add**.

### 1.3 Verify Report Year & Chrome Download Settings
1. Open Chrome → log in to `https://acme-test.uipath.com/reports/download` → check the **Year** dropdown.
   - Per PDD Step 1.5.C, the year is **`2025`**. *(If ACME's dropdown shows a different previous year, update `ReportYear` in Performer's `Config.xlsx` to match!)*
2. In Chrome, open `chrome://settings/downloads`:
   - Make sure **"Ask where to save each file before downloading"** is turned **OFF**. *(This lets monthly CSV files save cleanly into your Windows `Downloads` folder so UiPath can move them deterministically without fragile Windows "Save As" dialog selectors.)*

---

## Part 2: Project 1 — Dispatcher (`GenerateYearlyReport_Dispatcher`)

### 2.1 Create Project, Folder & `Config.xlsx`
1. In **UiPath Studio** → **New from Template** → **Robotic Enterprise Framework**.
   - **Name:** `GenerateYearlyReport_Dispatcher`
   - **Description:** `Dispatcher REFramework project that scrapes ACME System 1 Work Items page by page, filters open WI4 items, and dispatches them to Orchestrator Queue ACME_WI4_Queue.`
   - **Compatibility:** `Windows` | **Language:** `VB`
2. In the **Project** panel, create folder **`System1`** (and **`Common`** if copying `SendEmail.xaml` from Assignment 1).
3. Copy [Dispatcher/Data/Config.xlsx](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/GenerateYearlyReport/Dispatcher/Data/Config.xlsx) into `GenerateYearlyReport_Dispatcher\Data\` (replace existing).
   - Verify **Settings**: `OrchestratorQueueName = ACME_WI4_Queue`, `System1_Credential = ACME_System1_Credential`, `System1_URL = https://acme-test.uipath.com`, `System1_WorkItemsURL = https://acme-test.uipath.com/work-items`, `WorkItemType = WI4`, `WorkItemStatus = Open`.
   - Verify **Constants**: **`MaxRetryNumber = 2`**.
   - *(If your Orchestrator Queue is in a non-default folder, enter its folder name in `OrchestratorQueueFolder`.)*

### 2.2 Convert Dispatcher REFramework from `QueueItem` to `System.Int32`
> [!WARNING]
> **CRITICAL INFINITE-LOOP PREVENTION:** Because `Int32` is a value type in VB.NET, `TransactionItem IsNot Nothing` is **always `True`** even when `TransactionItem = 0`! You **MUST** update the two transition conditions out of **Get Transaction Data** in `Main.xaml` to `TransactionItem > 0` and `TransactionItem = 0`.

1. **`Main.xaml`:**
   - **Variables panel:** Change `TransactionItem` from `QueueItem` → **`Int32`** (`System.Int32`).
   - **Get Transaction Data state:**
     - Change `End Process (Stop process requested)` Assign value from `Nothing` → **`0`** (delete & recreate Assign if Studio caches `QueueItem` type).
     - Change `End Process (Could not get new transaction)` Assign in `Catch` from `Nothing` → **`0`**.
   - **Transitions leaving Get Transaction Data state** (click the arrows on the State Machine):
     - Transition **New Transaction** (→ Process Transaction): change condition to **`TransactionItem > 0`**
     - Transition **No Data** (→ End Process): change condition to **`TransactionItem = 0`**
2. **`Framework\GetTransactionData.xaml`:**
   - Change `out_TransactionItem` argument from `QueueItem` → **`Int32`**.
   - Delete the `Retry Scope` containing `Get Transaction Item`.
3. **`Framework\Process.xaml`:**
   - Change `in_TransactionItem` argument from `QueueItem` → **`Int32`**.
4. **`Framework\SetTransactionStatus.xaml`:**
   - Change `in_TransactionItem` argument from `QueueItem` → **`Int32`**.
   - Delete the 3 Orchestrator `Set Transaction Status` `Retry Scope` activities inside **Success**, **Business Exception**, and **System Exception** *(keep logging, `Increment TransactionNumber`, `TakeScreenshot`, `RetryCurrentTransaction`, `CloseAllApplications`, `KillAllProcesses`)*.
5. **Re-link Invoke Arguments in `Main.xaml`:**
   - Update **Import Arguments** on `Invoke GetTransactionData`, `Invoke Process`, and all `Invoke SetTransactionStatus` calls so `TransactionItem` is mapped as **`Int32`**.
6. Click **Analyze File → Validate Project** → confirm **0 errors**.

### 2.3 Build the 5 Dispatcher Modules in `System1\`

> [!TIP]
> **Reuse from Assignment 1:** Copy `System1\System1_Login.xaml`, `System1\System1_Close.xaml`, and `Common\SendEmail.xaml` directly from your Assignment 1 project! (Remember to install `UiPath.Mail.Activities` if using `SendEmail.xaml`.)

#### 1. `System1\System1_Login.xaml` *(Reuse from Assignment 1)*
- **Arguments:** `in_System1URL` (In, String), `in_System1Credential` (In, String)
- Logs into ACME System 1 in Chrome (`Open = IfNotOpen`, `Close = Never`).

#### 2. `System1\System1_Close.xaml` *(Reuse from Assignment 1)*
- **Arguments:** None
- Logs out and closes Chrome (`Open = Never`, `Close = Always`).

#### 3. `System1\System1_NavigateTo_WI.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_URL` | In | `String` |
- **Steps:**
  1. **Log Message** (`Info`): `"Navigating to Work Items: " + in_URL`
  2. **Use Application/Browser** (indicate ACME System 1 in Chrome; `Open = Never`, `Close = Never`; title wildcard `ACME System 1*`).
  3. Inside Do: **`Go To URL`** → `in_URL`.
  4. **`Check App State`** (Target: `Work Items` heading `<h1>`, timeout `10`s).

#### 4. `System1\System1_ScrapeDataTable.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `out_DataTable` | Out | `System.Data.DataTable` |
- **Steps:**
  1. **Use Application/Browser** (indicate ACME Work Items page in Chrome; `Open = Never`, `Close = Never`).
  2. **`Extract Table Data`** (Table Extraction wizard):
     - Indicate the Work Items table (`Actions`, `WIID`, `Description`, `Type`, `Status`, `Date`).
     - **CRITICAL:** Do **NOT** configure a Next Page button! Leave pagination **OFF** because the Dispatcher processes **1 page per transaction**.
     - Output DataTable = `out_DataTable`.
  3. **Log Message** (`Info`): `"Scraped " + out_DataTable.Rows.Count.ToString + " rows from current page."`

#### 5. `System1\System1_FilterWIDatatable.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_Type` | In | `String` |
  | `in_Status` | In | `String` |
  | `in_Datatable` | In | `System.Data.DataTable` |
  | `out_FilteredDatatable` | Out | `System.Data.DataTable` |
- **Steps:**
  1. **`Filter Data Table`**:
     - **Input DataTable:** `in_Datatable`
     - **Output DataTable:** `out_FilteredDatatable`
     - **Filter Rows Mode:** `Keep`
     - Row 1: Column `"Type"` | `=` | `in_Type`
     - Row 2 (`AND`): Column `"Status"` | `=` | `in_Status`
  2. **Log Message** (`Info`): `"Filtered rows matching " + in_Type + "/" + in_Status + ": " + out_FilteredDatatable.Rows.Count.ToString`

### 2.4 Wire Dispatcher Framework Workflows

#### `Framework\InitAllApplications.xaml`
1. **Invoke** `System1\System1_Login.xaml`:
   - `in_System1URL = in_Config("System1_URL").ToString`
   - `in_System1Credential = in_Config("System1_Credential").ToString`
2. **Invoke** `System1\System1_NavigateTo_WI.xaml`:
   - `in_URL = in_Config("System1_WorkItemsURL").ToString`

#### `Framework\CloseAllApplications.xaml`
1. **Invoke** `System1\System1_Close.xaml`

#### `Framework\KillAllProcesses.xaml`
1. **`Kill Process`**: `ProcessName = "chrome"`, `AppliesTo = OnlyCurrentUser`, `ContinueOnError = True`.

#### `Framework\GetTransactionData.xaml`
- **Local Variable:** `NextPageExists` (`Boolean`)
- **Steps:**
  1. **Use Application/Browser** (ACME Work Items in Chrome; `Open = Never`, `Close = Never`).
  2. Inside Do: **`Check App State`** (timeout `3` seconds):
     - Indicate any page number in the pagination bar at the bottom of the Work Items table, then edit its **Strict Selector** so it matches **both** the active page (`<span>`) and clickable pages (`<a>`):
       ```xml
       <webctrl class='page-numbers*' aaname='{{in_TransactionNumber}}' />
       ```
     - **Target Appears:** Assign `out_TransactionItem = in_TransactionNumber`
     - **Target Does Not Appear:** Assign `out_TransactionItem = 0`
  3. **If** `out_TransactionItem > 0`:
     - Assign `out_TransactionID = "Page_" + out_TransactionItem.ToString`
     - Assign `out_TransactionField1 = in_Config("WorkItemType").ToString`
     - Assign `out_TransactionField2 = in_Config("WorkItemStatus").ToString`

#### `Framework\Process.xaml`
- **Local Variables:** `dt_WorkItems` (`DataTable`), `dt_FilteredWorkItems` (`DataTable`), `PageNumberStr` (`String`)
- **Steps:**
  1. **Assign:** `PageNumberStr = in_TransactionItem.ToString`
  2. **Use Application/Browser** (ACME Work Items in Chrome; `Open = Never`, `Close = Never`):
     - **If** `in_TransactionItem > 1`:
       - **`Click`** the page number link using dynamic Strict Selector:
         ```xml
         <webctrl tag='A' class='page-numbers' aaname='{{PageNumberStr}}' />
         ```
     - **`Check App State`** (confirm browser is now on active page `in_TransactionItem`, timeout `10`s):
       - Strict Selector:
         ```xml
         <webctrl tag='SPAN' class='page-numbers current' aaname='{{PageNumberStr}}' />
         ```
       - **Target Does Not Appear:** `Throw New SystemException("Failed to navigate to Work Items page " + PageNumberStr)`
  3. **Invoke** `System1\System1_ScrapeDataTable.xaml` → `out_DataTable = dt_WorkItems`.
  4. **Invoke** `System1\System1_FilterWIDatatable.xaml`:
     - `in_Type = in_Config("WorkItemType").ToString`
     - `in_Status = in_Config("WorkItemStatus").ToString`
     - `in_Datatable = dt_WorkItems`
     - `out_FilteredDatatable = dt_FilteredWorkItems`
  5. **`For Each Row in Data Table`** (`CurrentRow` in `dt_FilteredWorkItems`):
     - **`Add Queue Item`**:
       - **QueueName:** `in_Config("OrchestratorQueueName").ToString`
       - **FolderPath:** `in_Config("OrchestratorQueueFolder").ToString` *(leave empty if blank in Config)*
       - **Reference:** `CurrentRow("WIID").ToString.Trim`
       - **ItemInformation (Collection):**
         | Name | Direction | Type | Value |
         | :--- | :--- | :--- | :--- |
         | `WIID` | In | `String` | `CurrentRow("WIID").ToString.Trim` |
         | `Description` | In | `String` | `CurrentRow("Description").ToString.Trim` |
         | `Type` | In | `String` | `CurrentRow("Type").ToString.Trim` |
         | `Status` | In | `String` | `CurrentRow("Status").ToString.Trim` |

---

## Part 3: Project 2 — Performer (`GenerateYearlyReport_Performer`)

### 3.1 Create Project, Folder & `Config.xlsx`
1. In **UiPath Studio** → **New from Template** → **Robotic Enterprise Framework**.
   - **Name:** `GenerateYearlyReport_Performer`
   - **Description:** `Performer REFramework project that consumes WI4 items from ACME_WI4_Queue, downloads monthly CSV reports, merges them into a yearly Excel report, uploads it, and marks Work Items Completed.`
   - **Compatibility:** `Windows` | **Language:** `VB`
2. Create folder **`System1`** (and **`Common`** if using `SendEmail.xaml`).
3. Copy [Performer/Data/Config.xlsx](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/GenerateYearlyReport/Performer/Data/Config.xlsx) into `GenerateYearlyReport_Performer\Data\` (replace existing).
   - **Verify `Constants` → `MaxRetryNumber = 0`** *(required by Hints 3.2.4 because the Orchestrator Queue handles the 2 retries!)*.
4. **Do NOT change `TransactionItem` type!** Keep the default **`QueueItem`** in `Main.xaml`, `GetTransactionData.xaml`, `Process.xaml`, and `SetTransactionStatus.xaml`.
5. Confirm **`UiPath.Excel.Activities`** is installed (pre-installed in REFramework — includes both `Read CSV` and `Write Range Workbook`).

### 3.2 Build the 8 Performer Modules in `System1\`

#### 1. `System1\System1_Login.xaml` *(Copy directly from Dispatcher)*
#### 2. `System1\System1_Close.xaml` *(Copy directly from Dispatcher)*

#### 3. `System1\System1_NavigateTo.xaml`
- **Arguments:** `in_URL` (In, String)
- **Steps:**
  1. **Use Application/Browser** (ACME System 1 in Chrome; `Open = Never`, `Close = Never`; title wildcard `ACME System 1*`).
  2. Inside Do: **`Go To URL`** → `in_URL`.

#### 4. `System1\System1_GetClientDetails.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `out_TaxID` | Out | `String` |
- **Local Variable:** `VendorInfoText` (`String`)
- **Steps:**
  1. **Use Application/Browser** (ACME Work Item Details in Chrome; `Open = Never`, `Close = Never`; URL wildcard `https://acme-test.uipath.com/work-items/*`).
  2. **`Get Text`**: indicate the `<p>` block under **Vendor Information** (`<webctrl tag='P' idx='1' />`) → output to `VendorInfoText`.
  3. **`Assign`** (verified `.NET Regex` — immune to spaces and line breaks):
     ```vb
     out_TaxID = System.Text.RegularExpressions.Regex.Match(VendorInfoText, "(?<=TaxID:\s*).*").Value.Trim
     ```
  4. **If** `String.IsNullOrWhiteSpace(out_TaxID)` → `Throw New SystemException("Could not extract TaxID from: " + VendorInfoText)`.
  5. **Log Message** (`Info`): `"Extracted Vendor TaxID: " + out_TaxID`

#### 5. `System1\System1_DownloadMonthlyReports.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_TaxID` | In | `String` |
  | `in_Year` | In | `String` |
  | `in_ReportDirPath` | In | `String` |
- **Local Variables:**
  - `Months` (`String[]`) = `{"January","February","March","April","May","June","July","August","September","October","November","December"}`
  - `DownloadsFolder` (`String`) = `Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.UserProfile), "Downloads")`
  - `VendorReportFolder` (`String`) = `Path.Combine(Path.GetFullPath(in_ReportDirPath), in_TaxID)`
  - `DownloadedFiles` (`String[]`)
- **Steps:**
  1. **Prepare clean folder (prevents stale CSVs on retries!):**
     - **If** `Directory.Exists(VendorReportFolder)` → **`Delete Folder`** (`VendorReportFolder`).
     - **`Create Folder`**: `VendorReportFolder`.
     - **For Each** `OldFile` in `Directory.GetFiles(DownloadsFolder, "Report-" + in_TaxID + "-*.csv")` → **`Delete File`** (`OldFile`).
  2. **Use Application/Browser** (ACME Download Monthly Report page in Chrome; `Open = Never`, `Close = Never`; URL wildcard `https://acme-test.uipath.com/reports/download*`).
  3. Inside Do:
     - **`Type Into`** (`Vendor TaxID` field): `in_TaxID.Trim` (`EmptyFieldMode = SingleLine`, `InputMode = Simulate`).
     - **Select Year** (Bootstrap dropdown — 2 Clicks):
       - **Click #1:** Click the **Year** dropdown button.
       - **Click #2:** Click the year option using dynamic Strict Selector:
         ```xml
         <webctrl aaname='{{in_Year}}' tag='SPAN' />
         ```
         *(Verify tag `'SPAN'` or `'A'` in UI Explorer.)*
     - **`For Each`** `CurrentMonth` (Type `String`) in `Months`:
       1. **Select Month** (Bootstrap dropdown — 2 Clicks):
          - **Click #1:** Click the **Month** dropdown button.
          - **Click #2:** Click the month option using dynamic Strict Selector:
            ```xml
            <webctrl aaname='{{CurrentMonth}}' tag='SPAN' />
            ```
       2. **`Click`** the **Download Report** button (`<button id='buttonDownload'>`).
       3. **`Check App State`** (check if the `"No report found"` JS alert appeared — timeout **`3` seconds**):
          - Indicate the **`OK`** button of the Chrome JavaScript alert *(trigger one manually by downloading a missing month so you can indicate it!)*.
          - **Target Appears** *(month has no report — normal per PDD 2.1!)*:
            - **`Click`** the alert **`OK`** button (**InputMode = `Hardware Events`**!).
            - **Log Message** (`Info`): `"No report found for " + in_TaxID + " - " + CurrentMonth + " " + in_Year`
          - **Target Does Not Appear** *(CSV file is downloading to `Downloads`!)*:
            - Add a **`Retry Scope`** (`NumberOfRetries = 10`, `RetryInterval = 00:00:01`):
              - **Action:** Assign `DownloadedFiles = Directory.GetFiles(DownloadsFolder, "Report-" + in_TaxID + "-*.csv")`
              - **Condition:** **`Check True`** with Expression `DownloadedFiles.Length > 0`
            - **`For Each`** `CsvFile` in `DownloadedFiles`:
              - **`Move File`**: From `CsvFile` → To `VendorReportFolder` (`Overwrite = True`).

#### 6. `System1\System1_MergeMonthlyReports.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_TaxID` | In | `String` |
  | `in_Year` | In | `String` |
  | `in_ReportDirPath` | In | `String` |
  | `out_YearlyReportPath` | Out | `String` |
- **Local Variables:**
  - `dt_YearlyReport` (`DataTable`) = `New System.Data.DataTable`
  - `dt_MonthlyReport` (`DataTable`)
  - `VendorReportFolder` (`String`) = `Path.Combine(Path.GetFullPath(in_ReportDirPath), in_TaxID)`
  - `ReportFiles` (`String[]`)
- **Steps:**
  1. **Assign:** `ReportFiles = Directory.GetFiles(VendorReportFolder, "Report-" + in_TaxID + "-*.csv")`
  2. **If** `ReportFiles.Length = 0` → `Throw New SystemException("No monthly CSV reports found to merge for TaxID: " + in_TaxID)`.
  3. **`For Each`** `CurrentCsv` (Type `String`) in `ReportFiles`:
     - **`Read CSV`**: `FilePath = CurrentCsv`, `IncludeColumnNames = True`, `DataTable = dt_MonthlyReport`.
     - **`Merge Data Table`**: `Source = dt_MonthlyReport`, `Destination = dt_YearlyReport`, `MissingSchemaAction = Add`.
  4. **Assign exact filename (CRITICAL — NO SPACES!):**
     ```vb
     out_YearlyReportPath = Path.Combine(Path.GetFullPath(in_ReportDirPath), "Yearly-Report-" + in_Year + "-" + in_TaxID + ".xlsx")
     ```
     *(Example: `...\Data\Temp\Yearly-Report-2025-RO254678.xlsx`)*
  5. **If** `File.Exists(out_YearlyReportPath)` → **`Delete File`** (`out_YearlyReportPath`).
  6. **`Write Range Workbook`** *(under System → File → Workbook — does NOT require opening desktop Excel!)*:
     - **WorkbookPath:** `out_YearlyReportPath`
     - **SheetName:** `"Sheet1"`
     - **DataTable:** `dt_YearlyReport`
     - **AddHeaders:** `True`
  7. **Log Message** (`Info`): `"Created Yearly Report: " + out_YearlyReportPath + " (" + dt_YearlyReport.Rows.Count.ToString + " rows)"`

#### 7. `System1\System1_UploadYearlyReport.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_TaxID` | In | `String` |
  | `in_Year` | In | `String` |
  | `in_YearlyReportPath` | In | `String` |
  | `out_Confirmation` | Out | `String` |
- **Local Variable:** `UploadAlertText` (`String`)
- **Steps:**
  1. **Use Application/Browser** (ACME Upload Yearly Report page in Chrome; `Open = Never`, `Close = Never`; URL wildcard `https://acme-test.uipath.com/reports/upload*`).
  2. **`Type Into`** (`Vendor TaxID` field): `in_TaxID.Trim` (`EmptyFieldMode = SingleLine`, `InputMode = Simulate`).
  3. **Select Year** (Bootstrap dropdown — 2 Clicks):
     - **Click #1:** Click **Year** dropdown button.
     - **Click #2:** Click `<webctrl aaname='{{in_Year}}' tag='SPAN' />`.
  4. **`Click`** **`Select Report File`** button (use `Hardware Events` if `Simulate` doesn't open the Windows Open dialog).
  5. **Handle Windows File Open Dialog:**
     - **`Type Into`** (indicate the **`File name:`** box inside the Windows Open dialog): `in_YearlyReportPath` (`EmptyFieldMode = SingleLine`, `InputMode = Hardware Events` or `SendWindowMessages`).
     - **`Click`** the **`Open`** button in the dialog.
  6. **`Click`** the **`Upload Report`** button (`<button id='buttonUpload'>`).
  7. **Read Confirmation ID from Chrome JS Alert:**
     - **`Get Text`** on the alert message text (`"Report was uploaded - confirmation id is ..."` — do one manual upload to indicate it!) → save to `UploadAlertText`.
     - **`Click`** the alert **`OK`** button (**InputMode = `Hardware Events`**!).
  8. **Assign (verified `.NET Regex`):**
     ```vb
     out_Confirmation = System.Text.RegularExpressions.Regex.Match(UploadAlertText, "(?<=confirmation id is\s*)\S+").Value.Trim
     ```
  9. **If** `String.IsNullOrWhiteSpace(out_Confirmation)` → `Throw New SystemException("Failed to extract Upload Confirmation ID from: " + UploadAlertText)`.
  10. **Log Message** (`Info`): `"Uploaded Yearly Report for " + in_TaxID + ". Confirmation ID: " + out_Confirmation`

#### 8. `System1\System1_UpdateWorkItems.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_Comment` | In | `String` |
  | `in_Status` | In | `String` |
- **Steps:**
  1. **Use Application/Browser** (ACME Update Work Item page in Chrome; `Open = Never`, `Close = Never`; URL wildcard `https://acme-test.uipath.com/work-items/update/*`).
  2. **`Type Into`** (`Add Comments` textarea): `in_Comment.Trim` (`EmptyFieldMode = MultiLine`, `InputMode = Simulate`).
  3. **Select New Status** (Bootstrap dropdown — 2 Clicks):
     - **Click #1:** Click the **New Status** dropdown button.
     - **Click #2:** Click `<webctrl aaname='{{in_Status}}' tag='SPAN' />` *(or `tag='A'`)*.
  4. **`Click`** **`Update Work Item`** button.
  5. **`Click`** **`OK`** on the confirmation JS alert (**InputMode = `Hardware Events`**!).

### 3.3 Wire Performer Framework Workflows

#### `Framework\InitAllApplications.xaml`
1. **Invoke** `System1\System1_Login.xaml`:
   - `in_System1URL = in_Config("System1_URL").ToString`
   - `in_System1Credential = in_Config("System1_Credential").ToString`

#### `Framework\CloseAllApplications.xaml`
1. **Invoke** `System1\System1_Close.xaml`

#### `Framework\KillAllProcesses.xaml`
1. **`Kill Process`**: `ProcessName = "chrome"`, `AppliesTo = OnlyCurrentUser`, `ContinueOnError = True`.

#### `Framework\GetTransactionData.xaml`
- **No changes needed!** (Default REFramework `Get Transaction Item` pulls from `ACME_WI4_Queue` automatically.)

#### `Framework\Process.xaml`
- **Local Variables:** `WIID`, `TaxID`, `ReportYear`, `ReportDirPath`, `YearlyReportPath`, `UploadID` (all `String`)
- **Steps (Exact Order):**
  1. **Multiple Assign:**
     ```vb
     WIID = in_TransactionItem.SpecificContent("WIID").ToString.Trim
     ReportYear = in_Config("ReportYear").ToString.Trim
     ReportDirPath = in_Config("ReportDirectoryPath").ToString.Trim
     ```
  2. **Invoke** `System1\System1_NavigateTo.xaml` → `in_URL = in_Config("System1_WorkItemsURL").ToString + "/" + WIID`
  3. **Invoke** `System1\System1_GetClientDetails.xaml` → `out_TaxID = TaxID`
  4. **Invoke** `System1\System1_NavigateTo.xaml` → `in_URL = in_Config("System1_DownloadReportsURL").ToString`
  5. **Invoke** `System1\System1_DownloadMonthlyReports.xaml`:
     - `in_TaxID = TaxID`
     - `in_Year = ReportYear`
     - `in_ReportDirPath = ReportDirPath`
  6. **Invoke** `System1\System1_MergeMonthlyReports.xaml`:
     - `in_TaxID = TaxID`
     - `in_Year = ReportYear`
     - `in_ReportDirPath = ReportDirPath`
     - `out_YearlyReportPath = YearlyReportPath`
  7. **Invoke** `System1\System1_NavigateTo.xaml` → `in_URL = in_Config("System1_UploadReportsURL").ToString`
  8. **Invoke** `System1\System1_UploadYearlyReport.xaml`:
     - `in_TaxID = TaxID`
     - `in_Year = ReportYear`
     - `in_YearlyReportPath = YearlyReportPath`
     - `out_Confirmation = UploadID`
  9. **Invoke** `System1\System1_NavigateTo.xaml` → `in_URL = in_Config("System1_UpdateWorkItemURL").ToString + "/" + WIID`
  10. **Invoke** `System1\System1_UpdateWorkItems.xaml`:
      - **`in_Comment` (CRITICAL EXACT FORMAT PER PDD STEP 1.5.H!):**
        ```vb
        "Uploaded with ID " + UploadID.Trim
        ```
      - `in_Status = in_Config("WorkItemStatus").ToString` *(`"Completed"`)*

---

## Part 4: Run, Verify 100/100 & Submit Both Projects

### 4.1 Run Dispatcher First
1. Close all Chrome windows.
2. Open `GenerateYearlyReport_Dispatcher\Main.xaml` → **Run** (`Ctrl + F5`).
3. Open **Orchestrator → Queues → `ACME_WI4_Queue` → View Transactions**.
4. Confirm all open `WI4` items (typically **10–15 items**) appear with Status = **`New`** and `WIID` populated in Specific Data.

### 4.2 Run Performer Second
1. Close all Chrome windows.
2. Open `GenerateYearlyReport_Performer\Main.xaml` → **Run** (`Ctrl + F5`).
3. Watch it download monthly CSVs, build `Yearly-Report-2025-{TaxID}.xlsx`, upload each yearly report, and update every `WI4` Work Item.
4. Check Orchestrator Queue `ACME_WI4_Queue`: confirm **100% of items are `Successful`** (0 Failed).

### 4.3 Mandatory Pre-Submission Check on ACME System 1
1. Open Chrome → log in to `https://acme-test.uipath.com`.
2. Go to **User Options → Check Training Assignments**.
3. Confirm **Assignment 2 — Generate Yearly Report**:
   - **Completed Items = Total Items**
   - **Correct Items = Total Items**
   - **Status = `Passed`**

> [!CAUTION]
> **DO NOT click "Reset Test Data"** after your passing run until UiPath Academy finishes grading your upload!

### 4.4 Package Both Projects Into One ZIP & Upload
1. Create one parent folder named `GenerateYearlyReport`.
2. Copy **both** project folders inside it:
   - `GenerateYearlyReport\GenerateYearlyReport_Dispatcher\`
   - `GenerateYearlyReport\GenerateYearlyReport_Performer\`
3. Right-click `GenerateYearlyReport` → **Compress to ZIP file** (`GenerateYearlyReport.zip`).
4. Upload `GenerateYearlyReport.zip` to UiPath Academy using the **same email** as your ACME System 1 account.

---

## Top 6 Reasons Students Fail Generate Yearly Report (All Solved Above)

| # | Common Mistake | How Our Solution Prevents It |
| :--- | :--- | :--- |
| 1 | Wrong comment format (missing `"Uploaded with ID "` prefix or extra spaces/brackets) | Exact expression: `"Uploaded with ID " + UploadID.Trim` |
| 2 | Wrong yearly Excel filename (`Yearly-Report-2025- RO123.xlsx` with a space or wrong year) | Exact format: `"Yearly-Report-" + in_Year + "-" + in_TaxID + ".xlsx"` |
| 3 | Dispatcher infinite loop (`TransactionItem IsNot Nothing` on `Int32`) | Transitions explicitly changed to `TransactionItem > 0` and `TransactionItem = 0` |
| 4 | Crashing when 1–3 monthly reports are missing for a vendor | `Check App State` catches `"No report found"` alert, clicks `OK` (Hardware Events), skips month cleanly |
| 5 | Double-retrying Performer (`MaxRetryNumber = 2` AND Queue Retry = 2) | Performer `Config.xlsx` sets `MaxRetryNumber = 0`; Orchestrator Queue handles the 2 retries |
| 6 | Clicking "Reset Test Data" before Academy finishes grading | Explicitly guarded — verify `Check Training Assignments = Passed`, then upload without resetting |
