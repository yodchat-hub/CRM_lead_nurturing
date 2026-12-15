# Lead Nurturing System — Architecture (UML)

> Generated from source code in this repo (as of 2026-12-08).
> Diagrams use [Mermaid](https://mermaid.js.org/) and render directly on GitHub / GitLab / Azure DevOps.

## Contents
- [1. Register](#1-register)
  - [1.1 Pull / Update batch (sequence)](#11-pull--update-batch-sequence)
  - [1.2 Email content & campaign draft (sequence)](#12-email-content--campaign-draft-sequence)
- [2. Non-register](#2-non-register)
  - [2.1 Ingestion & classification](#21-ingestion--classification)
  - [2.2 Event registry status (state)](#22-event-registry-status-state)
- [Appendix](#appendix)
  - [A. System overview](#a-system-overview)
  - [B. Daily jobs (activity)](#b-daily-jobs-activity)
  - [C. Group segmentation — Register (R-code)](#c-group-segmentation--register-r-code)
  - [D. Entity Relationship Diagram](#d-entity-relationship-diagram)
  - [E. Notebook inventory](#e-notebook-inventory)

---

## 1. Register

### 1.1 Pull / Update batch (sequence)

```mermaid
sequenceDiagram
    autonumber
    actor MKT as MKT user
    participant S1 as Sheet Step1 Pull_Lead
    participant AS as Apps Script
    participant N01 as 01_Update_Lead_Master
    participant N02 as 02_Pull_and_Create_List_in_Brevo
    participant LM as lead_master
    participant MV as MillionVerifier
    participant EV as email_validation
    participant BR as Brevo
    participant EL as email_log

    MKT->>S1: Fill Action, Target_Group, Target_Amount
    MKT->>S1: Click Run
    S1->>AS: rows where status is empty
    AS->>N01: trigger job
    N01->>N01: build Snapshot (segment R-code)
    N01->>LM: INSERT group_change, MERGE lead_master
    N01->>LM: deactivate merchants missing from source
    AS->>N02: ACTION, BATCH_NO, ROUND_NO, GROUP_LIMITS, ROW_INDICES
    N02->>S1: status = Processing

    alt ACTION = Pull New Batch
        N02->>LM: is_pulled = 0 AND is_active = 1
        N02->>N02: filter consent (term 5) then random sample per group
    else ACTION = Update
        N02->>EL: merchants of same phase/batch, round - 1
        N02->>N02: exclude redeemed, Disqualify, CP,<br/>hard_bounce / unsubscribe / complaint
    end

    N02->>EV: lookup already-validated emails
    N02->>MV: validate unseen emails only
    MV-->>N02: result / quality
    N02->>EV: save validation result

    loop each group
        N02->>BR: get or create folder Lead_Nurturing_Phase{P}_Batch{B}_Round{R}
        N02->>BR: create list P{P}_B{B}_G{group}_R{R} + import contacts
        BR-->>N02: succeeded / failed emails
    end

    N02->>EL: INSERT rows (sent_datetime = NULL)
    opt Pull New Batch and not IS_TEST
        N02->>LM: is_pulled = 1 (merchants with at least 1 imported email)
    end
    N02->>S1: Pulled_Amount, Contact_Amount, status, completed_at
```

### 1.2 Email content & campaign draft (sequence)

```mermaid
sequenceDiagram
    autonumber
    actor MKT as MKT user
    participant S2 as Sheet Step2 Email_Content
    participant N0B as 00_B_Setup_Email_Content
    participant EC as email_content
    participant N1B as 01_B_Setup_Email_Draft
    participant BR as Brevo

    Note over S2: id and email_content_code are written back by 02
    MKT->>S2: fill promocode, discount, knowledge,<br/>feature, seminar, package, link_to_body, template_id
    MKT->>S2: Click Update data
    S2->>N0B: trigger job (no params)
    N0B->>S2: read A:J
    N0B->>EC: check no existing code is missing from Sheet
    alt code missing
        N0B-->>S2: status = Error
    else ok
        N0B->>EC: MERGE insert-only (new codes)
        N0B->>S2: updated_at, status = Done
    end

    N1B->>EC: email_content_code, template_id
    N1B->>BR: load lists + existing campaigns
    loop each code with template_id and no campaign yet
        N1B->>BR: get template subject
        N1B->>BR: create campaign draft (list name = code)
    end
```

---

## 2. Non-register

### 2.1 Ingestion & classification

Format: `N` + response + `0` + campaign + `0` + age — e.g. `N50714`

```mermaid
flowchart TD
    subgraph RAW["Raw sources (campaign code)"]
        CAL["Calendly API (4)"]
        SAE["Share and Earn (5)"]
        BIZ["Bizsphere (6)"]
        SBD["Seminar BD (7)"]
        POT["PEAK on Tour KKU (8)"]
        AFP["Seminar AFP (9)"]
    end

    RAW --> BRZ[("non_register_bronze.*<br/>raw, duplicates allowed")]
    BRZ --> REGY["crm_event_registry<br/>discover event_id → PENDING"]
    REGY --> CLEAN["Clean pending events<br/>lower email, phone → 0xxxxxxxxx,<br/>drop test / internal"]
    CLEAN --> NEWID["New email → non_register<br/>user_id = negative sequence"]
    NEWID --> INFO[("non_register_info<br/>replaceWhere event_id IN pending")]
    INFO --> MATCH{"Match merchant<br/>email+phone, else email"}

    MATCH -- "no merchant" --> NONAD["NON_AD"]
    MATCH -- "merchant" --> P30{"paid in last 30 days?"}
    P30 -- yes --> PAID["PAID"]
    P30 -- no --> AGE{"merchant created > 90 days?"}
    AGE -- yes --> NONAD2["NON_AD<br/>(has merchant → group 0, is_active 0)"]
    AGE -- no --> PAIDAD["PAID_AD"]

    NONAD --> GRP["group = N + (5 low / 6 high response)<br/>+ 0 + campaign + 0 + age bucket<br/>age: 1 ≤15 · 2 ≤30 · 3 ≤45 · 4 ≤60 · 5 ≤180 · 6 >180"]
    GRP --> MST[("non_register (silver)<br/>+ non_register_change_log")]
    PAIDAD --> SHEET[("Sheet 'Weekly' → SDR call<br/>master admin, last activity, last package")]
```

Campaign attribution: first registration within 180 days of run date; otherwise the most recent one.

### 2.2 Event registry status (state)

```mermaid
stateDiagram-v2
    [*] --> PENDING: new event_id found in bronze
    PENDING --> PROCESSING: run (incremental / refresh)
    FAILED --> PROCESSING: retry next run
    PROCESSING --> SUCCESS: classified + sheet written<br/>(row / non_ad / paid_ad / paid counts)
    PROCESSING --> FAILED: exception (last_error)
    SUCCESS --> [*]
```

`run_mode`: `incremental` (default, pending events only) / `refresh` (recompute all users, used before pulling to Brevo).

---

## Appendix

### A. System overview

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        DEVDB[("bi_bronze.bi_db<br/>merchant / userprofile /<br/>peakpayment / activitylog /<br/>userprofile_consent")]
        EVT["Events<br/>Calendly API / Seminar BD /<br/>Seminar AFP / PEAK on Tour /<br/>Share and Earn / Bizsphere"]
    end

    subgraph UI["Google Sheets (user portal)"]
        S1["Step1 Pull_Lead"]
        S2["Step2 Email_Content"]
        EG["Event ID Generator /<br/>Seminar Request Portal"]
    end

    subgraph DBX["Azure Databricks — catalog lead_nurturing"]
        REG["Register pipeline<br/>01_Update_Lead_Master<br/>02_Pull_and_Create_List_in_Brevo"]
        NREG["Non-register pipeline<br/>raw ingest → bronze<br/>01_update_non_register → silver"]
        DAILY["Daily jobs<br/>00_C / 00_D / 00_E / 00_F"]
    end

    subgraph EXT["External services"]
        MV["MillionVerifier"]
        BREVO["Brevo<br/>lists / campaigns / stats"]
    end

    subgraph OUT["Outputs"]
        RPT["Report Performance (Sheet)"]
        SDR["Paid-Ad leads sheet → SDR"]
    end

    DEVDB --> REG
    DEVDB --> NREG
    EVT --> NREG
    EG --> NREG
    S1 -- "Apps Script → job params" --> REG
    S2 -- "Apps Script" --> DAILY
    REG -- "validate email" --> MV
    REG -- "create list + import contacts" --> BREVO
    BREVO -- "campaignStats" --> DAILY
    DAILY --> RPT
    DAILY -- "delete old lists" --> BREVO
    NREG --> SDR
    REG -. "write status back" .-> S1
```

### B. Daily jobs (activity)

```mermaid
flowchart TD
    START([Daily schedule]) --> C

    C["00_C_Redeem_Log<br/>payment promocode = email_content.promocode<br/>→ append redeem_log<br/>(used_code_* + actual_sent_*)"]
    C --> D

    D["00_D_Email_Performance<br/>Brevo campaigns sent within 90 days<br/>→ contacts/{email}/campaignStats per email"]
    D --> D1["MERGE email_performance<br/>events: sent, delivered, open, click,<br/>hard_bounce, soft_bounce, unsubscribe, complaint"]
    D1 --> D2["UPDATE email_log.sent_datetime<br/>(from 'sent' event)"]
    D2 --> E

    E["00_E_Report_Performance<br/>group by content_code × group × batch × round<br/>unique sent / delivered / open / click / redeem<br/>% = ÷ delivered"]
    E --> RPT[("Sheet: Report Performance")]

    E --> F["00_F_Brevo_List_Cleanup<br/>last_sent_date + 14 < today<br/>→ delete Brevo list (limit 300 lists)"]
    F --> END([Done])
```

### C. Group segmentation — Register (R-code)

Format: `R` + d1 d2 d3 d4 d5 — e.g. `R11114`

```mermaid
flowchart TD
    M["merchant (1 superuser : 1 merchant,<br/>not deleted, not sample)"] --> Q{is_qualify?}
    Q -- "no<br/>(test/demo name, AFP, internal email,<br/>Accountant / Accounting Firm / Student)" --> DQ["Disqualify<br/>is_active = 0"]
    Q -- yes --> CPQ{paid_status = CP?}
    CPQ -- yes --> CP["CP<br/>is_active = 0"]
    CPQ -- no --> R["R + d1 d2 d3 d4 d5<br/>is_active = 1"]

    R --> D1["d1 used × response (last 10 days)<br/>1 low/low · 2 low used/high resp<br/>3 high used/low resp · 4 high/high"]
    R --> D2["d2 paid status<br/>1 NP · 2 EP"]
    R --> D3["d3 campaign<br/>1 UOB · 2 other referral · 3 ORG"]
    R --> D4["d4 annual pay (365 days)<br/>1 = 0 · 2 ≤ 2,500 · 3 > 2,500"]
    R --> D5["d5 merchant age (days)<br/>1 0-3 · 2 4-30 · 3 31-60 · 4 61-90<br/>S 91-150 · M 151-365 · 9 > 365"]
```

| Flag | Rule |
|---|---|
| `high_used` | superuser activity log ≥ 2 in last 10 days |
| `high_response` | any `open` event in last 10 days |
| Most active user | max activity log count in last 90 days (internal emails excluded) |

### D. Entity Relationship Diagram

```mermaid
erDiagram
    lead_master ||--o{ group_change : "merchant_id"
    lead_master ||--o{ email_log : "merchant_id / user_id"
    lead_master ||--o{ redeem_log : "merchant_id"
    email_content ||--o{ email_log : "email_content_code"
    email_log ||--o{ email_performance : "id = email_log_id"
    email_validation ||--o{ email_log : "email"
    non_register ||--o{ non_register_info : "user_id"
    non_register ||--o{ non_register_change_log : "user_id"
    crm_event_registry ||--o{ non_register_info : "event_id"
    non_register ||--o{ email_log : "user_id (planned)"

    lead_master {
        int id PK
        int superuser_id
        int mostactiveuser_id
        int merchant_id
        date merchant_create_date
        string superuser_email
        string mostactiveuser_email
        int is_qualify
        int is_active
        int campaign "1 UOB, 2 referral, 3 ORG"
        string paid_status "NP, EP, CP"
        double total_annual_pay
        int high_used
        int high_response
        string group "R-code, Disqualify, CP"
        int is_pulled
    }
    group_change {
        int id PK
        int superuser_id
        int merchant_id FK
        date change_date
        string previous_group
        string new_group
    }
    redeem_log {
        int id PK
        int merchant_id FK
        int superuser_id
        string superuser_email
        int user_payment_id
        string user_payment_email
        int payment_id
        date payment_date
        string used_promocode
        int package_month
        string package_name
        int campaign_id
        string used_code_group
        int used_code_batch
        int used_code_round
        string actual_sent_group
        int actual_sent_batch
        int actual_sent_round
    }
    email_log {
        int id PK
        int user_id FK
        int merchant_id FK
        int lead_source_type "1 register, 2 non-register"
        string email
        int user_type "1 superuser, 2 most active"
        int phase
        string sent_group
        int sent_batch
        int sent_round
        timestamp sent_datetime
        string email_content_code FK
    }
    email_content {
        int id PK
        string email_content_code UK
        int template_id
        string promocode
        string discount
        string knowledge
        string feature
        string seminar
        string package
        string link_to_body
        timestamp updated_at
    }
    email_performance {
        int id PK
        int email_log_id FK
        string event
        int count
        timestamp event_datetime
    }
    email_validation {
        int id PK
        string email UK
        int result "1 ok, 2 invalid, 3 disposable, 4 catch_all, 5 unknown"
        int quality "1 good, 2 bad, 3 risky"
        string subresult
        int is_free
        int is_role
        timestamp validated_at
        int is_email_eligible
    }
    non_register {
        int user_id PK "negative sequence"
        string email UK
        tinyint campaign "4-9"
        tinyint high_response
        tinyint is_active
        string group "N-code or 0"
        tinyint lead_type "0 NON_AD, 1 PAID_AD, 2 PAID"
        tinyint is_pulled
    }
    non_register_info {
        bigint id PK
        int user_id FK
        string name
        string phone
        string company_name
        int event_id FK
        tinyint hotness
        timestamp created_at
        tinyint positionId
        tinyint campaign
    }
    non_register_change_log {
        bigint id PK
        int user_id FK
        timestamp change_datetime
        string previous_group
        string new_group
        tinyint previous_campaign
        tinyint new_campaign
    }
    crm_event_registry {
        string source_table
        int event_id
        timestamp registered_at
        timestamp processed_at
        string status
        bigint row_count
        bigint non_ad_count
        bigint paid_ad_count
        bigint paid_count
        string last_error
    }
```

Schemas: `lead_master`, `group_change`, `redeem_log` → `lead_nurturing.master`;
`email_*` → `lead_nurturing.email`;
`non_register*`, `crm_event_registry` → `lead_nurturing.non_register_silver`.
Bronze tables (`lead_nurturing.non_register_bronze.<source>`) share columns
`created_at, company_name, name, phone, email, positionId, campaign, event_id, hotness`.

### E. Notebook inventory

| Notebook | Trigger | Reads | Writes |
|---|---|---|---|
| `00_A_Setup_Lead_Nurturing` | one-time | bi_db | create tables, initial `lead_master` |
| `00_B_Setup_Email_Content` | Sheet Step2 button | Sheet Step2 | `email_content` (insert-only) |
| `01_B_Setup_Email_Draft` | manual | `email_content` | Brevo campaign drafts |
| `01_Update_Lead_Master` | before every pull | bi_db, `email_performance` | `lead_master`, `group_change` |
| `02_Pull_and_Create_List_in_Brevo` | Sheet Step1 button | `lead_master`, consent, `email_log` | Brevo lists, `email_validation`, `email_log`, Sheet |
| `00_C_Redeem_Log` | daily | payment, `email_content`, `email_log` | `redeem_log` |
| `00_D_Email_Performance` | daily | Brevo API | `email_performance`, `email_log.sent_datetime` |
| `00_E_Report_Performance` | daily | `email_*`, `redeem_log` | Sheet Report Performance |
| `00_F_Brevo_List_Cleanup` | daily | `email_log` | delete Brevo lists |
| `Non register/Automation raw *`, `Calendly API`, `raw Share and Earn + Bizsphere` | portal / schedule / one-time | Sheets, Calendly API | `non_register_bronze.*` |
| `Non register/[new] 01_update_non_register` | after bronze ingest (`incremental`) / before pull (`refresh`) | bronze, bi_db, `email_performance` | `non_register`, `non_register_info`, `crm_event_registry`, change log, SDR Sheet |
