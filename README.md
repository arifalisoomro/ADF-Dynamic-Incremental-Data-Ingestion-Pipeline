# Dynamic Incremental Data Ingestion Pipeline – Azure Data Factory

## 📌 Overview

A production-ready, dynamic data ingestion pipeline built using **Azure Data Factory (ADF)** to support both **incremental** and **backdated data loading**.

The pipeline is parameterized to work with multiple source schemas and tables without creating separate pipelines for each dataset.

---

## 🏗️ Pipeline Architecture

![ADF Pipeline](screenshots/pipeline-overview.png)

### Workflow

```text
Get Last CDC
     ↓
Check for New Records
     ↓
New Data Available?
   ↙          ↘
 No           Yes
 ↓             ↓
 End       Copy Data
              ↓
         Get Maximum CDC
              ↓
       Update Last CDC
