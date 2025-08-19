# TAS Framework Lite - Wiki

Welcome to the **TAS Framework Lite Wiki**.  
This document provides in-depth explanations of all concepts, features, and configurations described in the framework documentation.

---

## 📖 Table of Contents

1. [Test Case Files](#test-case-files)
2. [Driver Resolution](#driver-resolution)
3. [REST Drivers](#rest-drivers)
4. [Test Management Integrations](#test-management-integrations)
5. [Reporting](#reporting)
6. [Logging](#logging)
7. [Screenshots](#screenshots)
8. [Proxy Settings](#proxy-settings)
9. [Enumerations](#enumerations)
10. [Configuration Files](#configuration-files)

---

## Test Case Files

- Test cases are defined as JSON with extension `.tas` (Test Automation Script).  
- Framework plugin supports schema validation and auto-completion.

**Attributes:**
- `meta`: Meta tags for filtering (mandatory).
- `name`: Unique test case name (mandatory).
- `description`: Text description (mandatory).
- `type`: Defines test type → selects driver automatically (mandatory).  
  Supported: `app`, `web_app`, `web_app_remote`, `mobile_app`, `mobile_web_app`, `mobile_ios`, `mobile_android`, `rest`
- `testCaseId`: Original test management ID (mandatory).
- `testCaseIdMap`: Mapping IDs across platforms (optional).
- `requirement`: Reference to requirement ID or link (optional).
- `screenshotLevel`: Controls screenshot capture level (`ERROR` / `SUCCESS`) (mandatory).
- `testDataRef`: Reference to test data file (mandatory).
- `conditions`: Support for multi-line test data initialization (optional).
- `steps`: List of test steps, each with attributes like `name`, `testObject`, `stopOnError`, `retry`, `comment`, `takeScreenshot`.

**Example:**  
```json
{
  "meta": ["@all", "@smoke"],
  "name": "My Homepage",
  "description": "Smoke test",
  "type": "web_app",
  "testCaseId": "BANK-123",
  "screenshotLevel": "ERROR",
  "testDataRef": "File:data.json",
  "startURL": "https://www.my.ch",
  "steps": [
    { "name": "Click Menu", "testObject": "Homepage Page" },
    { "name": "Insert Name", "testObject": "Homepage Page", "using": "zip", "takeScreenshot": true }
  ]
}
```

---

## Driver Resolution

- Framework selects driver automatically based on test type in `.tas` file.
- Supports:
  - **Selenium (Selenide)** for Web
  - **Playwright** for Web
  - **Appium** for iOS/Android
- Automatic driver download & version check:
  - Strategy: `AUTO`, `AzureDevOps`, `SharedFile`, `Online`
  - Config via `driverDownloadConfig.json`
- Remote and mobile drivers initialized via `driverConfig/*.json`

**Example config (`driverDownloadConfig.json`):**
```json
{
  "platform": "linux64",
  "installBrowser": false,
  "browser": "chrome",
  "downloadLink": "https://storage.googleapis.com/chrome-for-testing-public/",
  "lastKnownGoodVersions": "https://googlechromelabs.github.io/chrome-for-testing/last-known-good-versions.json",
  "azureDevOpsLink": "Git - Framework/Drivers/",
  "sharedFileLink": "shared/drivers.zip",
  "proxyHost": "",
  "proxyPort": ""
}
```

---

## REST Drivers

### SimpleRestDriver
- Direct Jakarta-based client for REST calls.
- Supports GET, POST, PUT, DELETE, PATCH.
- Configurable headers, parameters, authentication.

**Example:**
```java
SimpleRestDriver driver = new SimpleRestDriver();
driver.setBearerToken("token");
Response resp = driver.get("https://api.domain.com/data");
Assertion.assertEquals(200, driver.getStatus(resp));
```

### RestDriver
- Extends `SimpleRestDriver` with config files and proxy auto-detection.
- Configurable via `RestConfig.json`.

**RestConfig.json**
```json
{ "user": "", "password": "", "host": "", "pat": "" }
```

### RestDriverProvider
- Provides initialized `RestDriver` with host + credentials.

### RestClientBase
- Base class for specific connectors (JiraClient, TFSClient).

---

## Test Management Integrations

### Azure DevOps
- Requires `azureDevOpsConfig.json` + `azureDevOpsExecution.json`.
- Supports:
  - Full run of plan/suite
  - Retest of failed test cases
  - Selected test cases by ID
- Sync enabled via `TestCaseRunner` setup.

### JIRA / Xray
- Configured via `jiraConfig.json` and `jiraExecutionConfig.json`.
- Requires Atlassian `JIRA_CLIENT_ID` + `JIRA_CLIENT_SECRET` as environment variables.
- Supports test execution, result import, evidence sync.

### Microfocus QC
- Connector via `qcConfig.json`.
- Supports test case creation, test set management, run execution, result sync.

---

## Reporting

- Integrated with **Allure** report framework.
- Framework generates JSON results → Allure aggregates to HTML reports.
- Reports include:
  - **Overview**: general stats
  - **Suites**: project-based structure
  - **Statuses**: Passed, Failed, Skipped, Broken
  - **Parameters & Links**: test data + external IDs (JIRA, Azure, QC)
- Error handling mapped to Allure statuses via exceptions:
  - `TestDataLoadException` → Skipped
  - `TestStoppedException` → configurable status

---

## Logging

- Based on **Log4j2** with dynamic appenders.
- Central logger: `SystemLogger`
- Supports `info`, `debug`, `warn`, `error`, `trace`, `logStepInfo`.
- Assertions extended:
  - `Assertion.assessTrue()` allows marking step as Broken (KnownIssue).

**Example:**
```java
@TestStep(name = "Search Text", using = "searchText")
public void searchText(String text) {
    logStepInfo("Entering text...");
    searchField.sendKeys(text);
    Assertion.assessTrue("Field should be visible", searchField.isDisplayed());
}
```

---

## Screenshots

- Configurable per test case or globally via `screenshotLevel`:
  - `ERROR`: capture on failure
  - `SUCCESS`: capture on success
- Override possible per step.
- Full page capture supported via CDP (`setCDPEnabled(true)`).

---

## Proxy Settings

- Defined in `proxyConfig.json`:
```json
{
  "proxyHost": "proxy.domain.ch",
  "proxyPort": "3123",
  "proxyUser": "",
  "proxyPass": "",
  "proxyExclude": ["my.ch", "internal.net"]
}
```

---

## Enumerations

Framework provides enums for safe configuration:
- **Test Types:** APP, WEB_APP, MOBILE_IOS, MOBILE_ANDROID, MOBILE_APP, REST
- **Statuses:** PASS, FAIL, SKIPPED, BROKEN, NO_RUN, COMPLETE, NOT_COMPLETE
- **Browsers:** CHROME, EDGE, FIREFOX, CHROMIUM
- **WebDrivers:** CHROME, EDGE, PLAYWRIGHT
- **File Formats:** JSON, XLS, XLSX, CSV, SQL
- **Image Formats:** JPG, PNG
- **DownloadStrategy:** AUTO, AZURE_DEV_OPS, ONLINE, SHARED_FILE

---

## Configuration Files

- **driverDownloadConfig.json** → controls driver download
- **proxyConfig.json** → proxy settings
- **azureDevOpsConfig.json** / **azureDevOpsExecution.json**
- **jiraConfig.json** / **jiraExecutionConfig.json**
- **qcConfig.json**
- **driverConfig/*.json** → remote/mobile driver definitions

---

## Summary

TAS Framework Lite provides:
- Unified JSON-based test definitions
- Multi-driver support (Web, Mobile, API)
- REST client utilities
- External integrations (Azure DevOps, JIRA, QC)
- Logging, reporting, screenshots, proxy handling
- Extensible architecture with enumerations & config files

It is a pragmatic solution for **enterprise-grade test automation** with strong integration to CI/CD pipelines and test management platforms.

