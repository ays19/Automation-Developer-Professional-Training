# Calculate Client Security Hash — Complete UiPath REFramework Solution Guide

This guide implements **100% of the PDD and Exercise Hints** for UiPath Academy's **Calculate Client Security Hash** assignment using the **Robotic Enterprise Framework (REFramework)** with `DataRow` transactions.

> [!IMPORTANT]
> **Why you should create the base project in your own UiPath Studio first:** UiPath `.xaml` files are tightly coupled to your exact Studio & NuGet activity package versions (Modern UI Automation schemas change across Studio versions). Creating the project from Studio's built-in **Robotic Enterprise Framework** template takes 10 seconds and guarantees zero `Missing or invalid activity` errors. A ready-to-drop-in [Config.xlsx](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/CalculateClientSecurityHash/Data/Config.xlsx) has already been generated for you.

---

## Architecture Overview

```mermaid
flowchart TD
    Init["Initialization State\n1. InitAllSettings (Config.xlsx)\n2. KillAllProcesses (msedge)\n3. InitAllApplications\n   - System1_Login\n   - SHA1_Open"]
    GTD["Get Transaction Data State\n(First Run Only):\n- System1_NavigateTo_WorkItems\n- System1_Extract_WIsDataTable\n- Filter: Type='WI5' AND Status='Open'\n(Each Run):\n- Assign DataRow(TransactionNumber - 1)"]
    Proc["Process Transaction State\n1. System1_NavigateTo_WIDetails\n2. System1_Extract_ClientInformation\n3. Build ClientID-ClientName-ClientCountry\n4. SHA1_ProcessHash\n5. System1_NavigateTo_UpdateWorkItem\n6. System1_UpdateWorkItem (Completed + Hash)"]
    STS["SetTransactionStatus\n- Success: TransactionNumber + 1\n- SysEx: Screenshot + Retry (Max=2)\n  + SendEmail on error"]
    EndP["End Process State\nCloseAllApplications\n- System1_Close\n- SHA1_Close"]

    Init -->|"Success"| GTD
    Init -->|"SystemException"| EndP
    GTD -->|"DataRow Found"| Proc
    GTD -->|"Nothing (0 left or 0 WI5)"| EndP
    Proc --> STS
    STS -->|"Next Item / Retry exhausted"| GTD
    STS -->|"SystemException Retry"| Init
```

---

## Part 1: Prerequisites (What YOU Must Do First)

Do these 4 setup steps **before** building the workflows:

### 1.1 ACME System 1 Account Setup
1. Open Microsoft Edge and go to `https://acme-test.uipath.com`.
2. **Register / Log in using the EXACT SAME email address** you use on **UiPath Academy**. *(If the emails don't match, the Academy grading robot cannot verify your work and gives 0/100.)*
3. Once logged in, click **User Options** → **Reset Test Data** → click **OK**. This ensures you have a clean batch of `Open` `WI5` items.

### 1.2 Enable UiPath Extension for Microsoft Edge
1. Open **UiPath Studio** → **Home** → **Tools** → **UiPath Extensions** → click **Edge** to install.
2. Open Microsoft Edge → go to `edge://extensions` → ensure **UiPath Browser Automation** is enabled (also toggle **Allow in InPrivate** if needed).
3. Restart Edge.

### 1.3 Store Your ACME Credentials (Choose Option A or Option B)
Per PDD Section 3.3, never hardcode passwords in workflows or `Config.xlsx`.

- **Option A — UiPath Orchestrator Asset (Recommended):**
  1. Go to `https://cloud.uipath.com` → **Orchestrator** → select the folder your Studio is connected to (e.g., `Shared` or your Workspace).
  2. Click **Assets** → **Add Asset** → **Create a new asset**.
  3. Fill in:
     - **Asset name:** `ACME_System1_Credential`
     - **Type:** `Credential`
     - **Username:** Your ACME System 1 email
     - **Password:** Your ACME System 1 password
  4. Click **Create**.
  5. Confirm in the bottom-right corner of UiPath Studio that Studio is connected to that same Orchestrator folder.

- **Option B — Windows Credential Manager (If not connected to Orchestrator):**
  1. Open Windows **Control Panel** → **User Accounts** → **Credential Manager** → **Windows Credentials**.
  2. Click **Add a generic credential**:
     - **Internet or network address:** `ACME_System1_Credential`
     - **User name:** Your ACME System 1 email
     - **Password:** Your ACME System 1 password
  3. In UiPath Studio later, install the NuGet package `UiPath.Credentials.Activities` via **Manage Packages**.

---

## Part 2: Create the Project & Configure `Config.xlsx`

### 2.1 Create the REFramework Project
1. In **UiPath Studio** → **Home** → **New from Template** → choose **Robotic Enterprise Framework**.
2. Set:
   - **Name:** `Calculate_Client_Security_Hash`
   - **Description:** `Automates calculating Client Security Hash (SHA-1) for open WI5 Work Items in ACME System 1 using REFramework.`
   - **Compatibility:** `Windows` | **Language:** `VB`
3. Click **Create**.

### 2.2 Create the 3 Required Folders
In the **Project** panel (right-click the project root → **Add** → **Folder**), create:
- `System1`
- `SHA1`
- `Common`

### 2.3 Replace `Data\Config.xlsx`
Copy the ready-made [Config.xlsx](file:///C:/Users/AhsanYasirSharar/.gemini/antigravity/scratch/CalculateClientSecurityHash/Data/Config.xlsx) into your project's `Data\` folder (replacing the default `Config.xlsx`).

Verify the key values inside `Data\Config.xlsx`:

| Sheet | Name | Value |
| :--- | :--- | :--- |
| **Settings** | `OrchestratorQueueName` | *(leave blank)* |
| **Settings** | `OrchestratorQueueFolder` | *(leave blank)* |
| **Settings** | `logF_BusinessProcessName` | `Calculate_Client_Security_Hash` |
| **Settings** | `System1_URL` | `https://acme-test.uipath.com` |
| **Settings** | `System1_WorkItemURL` | `https://acme-test.uipath.com/work-items/` |
| **Settings** | `System1_UpdateWorkItemURL` | `https://acme-test.uipath.com/work-items/update/` |
| **Settings** | `System1_Credential` | `ACME_System1_Credential` |
| **Settings** | `SHA1_URL` | `https://codebeautify.org/sha1-hash-generator` |
| **Settings** | `ExceptionEmail_To` | `exceptions@acme-test.com` |
| **Constants** | `MaxRetryNumber` | `2` |
| **Assets** | *(empty)* | *(Do NOT put Credential assets here!)* |

> [!WARNING]
> **Never put Credential assets in the `Assets` sheet of `Config.xlsx`!** `InitAllSettings.xaml` calls `Get Asset` on every row in the `Assets` sheet, which throws an error on Credential-type assets. Storing only the credential *name* (`ACME_System1_Credential`) in the `Settings` sheet is the correct pattern.

> [!TIP]
> **SHA1 Website Tip:** PDD Step 1.5.B says *"Open the SHA1 generator webpage of your choice, for example `https://codebeautify.org/sha1-hash-generator`"*. If CodeBeautify shows cookie banners, heavy ads, or slow loads in your region, simply change `SHA1_URL` in `Config.xlsx` to `https://emn178.github.io/online-tools/sha1.html` (zero ads, zero popups, instant SHA-1).

### 2.4 Check Required Packages
Open **Manage Packages** and confirm you have:
- `UiPath.System.Activities` (pre-installed)
- `UiPath.UIAutomation.Activities` (pre-installed)
- `UiPath.Excel.Activities` (pre-installed)
- `UiPath.Mail.Activities` (install if missing — needed for `Common\SendEmail.xaml`)
- `UiPath.Credentials.Activities` *(install ONLY if you chose Option B: Windows Credential Manager)*

---

## Part 3: Convert REFramework from `QueueItem` to `DataRow`

Do this **before** building custom modules so your framework compiles cleanly with 0 errors:

1. **`Main.xaml`:**
   - Open the **Variables** panel.
   - Change `TransactionItem` variable type from `UiPath.Core.QueueItem` → **`System.Data.DataRow`**.
   - Check `dt_TransactionData` variable (`System.Data.DataTable`): make sure its **Default** field is **completely empty** (NOT `New DataTable`), so `io_dt_TransactionData Is Nothing` evaluates to `True` on the first run.
2. **`Framework\GetTransactionData.xaml`:**
   - Open the **Arguments** panel → change `out_TransactionItem` from `QueueItem` → **`System.Data.DataRow`**.
   - Delete the existing `Retry Scope` containing `Get Transaction Item`.
3. **`Framework\Process.xaml`:**
   - Open the **Arguments** panel → change `in_TransactionItem` from `QueueItem` → **`System.Data.DataRow`**.
4. **`Framework\SetTransactionStatus.xaml`:**
   - Open the **Arguments** panel → change `in_TransactionItem` from `QueueItem` → **`System.Data.DataRow`**.
   - Open the Flowchart:
     - Inside **Success** → delete the `Retry Scope` containing `Set Transaction Status` (keep `Add Log Fields`, `Log Message`, `Remove Log Fields`, and `Increment TransactionNumber`).
     - Inside **Business Exception** → delete the `Retry Scope` containing `Set Transaction Status` (keep logging and `Increment TransactionNumber`).
     - Inside **System Exception** → delete the `Retry Scope` containing `Set Transaction Status` (keep `QueueRetry` check, `TakeScreenshot`, `RetryCurrentTransaction`, `CloseAllApplications`, `KillAllProcesses`).
   - Verify `QueueRetry` stays `False` (since `in_TransactionItem` is a `DataRow`, `in_TransactionItem.GetType Is GetType(UiPath.Core.QueueItem)` evaluates to `False`, which makes `RetryCurrentTransaction.xaml` use `MaxRetryNumber = 2` locally!).
5. **Re-bind Invoke Arguments in `Main.xaml`:**
   - In **Get Transaction Data** state → click **Import Arguments** on `Invoke GetTransactionData workflow` → confirm `out_TransactionItem` = `TransactionItem`, `io_dt_TransactionData` = `dt_TransactionData`.
   - In **Process Transaction** state → click **Import Arguments** on `Invoke Process workflow` → confirm `in_TransactionItem` = `TransactionItem`.
   - In **Process Transaction** state → click **Import Arguments** on `Invoke SetTransactionStatus` (in `Try`, `Catches`, and/or `Finally`) → confirm `in_TransactionItem` = `TransactionItem`.
6. Click **Analyze File → Validate Project** in the Studio ribbon. Confirm **0 validation errors**.

---

## Part 4: Build All 12 Workflows (Exact Specifications)

> [!TIP]
> **Universal Browser Rule for Modern `Use Application/Browser`:**
> - **Opening workflows** (`System1_Login`, `SHA1_Open`): set `Open = IfNotOpen`, `Close = Never`, `WindowAttachMode = ApplicationInstance`.
> - **Working workflows** (all Navigate, Extract, Update, ProcessHash workflows): set `Open = Never`, `Close = Never` so they reuse the already-open Edge window!
> - **Closing workflows** (`System1_Close`, `SHA1_Close`): set `Open = Never`, `Close = Always`.

### Folder 1: `Common\`

#### 1. `Common\SendEmail.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_To` | In | `String` |
  | `in_Subject` | In | `String` |
  | `in_Body` | In | `String` |
  | `in_AttachmentPath` | In | `String` *(optional, default `""`)* |
- **Steps:**
  1. Add a **Try Catch** (so an unconfigured mail client on a personal laptop never crashes the robot during exception handling).
  2. Inside **Try**:
     - If you use **Classic Desktop Outlook**: use **Send Outlook Mail Message** (`To = in_To`, `Subject = in_Subject`, `Body = in_Body`; if `Not String.IsNullOrWhiteSpace(in_AttachmentPath)` attach `in_AttachmentPath`).
     - If you do **not** have Classic Outlook (e.g., Windows 11 New Outlook / Gmail): use **Send SMTP Mail Message** or **Use Gmail** + **Send Email**.
  3. Inside **Catch (`System.Exception`)**:
     - **Log Message** (`Warn`): `"Could not send exception email to " + in_To + ": " + exception.Message`

---

### Folder 2: `System1\`

#### 2. `System1\System1_Login.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_System1URL` | In | `String` |
  | `in_System1Credential` | In | `String` |
- **Variables:** `Username` (`String`), `Password` (`System.Security.SecureString`)
- **Steps:**
  1. **Retrieve Credentials:**
     - *Option A (Orchestrator):* **Get Credential** (`AssetName = in_System1Credential`) → `Username`, `Password`.
     - *Option B (Windows Credential Manager):* **Get Secure Credential** (`Target = in_System1Credential`) → `Username`, `Password`.
  2. **Use Application/Browser** (Microsoft Edge):
     - **URL:** `in_System1URL`
     - **Open:** `IfNotOpen` | **Close:** `Never` | **ResizeWindow:** `Maximize`
  3. **Check App State** (Target: `Dashboard` heading or `Log Out` link on ACME Dashboard, timeout `5` seconds):
     - **Target Appears:** **Log Message** (`Info`): `"Already logged into ACME System 1."`
     - **Target Does Not Appear:**
       1. **Type Into** (Email field): `Username` (`EmptyFieldMode = SingleLine`, `InputMode = Simulate`).
       2. **Type Into** (Password field): switch Text input to **SecureText** = `Password` (`EmptyFieldMode = SingleLine`, `InputMode = Simulate`).
       3. **Click** (`Log In` button).
       4. **Check App State** (Target: `Dashboard` `<h1>` element, timeout `10` seconds):
          - **Target Appears:** **Log Message** (`Info`): `"Logged into ACME System 1 successfully."`
          - **Target Does Not Appear:**
            - **Invoke Workflow File** → `Common\SendEmail.xaml`:
              - `in_To = "exceptions@acme-test.com"`
              - `in_Subject = "ACME System 1 Login Failed"`
              - `in_Body = "Hello," + Environment.NewLine + "The username or the email is incorrect. Please check and restart" + Environment.NewLine + "Thank you"`
            - **Throw:** `New SystemException("ACME System 1 Login failed. Incorrect email/password or website unavailable.")`

#### 3. `System1\System1_Close.xaml`
- **Arguments:** None
- **Steps:**
  1. **Use Application/Browser** (indicate ACME System 1 in Edge):
     - **Open:** `Never` | **Close:** `Always`
  2. **Check App State** (Target: `Log Out` button, timeout `5` seconds):
     - **Target Appears:** **Click** `Log Out` button.
     - **Target Does Not Appear:** **Log Message** (`Warn`): `"Log Out button not visible; closing browser directly."`

#### 4. `System1\System1_NavigateTo_WorkItems.xaml`
- **Arguments:** None
- **Steps:**
  1. **Use Application/Browser** (indicate ACME System 1 Dashboard in Edge; `Open = Never`, `Close = Never`).
  2. **Click** the **Work Items** button on the Dashboard.
  3. **Check App State** (Target: `Work Items` page header `<h1>`, timeout `10` seconds) — verify navigation succeeded.

#### 5. `System1\System1_Extract_WIsDataTable.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `out_DataTable` | Out | `System.Data.DataTable` |
- **Steps:**
  1. **Use Application/Browser** (indicate ACME Work Items page in Edge; `Open = Never`, `Close = Never`).
  2. Add **Extract Table Data** (`Table Extraction` wizard):
     - Indicate the Work Items table on the page (columns: `Actions`, `WIID`, `Description`, `Type`, `Status`, `Date`).
     - **CRITICAL — Configure Pagination:** Click **Next Button** in the Table Extraction wizard and indicate the **`>`** (next page arrow) at the bottom of the Work Items table!
     - Set **Limit extraction to:** **`No limit`** (or `MaxNumberOfResults = 0`) so **ALL pages** (not just Page 1!) are scraped.
     - Set **Extract to** = `out_DataTable`.
  3. **Log Message** (`Info`): `"Extracted total Work Items: " + out_DataTable.Rows.Count.ToString`

#### 6. `System1\System1_NavigateTo_WIDetails.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_WIID` | In | `String` |
  | `in_System1_WorkItemURL` | In | `String` |
- **Steps:**
  1. **Use Application/Browser** (indicate ACME System 1 in Edge; `Open = Never`, `Close = Never`; set window title wildcard `ACME System 1*` so it matches any ACME page).
  2. **Go To URL** activity:
     - **URL:** `in_System1_WorkItemURL + in_WIID`
     - *(Navigates directly to `https://acme-test.uipath.com/work-items/{WIID}`)*
  3. **Check App State** (Target: `Work Item Details` heading, timeout `10` seconds) — confirms the page loaded.

#### 7. `System1\System1_Extract_ClientInformation.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `out_ClientID` | Out | `String` |
  | `out_ClientName` | Out | `String` |
  | `out_ClientCountry` | Out | `String` |
- **Variables:** `ClientInfoText` (`String`)
- **Steps:**
  1. **Use Application/Browser** (indicate ACME Work Item Details page in Edge; `Open = Never`, `Close = Never`; URL wildcard `https://acme-test.uipath.com/work-items/*`).
  2. **Get Text** activity:
     - Indicate the `<p>` block directly under **Client Information Details** (contains `Client ID: ...`, `Client Name: ...`, `Client Country: ...`).
     - Save output to `ClientInfoText`.
  3. Add **3 Assign activities** (or one **Multiple Assign**) using these **verified .NET Regex expressions** (immune to leading/trailing spaces, `\r\n`, and multi-word names):
     ```vb
     out_ClientID = System.Text.RegularExpressions.Regex.Match(ClientInfoText, "(?<=Client ID:\s*).*").Value.Trim
     out_ClientName = System.Text.RegularExpressions.Regex.Match(ClientInfoText, "(?<=Client Name:\s*).*").Value.Trim
     out_ClientCountry = System.Text.RegularExpressions.Regex.Match(ClientInfoText, "(?<=Client Country:\s*).*").Value.Trim
     ```
  4. **If** `String.IsNullOrWhiteSpace(out_ClientID) OrElse String.IsNullOrWhiteSpace(out_ClientName) OrElse String.IsNullOrWhiteSpace(out_ClientCountry)`:
     - **Throw:** `New SystemException("Failed to extract Client Information from text: " + ClientInfoText)`
  5. **Log Message** (`Info`): `"Extracted Client Info: " + out_ClientID + " | " + out_ClientName + " | " + out_ClientCountry`

#### 8. `System1\System1_NavigateTo_UpdateWorkItem.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_WIID` | In | `String` |
  | `in_System1_UpdateWorkItemURL` | In | `String` |
- **Steps:**
  1. **Use Application/Browser** (indicate ACME System 1 in Edge; `Open = Never`, `Close = Never`; title wildcard `ACME System 1*`).
  2. **Go To URL** activity:
     - **URL:** `in_System1_UpdateWorkItemURL + in_WIID`
     - *(Navigates directly to `https://acme-test.uipath.com/work-items/update/{WIID}` — completely avoids fragile popup-window selectors!)*
  3. **Check App State** (Target: `Add Comments:` textarea, timeout `10` seconds).

#### 9. `System1\System1_UpdateWorkItem.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_Comment` | In | `String` |
  | `in_Status` | In | `String` |
  | `in_WIID` | In | `String` |
- **Steps:**
  1. **Use Application/Browser** (indicate ACME Update Work Item page in Edge; `Open = Never`, `Close = Never`; URL wildcard `https://acme-test.uipath.com/work-items/update/*`).
  2. **Type Into** (Target: `Add Comments` textarea `<textarea id='newComment'>`):
     - **Text:** `in_Comment.Trim`
     - **EmptyFieldMode:** `MultiLine`
     - **InputMode:** `Simulate`
  3. **Select New Status (CRITICAL — Bootstrap Dropdown!):**
     - ACME's `New Status` control is a Bootstrap `selectpicker`, NOT a native `<select>`, so `Select Item` can fail. Use **2 Click activities** instead:
       - **Click #1:** Click the `New Status` dropdown button (`---` button).
       - **Click #2:** Click the option matching `in_Status` (`Completed`). Edit its Strict Selector so `aaname` uses the argument variable:
         ```xml
         <webctrl aaname='{{in_Status}}' tag='SPAN' />
         ```
         *(Or tag `'A'` depending on what UI Explorer highlights when the dropdown is expanded — test once in UI Explorer!)*
  4. **Click** the **Update Work Item** button (`<button id='buttonUpdate'>`).
  5. **Dismiss the JavaScript Alert Dialog** (`"Work Item was updated accordingly"`):
     - **Click** the **OK** button on the Edge alert dialog (if using Modern `Click`, indicate the native Edge `OK` button; set **InputMode = Hardware Events** or `SendWindowMessages` because `Simulate` cannot click browser-native JS alert dialogs!).
  6. **Log Message** (`Info`): `"Updated WIID " + in_WIID + " to Status=" + in_Status + " with Hash=" + in_Comment.Trim`

---

### Folder 3: `SHA1\`

#### 10. `SHA1\SHA1_Open.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_SHA1URL` | In | `String` |
- **Steps:**
  1. **Use Application/Browser** (Microsoft Edge):
     - **URL:** `in_SHA1URL`
     - **Open:** `IfNotOpen` | **Close:** `Never` | **WindowAttachMode:** `ApplicationInstance`

#### 11. `SHA1\SHA1_Close.xaml`
- **Arguments:** None
- **Steps:**
  1. **Use Application/Browser** (indicate the SHA1 generator tab/window in Edge):
     - **Open:** `Never` | **Close:** `Always`

#### 12. `SHA1\SHA1_ProcessHash.xaml`
- **Arguments:**
  | Name | Direction | Type |
  | :--- | :--- | :--- |
  | `in_HashFormula` | In | `String` |
  | `out_HashResult` | Out | `String` |
- **Steps:**
  1. **Use Application/Browser** (indicate the SHA1 generator webpage in Edge; `Open = Never`, `Close = Never`).
  2. **Type Into** (Target: SHA1 input box):
     - **Text:** `in_HashFormula`
     - **EmptyFieldMode:** `MultiLine` *(CRITICAL: clears the previous client's formula!)*
     - **InputMode:** `ChromiumAPI` or `HardwareEvents` *(some JS auto-hashing pages like CodeBeautify / emn178 rely on `input`/`keyup` events that `Simulate` can skip — test once to be sure the output updates!)*
  3. *(If your chosen SHA1 website has a "Generate" / "Hash" button, add a **Click** on it; if it hashes live as you type, add a `00:00:01` **Delay** so the DOM updates.)*
  4. **Read the Hash:**
     - Use **Get Attribute** on the output `<textarea>` / `<input>` with **Attribute = `"value"`** → save to `out_HashResult`. *(If the site renders the hash inside a `<span>` or `<div>` instead of `<textarea>`, use **Get Text**.)*
  5. **Assign:** `out_HashResult = out_HashResult.Trim`
  6. **Validation Check (Prevents Silent Wrong Submissions!):**
     - **If** `String.IsNullOrWhiteSpace(out_HashResult) OrElse out_HashResult.Length <> 40`:
       - **Throw:** `New SystemException("Invalid SHA-1 hash returned for formula '" + in_HashFormula + "': '" + out_HashResult + "'")`

---

## Part 5: Wire the REFramework Workflows

### 5.1 `Framework\InitAllApplications.xaml`
1. **Invoke Workflow File** → `System1\System1_Login.xaml`:
   - `in_System1URL = in_Config("System1_URL").ToString`
   - `in_System1Credential = in_Config("System1_Credential").ToString`
2. **Invoke Workflow File** → `SHA1\SHA1_Open.xaml`:
   - `in_SHA1URL = in_Config("SHA1_URL").ToString`

### 5.2 `Framework\CloseAllApplications.xaml`
1. **Invoke Workflow File** → `System1\System1_Close.xaml`
2. **Invoke Workflow File** → `SHA1\SHA1_Close.xaml`

### 5.3 `Framework\KillAllProcesses.xaml`
1. Add **Kill Process** activity:
   - **ProcessName:** `"msedge"`
   - **AppliesTo:** `OnlyCurrentUser`
   - **ContinueOnError:** `True` *(prevents failure if Edge is not running)*

### 5.4 `Framework\GetTransactionData.xaml`
- **Local Variable:** `dt_AllWorkItems` (`System.Data.DataTable`)
- **Step 1 — First Run Scraping & Filtering:**
  - Add **If**:
    ```vb
    in_TransactionNumber = 1 AndAlso io_dt_TransactionData Is Nothing
    ```
  - Inside **Then**:
    1. **Invoke Workflow File** → `System1\System1_NavigateTo_WorkItems.xaml`
    2. **Invoke Workflow File** → `System1\System1_Extract_WIsDataTable.xaml` (`out_DataTable = dt_AllWorkItems`)
    3. **Filter Data Table**:
       - **Input DataTable:** `dt_AllWorkItems`
       - **Output DataTable:** `io_dt_TransactionData`
       - **Filter Rows Mode:** `Keep`
       - Row 1: Column `"Type"` | Operation `=` | Value `"WI5"`
       - Row 2 (`AND`): Column `"Status"` | Operation `=` | Value `"Open"`
       - *(Using Filter Data Table instead of `.Select().CopyToDataTable()` safely returns an empty DataTable instead of throwing an error if 0 WI5 items exist — cleanly satisfying PDD Exception #2!)*
    4. **Log Message** (`Info`):
       ```vb
       "Total open WI5 Work Items to process: " + io_dt_TransactionData.Rows.Count.ToString
       ```
- **Step 2 — Assign Current TransactionItem (1-based to 0-based index!):**
  - Add **If**:
    ```vb
    io_dt_TransactionData IsNot Nothing AndAlso in_TransactionNumber <= io_dt_TransactionData.Rows.Count
    ```
  - Inside **Then**:
    ```vb
    out_TransactionItem = io_dt_TransactionData.Rows(in_TransactionNumber - 1)
    out_TransactionID = out_TransactionItem("WIID").ToString
    out_TransactionField1 = out_TransactionItem("Type").ToString
    out_TransactionField2 = out_TransactionItem("Status").ToString
    ```
  - Inside **Else**:
    ```vb
    out_TransactionItem = Nothing
    ```

### 5.5 `Framework\Process.xaml`
- **Local Variables:** `WIID`, `ClientID`, `ClientName`, `ClientCountry`, `HashFormula`, `HashResult` (all `String`)
- **Steps (Exact Order):**
  1. **Assign:**
     ```vb
     WIID = in_TransactionItem("WIID").ToString.Trim
     ```
  2. **Invoke Workflow File** → `System1\System1_NavigateTo_WIDetails.xaml`:
     - `in_WIID = WIID`
     - `in_System1_WorkItemURL = in_Config("System1_WorkItemURL").ToString`
  3. **Invoke Workflow File** → `System1\System1_Extract_ClientInformation.xaml`:
     - `out_ClientID = ClientID`
     - `out_ClientName = ClientName`
     - `out_ClientCountry = ClientCountry`
  4. **Assign (CRITICAL — NO SPACES AROUND HYPHENS!):**
     ```vb
     HashFormula = ClientID.Trim + "-" + ClientName.Trim + "-" + ClientCountry.Trim
     ```
  5. **Invoke Workflow File** → `SHA1\SHA1_ProcessHash.xaml`:
     - `in_HashFormula = HashFormula`
     - `out_HashResult = HashResult`
  6. **Invoke Workflow File** → `System1\System1_NavigateTo_UpdateWorkItem.xaml`:
     - `in_WIID = WIID`
     - `in_System1_UpdateWorkItemURL = in_Config("System1_UpdateWorkItemURL").ToString`
  7. **Invoke Workflow File** → `System1\System1_UpdateWorkItem.xaml`:
     - `in_Comment = HashResult.Trim`
     - `in_Status = "Completed"`
     - `in_WIID = WIID`

### 5.6 `Framework\SetTransactionStatus.xaml` (Unknown Exception Email per PDD 2.4)
Inside the **System Exception** branch, immediately after `Invoke TakeScreenshot workflow` (which outputs `ScreenshotPath`):
- Add **Invoke Workflow File** → `Common\SendEmail.xaml`:
  - `in_To = in_Config("ExceptionEmail_To").ToString`
  - `in_Subject = "System Exception - " + in_Config("logF_BusinessProcessName").ToString`
  - `in_Body = "An unexpected exception occurred on Transaction " + in_TransactionID + ": " + in_SystemException.Message`
  - `in_AttachmentPath = ScreenshotPath`

---

## Part 6: Testing, Self-Verification & Submission (Guarantee 100/100)

### 6.1 Unit Test Before Full Run
Test individually using **Debug File** (with temporary default values on `in_` arguments, then clear them afterward!):
1. Run `System1_Login.xaml` → confirms Edge opens and reaches Dashboard.
2. Run `System1_NavigateTo_WorkItems.xaml` + `System1_Extract_WIsDataTable.xaml` → confirm `out_DataTable.Rows.Count` is **~100+ rows** (NOT just 10 rows — if it's only 10, your pagination Next Button wasn't set!).
3. Run `System1_Extract_ClientInformation.xaml` on any WI5 page → inspect Output panel to verify **no extra spaces** in `ClientID`, `ClientName`, `ClientCountry`.
4. Run `SHA1_ProcessHash.xaml` with `"LU16557-Chancey Burchett-Romania"` → verify output is **exact**: `313b70954a939a34989afde24bfc2495c773facd`.

### 6.2 Full End-to-End Run
1. Make sure your ACME data is fresh (if you manually edited test items during debugging, click **User Options → Reset Test Data** on ACME System 1 first).
2. Close all Edge windows.
3. Open `Main.xaml` in UiPath Studio and click **Run** (`Ctrl + F5`).
4. Wait until the robot finishes all open `WI5` items (typically 10–15 items) and closes Edge cleanly.

### 6.3 Mandatory Pre-Submission Check on ACME System 1
1. Open Microsoft Edge → log in to `https://acme-test.uipath.com`.
2. Click **User Options** → **Check Training Assignments**.
3. Look at **Assignment 1 — Calculate Client Security Hash**:
   - **Total Items:** e.g. `14`
   - **Completed Items:** must equal Total Items (e.g. `14`)
   - **Correct Items:** must equal Total Items (e.g. `14`)
   - **Status:** **`Passed`**

> [!CAUTION]
> **DO NOT click "Reset Test Data" after your successful run!** The UiPath Academy grading bot queries your live ACME System 1 account after you upload your ZIP file. If you reset test data before grading completes, you will receive **0/100**.

### 6.4 Package & Upload to UiPath Academy
1. In File Explorer, navigate to your `Calculate_Client_Security_Hash` project folder.
2. Verify it contains: `project.json`, `Main.xaml`, `Data\Config.xlsx`, `Framework\`, `System1\`, `SHA1\`, `Common\`.
3. Right-click the project folder → **Compress to ZIP file** (`.zip`).
4. Go to UiPath Academy → **Calculate Client Security Hash** assignment page → upload the `.zip` file.
5. Wait a few minutes for the Academy evaluation robot to verify your ACME account and grant **100/100**.

---

## Top 5 Reasons Students Fail This Assignment (Already Solved Above)

| # | Common Mistake | How Our Solution Prevents It |
| :--- | :--- | :--- |
| 1 | Extra spaces in hash input (`ID - Name - Country` or trailing space) | `.Trim` + `.NET Regex` + strict `ClientID.Trim + "-" + ClientName.Trim + "-" + ClientCountry.Trim` |
| 2 | Only scraping Page 1 of Work Items (missing WI5 items on pages 2–10) | Pagination `Next Button` configured with `No limit` in `System1_Extract_WIsDataTable.xaml` |
| 3 | Clicking "Reset Test Data" after running the bot | Explicitly flagged — never reset until Academy grades your submission |
| 4 | Different email on ACME System 1 vs UiPath Academy | Checked in Step 1.1 before credential creation |
| 5 | Putting Credential Asset in `Assets` sheet of `Config.xlsx` | Stored in `Settings` sheet as `System1_Credential` and read via `Get Credential` |
