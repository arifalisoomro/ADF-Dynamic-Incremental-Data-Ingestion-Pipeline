# Dynamic Incremental Data Ingestion Pipeline – Azure Data Factory

## 📌 Overview

A production-ready, dynamic data ingestion pipeline built using **Azure Data Factory (ADF)** to support both **incremental** and **backdated data loading**.

The pipeline is parameterized to work with multiple source schemas and tables without creating separate pipelines for each dataset.

---

## 🏗️ Pipeline Architecture

```text
                         ┌──────────────────────┐
                         │    ADF Trigger       │
                         │  Scheduled Execution │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │ Dynamic Parameters   │
                         │ Schema / Table /     │
                         │ Load Configuration   │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Lookup Activity    │
                         │    Get Last CDC      │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Script Activity    │
                         │  Check New Records   │
                         │      COUNT()         │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │    If Condition      │
                         │   New Data Exists?   │
                         └───────┬───────┬──────┘
                                 │       │
                         YES     │       │     NO
                                 │       │
                                 ▼       ▼
                      ┌──────────────┐  ┌─────────┐
                      │ Copy Activity│  │   End   │
                      │ Load New Data│  └─────────┘
                      └───────┬──────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │   Script Activity    │
                    │   Get Maximum CDC    │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Update Watermark /   │
                    │    Last CDC JSON     │
                    └──────────┬───────────┘
                               │
                               ▼
                         Next Execution
````

### 🚨 Failure Monitoring

```text
                    ┌─────────────────────┐
                    │    ADF Pipeline     │
                    └──────────┬──────────┘
                               │
                         Pipeline Fails
                               │
                               ▼
                    ┌─────────────────────┐
                    │ Monitoring Pipeline │
                    │     (Scheduled)     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │   Azure Logic App   │
                    └──────────┬──────────┘
                               │
                               ▼
                         📧 Email Alert
```

### 🔄 Load Scenarios

```text
                    ┌─────────────────────┐
                    │   Data Ingestion    │
                    └──────────┬──────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
       ┌──────────────────┐        ┌──────────────────┐
       │ Incremental Load │        │  Backdated Load  │
       └────────┬─────────┘        └────────┬─────────┘
                │                           │
                ▼                           ▼
          Last CDC /                 User-Specified
           Watermark                    Date/Time
                │                           │
                └─────────────┬─────────────┘
                              ▼
                       Copy Required Data
```

---

## 🔄 Incremental Load Process

The pipeline uses a **CDC/watermark timestamp** to identify new or updated records.

1. **Lookup Activity** retrieves the last processed CDC timestamp.
2. **Script Activity** checks whether new records exist using a `COUNT()` query.
3. **If Condition** determines whether the pipeline should continue.
4. **Copy Activity** loads only the new or updated records.
5. **Script Activity** captures the maximum CDC timestamp from the newly loaded data.
6. The new CDC timestamp is stored in the **watermark JSON file** for the next execution.

This prevents unnecessary full-table loads and ensures that only required data is processed.

---

## 📅 Backdated Load

The pipeline also supports **backdated data loading**.

Users can specify a particular date/time from which data should be loaded instead of relying on the current CDC watermark.

This is useful for:

* Historical data loads
* Reprocessing missing data
* Data recovery scenarios

---

## ⚙️ Dynamic & Reusable Design

The pipeline uses **parameters** to dynamically select the source schema and table.

For example:

```text
Schema: dbo
Table: Customer
```

or:

```text
Schema: Sales
Table: Transactions
```

The same pipeline can process multiple datasets without creating separate pipelines for each table.

---

## 🚨 Failure Monitoring

A separate scheduled pipeline works with **Azure Logic Apps** to monitor pipeline failures.

```text
ADF Pipeline Failure
        ↓
Monitoring Pipeline
        ↓
Azure Logic App
        ↓
Email Notification
```

This provides immediate visibility into pipeline failures and reduces the need for manual monitoring.

---

## ⏰ Automation

The ingestion pipeline is configured with **ADF triggers** for automated execution according to the required schedule.

---

## ✨ Key Features

* 🔄 Incremental CDC/watermark-based loading
* 📅 Backdated data loading
* ⚙️ Dynamic and parameterized pipeline
* 🔍 Pre-load record validation
* 🔀 Conditional data processing
* 📊 Maximum CDC tracking
* 💾 Watermark state management
* ⏰ Automated pipeline scheduling
* 🚨 Failure email notifications
* ♻️ Reusable architecture for multiple tables

---

## 🛠️ Technologies Used

| Technology             | Purpose                                     |
| ---------------------- | ------------------------------------------- |
| **Azure Data Factory** | Pipeline orchestration & data ingestion     |
| **ADF Lookup**         | Retrieve last CDC timestamp                 |
| **ADF Script**         | Record validation & maximum CDC calculation |
| **ADF If Condition**   | Conditional execution                       |
| **ADF Copy Activity**  | Data movement                               |
| **ADF Parameters**     | Dynamic source/table selection              |
| **JSON**               | CDC/watermark state management              |
| **ADF Trigger**        | Pipeline scheduling                         |
| **Azure Logic Apps**   | Failure notifications                       |

---

## 🎯 Key Takeaway

This project demonstrates how **Azure Data Factory can be used to build a reusable, parameterized, and production-oriented data ingestion framework** rather than creating individual pipelines for every source table.

The solution combines **incremental loading, backdated ingestion, validation, parameterization, watermark management, automated scheduling, and failure monitoring** into a single reusable framework.

