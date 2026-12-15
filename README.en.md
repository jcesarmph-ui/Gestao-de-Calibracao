<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.md">
    <img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/>
  </a>
</p>

---

<img width="100%" src="docs/img/gc_en_hero.svg" alt="Calibration Management"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Schedule+for+every+instrument%3BEach+point+evaluated+with+its+uncertainty%3BTrend+chart+and+indicators%3BNetwork+use+with+an+edit+lock" alt=""/>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=python&logoColor=white" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/openpyxl-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="openpyxl"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/PyInstaller-.exe-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="PyInstaller"/>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/area-quality_management-blue?style=flat-square" alt="Area"/>
  <img src="https://img.shields.io/badge/type-desktop_application-orange?style=flat-square" alt="Type"/>
  <img src="https://img.shields.io/badge/tests-pytest_(410)-brightgreen?style=flat-square" alt="Tests"/>
  <img src="https://img.shields.io/badge/app_language-Portuguese-green?style=flat-square" alt="App language"/>
  <img src="https://img.shields.io/badge/version-1.4.1_in_use-success?style=flat-square" alt="Version"/>
  <img src="https://img.shields.io/badge/prototype-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Prototype"/>
</p>

<p align="center">
  Desktop application that replaced a calibration schedule spreadsheet with a complete system: registry of
  instruments and plans, calibration records with automatic evaluation based on measurement uncertainty,
  monthly schedule, trend chart, PDF certificates, KPI dashboard, automatic monthly reports, light and dark mode
  and simultaneous use from a network folder.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-in-numbers">In numbers</a> •
  <a href="#-screens">Screens</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-the-result-is-evaluated">How it works</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-data-model">Data model</a> •
  <a href="#️-how-it-was-built">Development</a> •
  <a href="#-from-prototype-to-final-program">History</a> •
  <a href="#-repository-structure">Structure</a>
</p>

---

<img width="100%" src="docs/img/gc_en_sec_1.svg" alt=""/>

## 📌 Overview

The **Calibration Management System** structures and simplifies the management of measuring instrument
calibrations, replacing a workflow based on **huge spreadsheets** with a desktop application backed by structured
storage, now **in use at the company**.

The application centralizes technical information and operational records, making it easier to look up
equipment, organize calibration plans and follow the history.

The project applies concepts of software development, data modeling, automation of administrative processes and
continuous improvement in a **quality management** setting.

> [!NOTE]
> The application interface is in Portuguese, since it is used by a Brazilian company. Interface labels appear in
> bold below, translated.

| ❌ Problem | 💡 Solution | ✅ Result |
|---|---|---|
| Schedule kept in a **huge spreadsheet**, with one tab per instrument, slow and freezing from too many tabs and formulas. | **Desktop application** (PySide6 + SQLite) with the data imported from the spreadsheet, without changing it. | **2.4 MB** database even with 20 years of simulated use; schedule calculated in **0.014 s**. |
| Manual evaluation of each point, prone to forgetting the **measurement uncertainty (U)**. | **Automatic** result while typing, always including U; without U, saving is blocked. | No point approved "by rounding": the whole `value ± U` range must fit within the tolerance. |
| Due dates hard to see. | **Monthly schedule**, panels at the top, projection of future months and estimated cost. | Overdue and pending items for the month visible as soon as the program opens. |
| Spreadsheet opened by several people at the same time, with no server. | **Edit lock** in a network folder: one person edits, the others view and can request their turn. | Safe use from more than one computer, without a server or IT. |
| Old program (Streamlit prototype) started a local server and a browser; through the `.exe` it took 10–15 s. | Lightweight `.exe` on the network that copies the program to the PC once per version. | Opens in **~2 s** over the network; updating = replacing a folder. |
| Certificates kept in a **physical paper folder**. | **Certificate PDF** attached to each calibration and a **Certificates** tab. | Certificate opened with **one click**, checked against tampering (SHA-256). |
| No view of **costs and deadlines**; reports put together by hand. | **KPI dashboard** built by the user + **monthly PDF report**, saved automatically. | Cost, deadlines and instruments **closest to the limit** on one screen; report ready on the 1st day of the month. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Calibration Management))
    Instruments
      Registration and editing
      Status and history
      Spare and indicative-only flags
    Plans and points
      Numeric
      Max/min limit
      Class
      Criterion and visual check
      Uncertainty U
    Calibrations
      Automatic evaluation with U
      Final verdict
      Correction with audit trail
      Trend chart
    Schedule
      Overdue
      Current and next month
      Any month and projection
      Estimated cost
    Network
      Edit lock
      View mode
      Daily backup
      Copy protection
    Recycle bin
      Soft delete
      Safe restore
      Protected permanent delete
    Certificates
      PDF per calibration
      Tamper check
    KPIs and reports
      User-built dashboard
      Monthly and yearly PDF report
      Saved automatically
    Appearance
      Light and dark mode
      Material Symbols icons
```

### 🎯 Goals

| | Goal |
|---|---|
| 💻 | Digitize calibration management. |
| 🗂️ | Organize the registry of equipment and their types. |
| 📐 | Structure calibration plans and points. |
| 🕓 | Centralize calibration records and history. |
| 🔎 | Make it easier to look up and maintain the information. |
| 📉 | Reduce reliance on huge spreadsheets and manual operations. |
| 🔗 | Improve the organization and traceability of technical information. |

---

<img width="100%" src="docs/img/gc_en_sec_2.svg" alt=""/>

## ⏱️ Impact: Before × After

| Task | ⏳ Before | ⚡ After | 📉 Gain |
|---|---|---|---|
| Each use of the calibration control (depending on the reason: look up, record, check) | 5 to 15 min in the spreadsheet | 1 to 2 min in the program | ≈ **85%** less time (average ~10 min down to ~1.5 min) |

> [!NOTE]
> Times are **estimated averages** per task.

---

<img width="100%" src="docs/img/gc_en_sec_3.svg" alt=""/>

## 📊 In numbers

<table>
<tr><td width="25%"><img src="docs/img/gc_en_card_1.svg" alt="413 automated tests"/></td><td width="25%"><img src="docs/img/gc_en_card_2.svg" alt="~11,000 lines"/></td><td width="25%"><img src="docs/img/gc_en_card_3.svg" alt="23 pull requests"/></td><td width="25%"><img src="docs/img/gc_en_card_4.svg" alt="6 versions delivered"/></td></tr>
<tr><td width="25%"><img src="docs/img/gc_en_card_5.svg" alt="3 architecture decisions"/></td><td width="25%"><img src="docs/img/gc_en_card_6.svg" alt="9 database schema versions"/></td><td width="25%"><img src="docs/img/gc_en_card_7.svg" alt="~2s to open over the network |"/></td><td width="25%"><img src="docs/img/gc_en_card_8.svg" alt="2.4 MB"/></td></tr>
</table>

<details>
<summary><b>📋 See all numbers with explanations</b></summary>

| | Number | What it means |
|---|---|---|
| 🧪 | **413 automated tests** | Rules, database, importer and screens tested with fictitious data (pytest; screens in *offscreen* mode). |
| 🐍 | **~11,000 lines** of code + **~5,100** of tests | Final program written from scratch, in layers. |
| 🔀 | **23 pull requests** in **6 phases** + 5 improvement releases | Each phase on its own branch, reviewed and approved before merging. |
| 🏷️ | **6 versions delivered** (`v1.0.0` to `v1.4.0`) | Semantic versioning, version visible on screen. |
| 📝 | **3 architecture decisions** (ADRs) | Switch to PySide6, network edit lock, official database location. |
| 🗄️ | **9 database schema versions** | Automatic upgrade of the old database, without losing data. |
| ⚡ | **~2 s** to open over the network | Previously 10–15 s. |
| 💾 | **2.4 MB** with 20 simulated years | 2,000 calibrations; schedule in 0.014 s. |

</details>

<img width="100%" src="docs/img/gc_en_sec_4.svg" alt=""/>

## 📸 Screens

> Images generated with a **fictitious database** (instruments, locations, manufacturers and people made up), with
> no real information. Half in **dark mode** and half in **light mode**: each person chooses theirs in the program.

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_1.svg" alt="Calibration schedule"/><br/>
  <img width="100%" src="docs/telas/01_cronograma.png" alt="Calibration schedule"/><br/>
  <sub><i>Home screen: the month's indicators and the schedule of every instrument, with each one's status (up to date, pending, overdue) and the reason for any delay.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_2.svg" alt="Instrument registry"/><br/>
  <img width="100%" src="docs/telas/02_instrumentos.png" alt="Instrument registry"/><br/>
  <sub><i>Registry: list with filters, instrument record and calibration plan (light mode).</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_3.svg" alt="Calibration record"/><br/>
  <img width="100%" src="docs/telas/03_nova_calibracao.png" alt="Calibration record"/><br/>
  <sub><i>New calibration: each point is evaluated in real time, taking the uncertainty (U) into account; point 4 fails because the measured range ± U goes beyond the tolerance.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_4.svg" alt="Trend chart"/><br/>
  <img width="100%" src="docs/telas/04_grafico_tendencia.png" alt="Trend chart"/><br/>
  <sub><i>Trend chart: deviation of each point across calibrations, with the uncertainty bar and the tolerance lines (light mode).</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_5.svg" alt="Edit lock between computers"/><br/>
  <img width="100%" src="docs/telas/05_pedido_de_edicao.png" alt="Edit lock between computers"/><br/>
  <sub><i>Network use: whoever opens first edits; another computer enters view mode and can request editing.</i></sub>
</p>

<details>
<summary><b>🖼️ 2 more screens in large size</b></summary>

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_6.svg" alt="KPI dashboard in light mode"/><br/>
  <img width="100%" src="docs/telas/06_indicadores_modo_claro.png" alt="KPI dashboard in light mode"/><br/>
  <sub><i>Version 1.2.0: KPI dashboard built by the user (cost, deadlines, laboratories, instruments closest to the limit), here in light mode; each person chooses light or dark.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/gc_en_tela_7.svg" alt="Monthly PDF report"/><br/>
  <img width="100%" src="docs/telas/07_relatorio_mensal.png" alt="Monthly PDF report"/><br/>
  <sub><i>Final monthly report in PDF, created and saved automatically on the first day of the following month: figures, dashboard charts, the month's calibrations and EXCEPTIONS (delays, overdue items, failed instruments).</i></sub>
</p>

</details>



<img width="100%" src="docs/img/gc_en_sec_5.svg" alt=""/>

## ✨ Features

<table>
  <tr>
    <td valign="top" width="33%">

**🔧 Instruments and plans**

- Registration, editing and deactivation of instruments, with filters by status, type and location.
- Status (**in use** / **deactivated**) with a history of dates and reasons.
- **Spare** and **Indicative only** flags, with the colors of the physical labels.
- Plans with **numeric, limit, class, criterion and visual check** points.
- Viewing × editing kept separate: nothing changes without clicking **EDIT**.

</td>
    <td valign="top" width="33%">

**📏 Calibrations**

- Recording with each point's result **while typing**, taking the uncertainty (U) into account.
- **Found deviation** and **final deviation** (deviation ± U) columns.
- **Final verdict** from the reviewer, which changes the instrument's status.
- **Correction** of a saved calibration, recording who, when and what changed.
- 🤖 **Fill in the points with AI**: the [AI Certificate Reader](https://github.com/jcesarmph-ui/Leitor-de-Certificados-IA) reads the certificate PDF and fills in the points automatically; the PDF comes out stamped and with a **digital signature** (tamper seal). The user checks and saves.
- **Trend chart** with all points or one at a time, exportable as PNG.

</td>
    <td valign="top" width="33%">

**📅 Schedule and network**

- **Monthly** schedule: overdue, pending, done and upcoming.
- Any month, with **projection** by calibration interval and **estimated cost**.
- **Reason for delay**, recorded without fuss.
- **Edit lock** for several computers, **view mode** and edit requests.
- **Daily backup**, database copy protection and **Recycle bin**.

</td>
  </tr>
  <tr>
    <td valign="top" width="33%">

**📄 Certificates**

- **Certificate PDF** attached to the calibration (optional, one per calibration, replaceable).
- **Certificates** tab: code, certificate number and date; opens with one click.
- PDF **checked against tampering**: if the file is changed, a warning appears.

</td>
    <td valign="top" width="33%">

**📊 KPIs and reports**

- **User-built dashboard**, like a BI tool: choose what to see, how to group it and the chart type.
- Cost for the month, 12 months and average, **% on time**, cost per laboratory, **closest to the limit**.
- **Monthly PDF report** (figures, charts, calibrations and EXCEPTIONS), saved automatically.
- **Yearly report** with the dashboard's figures and charts.

</td>
    <td valign="top" width="33%">

**🎨 Registry and appearance**

- **Light and dark mode**, chosen by each person and switched in real time.
- Type and location **with suggestions** (case- and accent-insensitive): no duplicate names.
- Code with the **next number** for the prefix (PAQ-018 → PAQ-019).
- **Material Symbols** icons and a calendar on every date field.

</td>
  </tr>
</table>

On the main screen, four indicators give the month's overview (clicking one opens the list of instruments in that
group), followed by the work tabs:

| Indicator | What it shows |
|---|---|
| **Instruments** | Total number of registered instruments in use. |
| **Overdue** | Instruments whose calibration was due in a month that has already ended. |
| **Calibrations for [month]** | Due in the current month and how many are still pending ("3 \| 2 pending"). |
| **Calibrations for [next month]** | Due next month, to plan ahead. |

| Tab | Features |
|---|---|
| 🔧 **Instruments** | List with filters and search, instrument record (view only; **EDIT** opens editing), calibration plan (**VIEW PLAN** / **EDIT PLAN**) and status history. |
| 📏 **Calibrate** | The same list, the **NEW CALIBRATION** button and the completed calibrations; each one opens for viewing, with **EDIT**, trend chart and sending to the Recycle bin. |
| 📅 **Schedule** | Each instrument's status today or in any month, verdict of the last calibration, cost and reason for delay. |
| 📄 **Certificates** | PDFs of the certificates for calibrations done in the program, with search and an **Open certificate** button. |
| 📊 **KPIs** | Figures for the month and the last 12 months + dashboard charts; **ADD CHART** opens the builder with a preview; undo the latest changes. |
| 📑 **Reports** | Current month's report (changes with every calibration), yearly report and the list of saved final reports. |
| 🧺 **Recycle bin** | Search, restore and protected permanent deletion of anything recorded by mistake. |

### 🧺 Recycle bin

Nothing is deleted outright: deleting sends the item to the **Recycle bin** (soft delete), from where it can be
restored or permanently deleted.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
stateDiagram-v2
    [*] --> Active
    Active --> RecycleBin: Send to recycle bin (confirmation + optional reason)
    RecycleBin --> Active: Restore (parent must be active)
    RecycleBin --> Deleted: Type EXCLUIR (no dependencies)
    Deleted --> [*]
```

- Restoring requires the "parent" to be active (the plan for its points, the instrument for its calibrations).
- Permanent deletion only by typing **EXCLUIR** ("delete"), and never for items with dependencies; a calibration
  recorded by mistake **can** be permanently deleted (its measured points go with it).
- A calibration sent to the Recycle bin **reverts** the status change its verdict had made; restoring it applies
  the change again.

<img width="100%" src="docs/img/gc_en_sec_6.svg" alt=""/>

## 🧠 How the result is evaluated

Each calibration point is evaluated taking the **measurement uncertainty (U)** into account: the full range
`[value − U, value + U]` must stay within the point's limits.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A["Certificate value"] --> B{"Uncertainty (U)<br/>entered?"}
    B -->|No| N["⚪ Not evaluated<br/>(saving blocked)"]
    B -->|"Not applicable<br/>(- or N/A)"| V["Evaluated by value only"]
    B -->|Yes| C["Range = error ± U"]
    C --> D{"Whole range within<br/>the tolerance?"}
    V --> D
    D -->|Yes| OK["🟢 Pass"]
    D -->|No| NOK["🔴 Fail"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class N cor2
    class V cor3
    class C cor4
    class D cor5
    class OK cor6
    class NOK cor7
```

| Point type | How it is evaluated |
|---|---|
| **Numeric with nominal value** | `(measured − nominal) ± U` within the tolerance. |
| **Numeric without a fixed nominal** | The certificate's **error** is entered (e.g., external laboratory); error ± U within the tolerance. |
| **Limit** | `measured + U ≤ maximum` and/or `measured − U ≥ minimum`. |
| **Class, criterion and visual check** | The person calibrating chooses **Pass** or **Fail**. |

The **final deviation** shown on screen is the deviation plus U on the side closest to the tolerance; it is the
number that decides the result:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    E["Value found<br/>9.8"] --> D["Found deviation<br/>9.8 − 10 = −0.2"]
    D --> F{"± U (0.1)"}
    F -->|"−0.3 (closer to −0.5)"| R["Final deviation −0.3<br/>within ± 0.5 → ✅"]
    F -.->|"−0.1 (farther)"| X["discarded"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class E cor0
    class D cor1
    class F cor2
    class U cor3
    class R cor4
    class X cor5
```

After the points, **the reviewer** decides the final verdict:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    M["Measured points<br/>(with U)"] --> A["Result from the points<br/>automatic"]
    A --> P{"Final verdict<br/>(reviewer)"}
    P -->|Pass| U["🟢 In use"]
    P -->|Indicative only| O["🟡 In use + indicative<br/>only flag"]
    P -->|Fail - Deactivated| D["⚫ Deactivated<br/>removed from the schedule"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class M cor0
    class A cor1
    class P cor2
    class U cor3
    class O cor4
    class D cor5
```

| Color | Status |
|---|---|
| 🟢 Green | Pass / done / up to date |
| 🔴 Red | Fail / overdue / error |
| 🟡 Yellow | Pending / warning / not evaluated |
| ⚪ Gray | States without evaluation |

> [!NOTE]
> Numeric points without an uncertainty entered are **not** calculated as if the uncertainty were zero: saving is
> blocked until U is entered. Each calibration keeps a **"snapshot" of the plan** from the day it was done:
> correcting the plan later does not change past calibrations.

<img width="100%" src="docs/img/gc_en_sec_7.svg" alt=""/>

## 🧱 Architecture

The program follows a layered architecture: the **screen** knows nothing about SQL, and the **rules** know nothing
about either the screen or the database, which is why they are tested on their own.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    U["👤 User"] --> UI["🖥️ PySide6 interface<br/>window, tabs, chart"]
    UI --> R["📦 Repository<br/>single gateway to the database"]
    R --> G["⚙️ Rules<br/>evaluation, schedule, status,<br/>recycle bin, lock, location"]
    R --> DB[("💾 SQLite<br/>network folder")]
    DB -.->|once a day| BK[("🗄️ backup/<br/>last 30 copies")]
    P["📊 Original spreadsheet<br/>(read only)"] --> I["📥 Importer"] --> DB
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class U cor0
    class UI cor1
    class R cor2
    class G cor3
    class DB cor4
    class BK cor5
    class P cor6
    class I cor7
```

Distribution on the network, without a server:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    REDE["📁 Network folder<br/>Calibração de Instrumentos.exe<br/>(launcher, 2.5 MB)"] -->|"once per version"| PC["💻 Copy of the program<br/>on the computer"]
    PC -->|"opens in ~2 s"| APP["🖥️ Program"]
    APP <-->|"reads and writes"| DB[("💾 Database on the network<br/>one for everyone")]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class REDE cor0
    class PC cor1
    class APP cor2
    class DB cor3
```

| Technology | Use in the project |
|---|---|
| Python | Implementation of the rules, the database and the interface. |
| PySide6 | Native desktop interface, with no server or browser; standardized dark theme. |
| SQLite | Database prepared for a network folder (rollback journal, automatic waiting, daily backup). |
| AI Certificate Reader | Own project (scikit-learn + local OCR, free) used as a library: reads the certificate and fills in the points. |
| pyHanko | Digital signature of the PDF approved by the reader (tamper seal). |
| Matplotlib | Trend chart embedded in the window (exportable as PNG) and KPI dashboard charts, in the window and in the reports. |
| QPdfWriter (Qt) | Monthly and yearly PDF reports, on A4 pages, with no extra software. |
| Material Symbols | Google icons (Apache 2.0 license), recolored for the light or dark theme. |
| openpyxl | Reading the original schedule spreadsheet, including the cells' display format. |
| PyInstaller | Packaging as `.exe` (lightweight launcher + program in a folder). |
| pytest + ruff | Automated tests with fictitious data and code standardization. |
| Git + GitHub | Branch and pull request per phase, version tags, decisions recorded in ADRs. |
| Claude Code | AI-assisted development: rules defined and each step approved by the author. |

<img width="100%" src="docs/img/gc_en_sec_8.svg" alt=""/>

## 💾 Data model

Main tables of the final program (schema version 9, upgraded automatically with each version; the 1.2.0 tables
were added without changing the version, so that the previous version could still open the database). Table and
column names are in Portuguese, for example `instrumentos` (instruments), `planos` (plans), `calibracoes`
(calibrations), `condicoes` (status history) and `certificados` (certificates).

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
erDiagram
    planos ||--o{ pontos_plano : "defines"
    planos ||--o{ instrumentos : "is applied to"
    instrumentos ||--o{ calibracoes : "receives"
    instrumentos ||--o{ condicoes : "status history"
    instrumentos ||--o{ marcas_indicativa : "flag history"
    calibracoes ||--o{ pontos_calibracao : "records (with plan snapshot)"
    calibracoes ||--o{ correcoes_calibracao : "audit trail"
    pontos_plano |o--o{ pontos_calibracao : "originates"
    calibracoes ||--o| certificados : "certificate PDF"

    instrumentos {
        int id PK
        text codigo
        text tipo
        text localizacao
        text faixa
        text resolucao
        int periodicidade_meses
        int plano_id FK
        int exige_calibracao
        text primeira_prevista
        text excluido_em
    }
    planos {
        int id PK
        text nome
        text excluido_em
    }
    pontos_plano {
        int id PK
        int plano_id FK
        text tipo
        real valor_nominal
        real tolerancia_inferior
        real tolerancia_superior
        real valor_minimo
        real valor_maximo
        real incerteza
        int incerteza_nao_aplica
    }
    calibracoes {
        int id PK
        int instrumento_id FK
        text data_calibracao
        text data_proxima
        text resultado
        text parecer_final
        real custo_calibracao
        text motivo_atraso
        text excluido_em
    }
    pontos_calibracao {
        int id PK
        int calibracao_id FK
        real valor
        real incerteza
        real tolerancia_inferior
        real tolerancia_superior
        text resultado
    }
    condicoes {
        int id PK
        int instrumento_id FK
        text condicao
        text data
        int calibracao_id FK
    }
    marcas_indicativa {
        int id PK
        int instrumento_id FK
        int marcada
        text data
    }
    correcoes_calibracao {
        int id PK
        int calibracao_id FK
        text quando
        text usuario
        text mudancas
    }
    trava_edicao {
        text usuario
        text computador
        text ultimo_sinal
        text pedido_usuario
    }
    certificados {
        int id PK
        int calibracao_id FK
        text arquivo
        text sha256
        text enviado_por
        text excluido_em
    }
    graficos_painel {
        int id PK
        text definicao
        text excluido_em
    }
    relatorios {
        int id PK
        text periodo
        text arquivo
        text sha256
        text gerado_em
    }
```

> [!TIP]
> The `excluido_em` (deleted at) and `motivo_exclusao` (deletion reason) columns implement the Recycle bin through
> **soft delete**; the `trava_edicao` (edit lock) table has at most one row: whoever is editing right now.

<img width="100%" src="docs/img/gc_en_sec_9.svg" alt=""/>

## 🛠️ How it was built

| Practice | How it was applied |
|---|---|
| 🧭 **Phases with deliveries** | Roadmap in 6 phases; each one on a **branch** with a **pull request**, merged only after approval. |
| 📸 **Approval by screenshot** | Each screen change produced "photos" of the window (without opening it) for approval before moving on. |
| 🧪 **Tests first in the rules** | Evaluation, schedule and recycle bin rules rewritten from scratch with tests; always fictitious data. |
| 📝 **Recorded decisions** | Architecture choices in ADRs (`docs/decisoes/`): the reasoning is kept. |
| 🏷️ **Semantic versioning** | `0.x` during development (one version per phase), `1.0.0` when it went into use, a Git tag per version. |
| 🧑‍🔬 **Real-use test** | Before delivery, a test copy was used under real conditions; every finding became a fix. |
| 🔒 **Protected data** | The original spreadsheet is only read (from a copy, checked by SHA-256); no real data in the repository. |
| 🤖 **AI as a tool** | Developed with Claude Code: the author defines the business rules, reviews and approves each step. |

### 🗺️ Roadmap

- [x] Phase 0: Foundation (structure, version, tests, architecture decisions)
- [x] Phase 1: Spreadsheet importer + checking report
- [x] Phase 2: Evaluation, schedule, recycle bin and deactivation rules, with tests
- [x] Phase 3: Database prepared for network use, with automatic backup
- [x] Phase 4: PySide6 interface (instrument status, final verdict, trend chart, recycle bin and edit lock for
  network use)
- [x] Phase 5: Improvements and fixes (new plan from the screen, calibration correction with audit trail, schedule
  for any month with estimated cost, reason for delay, copy protection)
- [x] Phase 6: Network-ready program, real-use test and version `1.0.0` in use at the company (November 2026)
- [x] Version `1.1.0`: adjustments from the first real use (keyboard, deviation columns, chart, calendar)
- [x] Version `1.2.0`: PDF certificates, light and dark mode, KPI dashboard, monthly and yearly reports, registry
  without duplicate names
- [x] Version `1.3.0`: trend chart per point (final deviation, one color per year)
- [x] Version `1.4.0`: AI certificate reader inside New calibration

<img width="100%" src="docs/img/gc_en_sec_10.svg" alt=""/>

## 🔄 From prototype to final program

The system started as a **Streamlit prototype** ([described below](#-streamlit-prototype)), built with the help of
ChatGPT, which needed to start a local server and the browser. The **final program** was rebuilt from scratch as a
**PySide6 desktop application**, using the prototype as a reference for rules and features, with the same visual
identity as the other internal programs (dark theme, band layout, version on screen), and has been **in use at the
company since November 2026**.

<details open>
<summary><b>📥 Phase 1: Spreadsheet importer</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    P["📊 Schedule spreadsheet<br/>(read only)"] --> I["⚙️ Importer"]
    I --> B[("💾 New database<br/>instruments, plans and points")]
    I --> R["📋 Checking report"]
    R --> H["👤 Human review"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class P cor0
    class I cor1
    class B cor2
    class R cor3
    class H cor4
```

**Phase 1: Spreadsheet importer.** The program replaces a large, hard-to-maintain schedule spreadsheet. The
importer reads the spreadsheet **without changing it** and builds the new database with everything needed to
record **new** calibrations:

- active instruments (deactivated ones are left out; instruments without a plan are still included);
- plans with **numeric, limit, class, criterion and visual check** points;
- tolerances also read from the **cell's display format** (e.g., `0.007` displayed as `± 0,007`);
- the uncertainty (U) of each point taken from the **most recent calibration** that reports it;
- a report for human checking, with what was imported, what was left out and why.

The database starts **with no calibrations**: the old history stays in the spreadsheet, for reference only.
</details>

<details>
<summary><b>⚙️ Phase 2: Business rules, rewritten from scratch with tests</b></summary>

**Phase 2: Business rules, rewritten from scratch with tests.** The rules live in their own layer, which knows
nothing about the screen or the database, and each one was defined together with the people who use the system
day to day.

| Rule | What changed compared with the prototype |
|---|---|
| Per-point evaluation with uncertainty (U) | Now covers **limit** points (max./min.) and points **without a fixed nominal**, evaluated by the error reported on the external laboratory's certificate. |
| Overall calibration result | A blank point is **no longer ignored**: the calibration is only saved with every point filled in or marked as "not applicable", with a reason. "Approved with restriction" is now called **"Approved as indicative only"**, the term used at the company. |
| Schedule | Tracking **by month**, the way the company works (day 1 to the last day): what is due becomes "pending this month" and only counts as overdue when the month ends; "next 30 days" is replaced by "next month". New group **"No calibration in the program"**, which tracks the transition from the spreadsheet until every instrument has its first calibration recorded. |
| Recycle bin | A calibration recorded by mistake **can** be permanently deleted. |
| Deactivation | New: an instrument no longer in use goes to **Deactivated**, with reason and date, and can be **reactivated** without losing its history. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A["Certificate value"] --> B{"Uncertainty (U)<br/>entered?"}
    B -->|No| N["⚪ Not evaluated<br/>(saving blocked)"]
    B -->|Yes| C["Range = error ± U"]
    C --> D{"Whole range within<br/>the tolerance?"}
    D -->|Yes| OK["🟢 Pass"]
    D -->|No| NOK["🔴 Fail"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class N cor2
    class C cor3
    class D cor4
    class OK cor5
    class NOK cor6
```
</details>

<details>
<summary><b>🌐 Phase 3: Database for use in a network folder</b></summary>

**Phase 3: Database for use in a network folder.** The program lives in a shared folder, with no server, and is
sometimes opened by more than one person. The database was prepared for that:

| Concern | How it was solved |
|---|---|
| A single place talks to the database | **Repository class**: the screen never writes SQL; switching databases in the future changes a single file. |
| Network folder | SQLite's traditional rollback journal mode (WAL mode does not work over a network), automatic waiting when someone else is writing, and short transactions. |
| Data loss | **Automatic daily backup**, taken before any schema upgrade; keeps the 30 most recent copies and never leaves a "half-written" copy. |
| Reliable history | Each calibration keeps a **"snapshot" of the plan's points** (nominal, tolerance, uncertainty) from the day it was done: correcting the plan later does not change past calibrations. |
| Program updates | The old database is **upgraded automatically** to the new schema, without losing data. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    T["🖥️ Screen"] --> R["📦 Repository"]
    R --> G["⚙️ Rules<br/>evaluation, schedule, recycle bin"]
    R --> B[("💾 SQLite<br/>network folder")]
    B -.->|once a day| K[("🗄️ backup/<br/>last 30 copies")]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class T cor0
    class R cor1
    class G cor2
    class B cor3
    class K cor4
```
</details>

<details>
<summary><b>🖥️ Phase 4: PySide6 desktop interface</b></summary>

**Phase 4: PySide6 desktop interface.** The program got its new screen, with the same visual identity as the other
internal programs: dark theme, band layout, logo, version on screen and fixed-meaning colors (green = correct,
red = problem, yellow = warning). In the locations, "Indicative only" mimics the physical label (red on yellow) and
"Spare" appears in blue.

| Screen | What it does |
|---|---|
| **Top** | Total instruments, overdue items and tracking **by month** ("October calibrations: 3 \| 2 pending" and those for the next month). Clicking a panel opens a floating list with the instruments in that group. |
| **Instruments** | List with filters by **status**, **type** and **location** ("I click on caliper and all calipers show up"), instrument record (with purchase cost and person in charge) and three sub-tabs: plan, calibrations and status history. |
| **Calibration plan** | Points editable directly in the table; yellow warning for points without uncertainty (U). Changing the plan applies from then on: past calibrations keep the "snapshot" of the plan used. |
| **Calibrations** | Full-screen recording: each point's result appears **while typing**, always taking the uncertainty (U) into account; then the reviewer chooses the **final verdict**. History, viewing each calibration's points and **trend chart**. |
| **Schedule** | Each instrument's status in the month, with a filter and the last calibration's verdict. |
| **Recycle bin** | Restore what was recorded by mistake or delete permanently (only by typing EXCLUIR). |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    M["Measured points<br/>(with U)"] --> A["Result from the points<br/>automatic"]
    A --> P{"Final verdict<br/>(reviewer)"}
    P -->|Pass| U["🟢 In use"]
    P -->|Indicative only| O["🟡 Indicative only<br/>stays on the schedule"]
    P -->|Fail - Deactivated| D["⚫ Deactivated<br/>removed from the schedule"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class M cor0
    class A cor1
    class P cor2
    class U cor3
    class O cor4
    class D cor5
```

| New feature | What changed |
|---|---|
| **Instrument status** | Replaces the "Deactivated" tab: each instrument is **in use**, **indicative only** or **deactivated**, with a history (date, note and whether it came from a calibration or a manual change). |
| **Final verdict** | The points' result is calculated automatically; the verdict is the reviewer's decision and **changes the instrument's status**. A calibration that failed on its points cannot receive "Pass". Sending the calibration to the Recycle bin reverts that change. |
| **Trend chart** | One plan point at a time: the error of each calibration with the uncertainty (U) bar and the tolerance lines; the point only passes if the whole bar stays inside. Failed points in red, values on hover and PNG export. |
| **Use by several people on the network** | **Edit lock**: whoever opens first edits; the others enter view mode (edit buttons hidden, fields locked, data refreshing automatically). Discreet text in the corner shows the mode and who is editing; clicking it **requests editing**, and the editor chooses to release or continue. The lock releases itself if the computer freezes or is idle for 30 minutes. |
| **Performance** | Measured with 20 years of simulated use (2,000 calibrations): **2.4 MB** database and schedule calculated in **0.014 s**, the opposite of the spreadsheet, which froze from too many tabs and formulas. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
sequenceDiagram
    participant A as 👤 Editor
    participant B as 🗄️ Database (network folder)
    participant C as 👤 Viewer
    A->>B: takes the lock on opening
    C->>B: opens later → view mode
    loop every 30 s
        A->>B: "still here" signal
        C->>B: rereads the data
    end
    C->>B: clicks the text → requests editing
    B-->>A: prompt: release or continue?
    A->>B: releases
    B-->>C: switches to editing
```
</details>

<details>
<summary><b>✨ Phase 5: Improvements and fixes</b></summary>

**Phase 5: Improvements and fixes**, comparing feature by feature with the prototype:

| Improvement | What it does |
|---|---|
| **New plan from the screen** | "New plan" button on the instrument record: creates the plan and selects it; a plan created by mistake goes to the Recycle bin and keeps showing as "(in the Recycle bin)" until it is restored or replaced. |
| **Recycle bin search** | Search by code, description or reason. |
| **"Spare" in blue** | Just as "Indicative only" mimics the physical label, "Spare" appears in blue with white text. |
| **Correcting a saved calibration** | Values, uncertainty (U), verdict and certificate data can be corrected (the date cannot). The result is re-evaluated using the plan "snapshot" stored in the calibration, the instrument's status follows the verdict, and **every correction is recorded** (when, who and what changed, "before → after") for auditing. |
| **Copy protection** | The edit lock only works between people opening the same file. So the database stores its official location: opened from a copied folder, the program stays in view mode and says where the official one is (the same network folder seen through a drive letter or through `\server` does not count as a copy). It also never creates an empty database without warning. |
| **Schedule for any month** | Selector from 12 months back to 24 months ahead: what was due, when it was done and, for future months, the **projection by each instrument's calibration interval**. |
| **Estimated cost for the month** | Sum of the last calibration cost of each instrument due; helps plan the budget for external calibrations. |
| **Reason for delay** | For an overdue calibration, the reason it has not been done yet is entered; when it is recorded, the reason goes with it. The delay is recorded without fuss, since sometimes it is nobody's fault. |
</details>

<details>
<summary><b>🚀 Phase 6: Network-ready program and version 1.0.0</b></summary>

**Phase 6: Network-ready program and version `1.0.0`.** Before going into use, the program went through a
**real-use test** on a separate copy (the "TEST program", with a yellow band, for free use without affecting the
official database). Every finding became a fix, shown by screenshot and approved before moving on:

| Improvement | What it does |
|---|---|
| **Opens fast over the network** | The network folder shows only a small `.exe`: it copies the program to the computer once per version and opens it from there in ~2 s (previously 10–15 s). Updating = replacing a folder. |
| **Calibrate tab** | A dedicated place to calibrate: the instrument list, the **NEW CALIBRATION** button and the completed calibrations; each one opens for viewing only, with a separate **EDIT**. |
| **View × edit** | The instrument record and the calibration plan are **display only**; to change them, **EDIT** buttons open their own windows with a yellow "You are editing" band, so nobody changes anything by accident. |
| **Everything clickable shows it** | Hovering highlights buttons, tabs, filters and cells; the code in the list is a button; checkboxes have outlines; a green **"✔ Saved"** notice on every save. |
| **Spare and Indicative only flags** | Checkboxes on the record; indicative only stopped being a "status" and became an extra flag, with history. |
| **1st calibration due** | The program starts without past calibrations, but each instrument gets its next calibration date and **is already on the schedule**. |
| **Uncertainty "not applicable"** | Where the spreadsheet says "-" or "N/A", the point is evaluated by its value only, unlike a forgotten uncertainty, which still blocks saving. |
| **Two computers** | In view mode, **Request editing** and **Refresh** buttons in the corner; the answer comes back in **green** (released) or **red** (declined); the screen refreshes automatically every 10 s. |
| **Trend chart with all points** | Opens with **all points together**, each in its own color. Same tolerances → axis in deviation; different ones → axis in **% of tolerance used** (100% = at the limit). Clicking a point's name in the legend hides/shows it; one point at a time is still available, on its normal scale. |
| **Schedule from go-live** | The month selector starts with the current and upcoming months; past months sit below, as a record, with no entries before go-live. |
| **Scrolling** | The mouse wheel only scrolls (never changes an option by accident); **Shift + wheel** scrolls sideways. |
</details>


<details>
<summary><b>🔧 Version 1.1.0: what the first real use taught</b></summary>

**Version `1.1.0`: what the first real use taught.** The first calibration recorded at the company surfaced some
adjustments, made and approved by screenshot:

| Improvement | What it does |
|---|---|
| **Nothing lost to the keyboard** | Enter and Esc no longer close any window (Enter used to close the calibration and whatever had been typed was lost): windows only close through the **X**, **Save** or **Cancel**. |
| **Enter works like Excel** | In the tables, Enter confirms the value and moves down to the cell below, ready for typing. |
| **Deviation separate from the value** | The calibration shows **Value found**, **Uncertainty (U)**, **Found deviation** (found − required) and **Final deviation**: the deviation plus U on the side closest to the tolerance (e.g., deviation −0.2 and U 0.1 → −0.3). It is the number that decides the result. |
| **Chart with the right dates** | A calibration's points sit on the same vertical line, with the calibrations' own dates below; up to 17 points, each in a clearly different color. |
| **Calendar in the dark theme** | The date calendar was white with white days; it now follows the theme. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    E["Value found<br/>9.8"] --> D["Found deviation<br/>9.8 − 10 = −0.2"]
    D --> F{"± U (0.1)"}
    F -->|"−0.3 (closer to −0.5)"| R["Final deviation −0.3<br/>within ± 0.5 → ✅"]
    F -.->|"−0.1 (farther)"| X["discarded"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class E cor0
    class D cor1
    class F cor2
    class U cor3
    class R cor4
    class X cor5
```
</details>

<details>
<summary><b>📊 Version 1.2.0: certificates, KPIs, reports and light mode</b></summary>

**Version `1.2.0`: the largest since delivery.** With the program in use came the features requested by the
Quality team's daily work, each one approved by screenshot and tested on a copy of the real database before going
to the network:

| New feature | What it does |
|---|---|
| **PDF certificates** | In a new calibration (or in EDIT) the certificate PDF is chosen; it is copied to the program folder and checked by SHA-256. Replacing it sends the previous one to the Recycle bin. **Certificates** tab with search and an **Open certificate** button; a PDF changed afterwards opens with a yellow warning. |
| **Light and dark mode** | Sun/moon button in the corner: each person chooses, the switch happens in real time and is stored per Windows user. In light mode, the logo gets black lettering. |
| **KPI dashboard** | Built by the user, without AI: **ADD CHART** opens a builder with lists (what to see, grouped by, only those that…, colors, period, chart type) and a real-time preview; the builder only offers what makes sense and does not allow adding an empty chart. A single dashboard for everyone, stored in the database; undo the last 3 changes. |
| **PDF reports** | Current month's report (changes with every calibration) and, on the first day of the new month, the **final report** for the previous month is created and saved **automatically**, checked by SHA-256. Month: figures, dashboard charts, calibrations and EXCEPTIONS. Year: figures and charts. |
| **Registry without duplicate names** | Type and location with suggestions while typing, case- and accent-insensitive; a new name asks for confirmation; similar names already in the database were merged once, on opening. |
| **Code with prefix** | "Type (PREFIX)" list in the code field and the **next number** already filled in; duplicate codes in red in real time. |
| **Details** | Title with the document code (DQ-05), Material Symbols icons, calendar on every date, money with cents, whole list row clickable, button to rename a plan. |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    C["📏 Calibration<br/>recorded"] --> P["📊 KPI dashboard"]
    C --> R["📑 Monthly report<br/>(updates itself)"]
    P --> R
    R -->|"1st day of the new month"| F["🔒 Final report<br/>saved + SHA-256"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class C cor0
    class P cor1
    class R cor2
    class F cor3
```
</details>

<img width="100%" src="docs/img/gc_en_sec_11.svg" alt=""/>

## 🧪 Streamlit prototype

The prototype remains in the repository as a record of the project's history. Below is what it was like.

<details>
<summary><b>🗺️ Prototype map</b></summary>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Calibration Management))
    Equipment
      Registration and editing
      Instrument types
      Link to plan
    Plans and points
      Numeric
      Qualitative
      Functional
      Minimum value
    Calibrations
      Per-point recording
      Final result
      Trend chart
    Schedule
      Overdue
      Next 30 days
      Due this month
    Recycle bin
      Soft delete
      Safe restore
      Protected permanent delete
    Technology
      Python
      Streamlit
      SQLite
      Pandas
```
</details>

<details>
<summary><b>✨ Prototype features and screens</b></summary>

<table>
  <tr>
    <td valign="top" width="33%">

**🔧 Equipment Management**

- Registration and management of equipment.
- Organization by equipment type.
- Association between equipment and calibration plans.
- Lookup of the registered information.

</td>
    <td valign="top" width="33%">

**📐 Calibration Plans and Points**

- Registration and organization of calibration plans.
- Definition of calibration points.
- Support for different point categories: numeric, qualitative, functional and minimum value.

</td>
    <td valign="top" width="33%">

**📚 Records and History**

- Recording of calibrations performed.
- Lookup of stored records.
- Organization of the data to follow the history.
- Persistent storage in a local database.

</td>
  </tr>
</table>

On the main screen, four indicators gave an overview of the instrument fleet, followed by the work tabs:

| Indicator | What it shows |
|---|---|
| **Equipment** | Total registered equipment. |
| **Calibrations** | Total recorded calibrations. |
| **Overdue** | Equipment whose last visible calibration is past its next due date. |
| **Next 30 days** | Equipment with a calibration due in the next 30 days. |

| Tab | Features |
|---|---|
| 🔧 **Equipment** | Equipment registry; management of types, plans and nominal points; for each piece of equipment, the *Data*, *Edit* and *Calibrations* sub-tabs (points, final result and trend chart with PNG download). |
| 📅 **Schedule** | Calibration schedule per equipment, equipment due in the month and list of overdue items, with colors for done, overdue, upcoming and up to date (months in Portuguese). |
| 🧺 **Recycle bin** | Search, restore and protected permanent deletion of records sent to the recycle bin. |

**How the result was evaluated in the prototype:**

Each calibration point is evaluated taking the **measurement uncertainty (U)** into account: the full range
`[value − U, value + U]` must stay within the point's limits.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A["Value found at the point"] --> B{"Value entered?"}
    B -->|No| N["Not entered"]
    B -->|Yes| C{"Uncertainty filled in?"}
    C -->|No| X["Not evaluated: uncertainty missing"]
    C -->|Yes| D["Range = value ± U"]
    D --> E{"Range within the min/max and the tolerance around the nominal?"}
    E -->|Yes| OK["✅ Pass"]
    E -->|No| NOK["❌ Fail"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class B cor1
    class N cor2
    class C cor3
    class X cor4
    class D cor5
    class E cor6
    class OK cor7
    class NOK cor0
```

| Color | Status |
|---|---|
| 🟢 Green | Pass |
| 🔴 Red | Fail |
| 🟡 Yellow | Pending / restriction |
| ⚪ Gray | States without evaluation |

> [!NOTE]
> The color is only visual: the stored result is not changed by it. Numeric points without an uncertainty filled
> in are **not** recalculated as if the uncertainty were zero: saving values that depend on the missing
> uncertainty is blocked and those points are left out of the chart, with a warning.
</details>

<details>
<summary><b>🧱 Prototype architecture and technologies</b></summary>

The application follows a layered architecture, separating the interface, the processing logic and data
persistence.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    U["👤 User"] --> UI["🖥️ Streamlit interface<br/>navigation and forms"]
    UI --> L["⚙️ Python logic<br/>rules and data processing"]
    L --> DB[("💾 SQLite database<br/>data/calibracao.db")]
    DB --> D["Equipment, plans, points<br/>and calibration records"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class U cor0
    class UI cor1
    class L cor2
    class DB cor3
    class D cor4
```

And how the project files connect:

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    BAT["Abrir_CALIB.bat"] --> MAIN["main.py"]
    INI["iniciar_calib.py<br/>(executable)"] --> MAIN
    MAIN --> INT["app/interface.py"]
    MAIN --> CAL["app/services/calibracao_service.py"]
    MAIN --> LIX["app/services/lixeira_service.py"]
    INT --> LIX
    CAL --> DBPY["app/database/db.py"]
    LIX --> DBPY
    MAIN --> DBPY
    DBPY --> SQL[("data/calibracao.db")]
    DBPY -.->|backup before migration| BK[("data/backups/")]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class BAT cor0
    class MAIN cor1
    class INI cor2
    class INT cor3
    class CAL cor4
    class LIX cor5
    class DBPY cor6
    class SQL cor7
    class BK cor0
```

| Technology | Use in the project |
|---|---|
| Python | Implementation of the application's logic and rules. |
| Streamlit | Building the interactive interface. |
| SQLite | Structured data storage. |
| Pandas | Manipulation and organization of tabular data. |
| Matplotlib | Equipment trend chart, exportable as PNG. |
| PyInstaller | Packaging as a Windows executable (`Sistema_de_Calibracao.spec`). |
| unittest | Automated tests for the recycle bin and the migration. |
| Git | Source code version control. |
| GitHub | Repository hosting and documentation. |
</details>

<details>
<summary><b>💾 Prototype data model</b></summary>

Tables created by `app/database/db.py` (main fields):

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
erDiagram
    tipos_instrumento ||--o{ planos_calibracao : "classifies"
    tipos_instrumento ||--o{ equipamentos : "classifies"
    planos_calibracao ||--o{ pontos_plano : "defines"
    planos_calibracao ||--o{ equipamentos : "is applied to"
    equipamentos ||--o{ calibracoes : "receives"
    calibracoes ||--o{ pontos_calibracao : "records"
    pontos_plano |o--o{ pontos_calibracao : "originates"

    tipos_instrumento {
        int id PK
        text nome
        text descricao
        int ativo
    }
    planos_calibracao {
        int id PK
        int tipo_instrumento_id FK
        text nome
        text faixa
        text resolucao
        int periodicidade_meses
        text excluido_em
    }
    pontos_plano {
        int id PK
        int plano_id FK
        int ordem
        text tipo_ponto
        real valor_nominal
        text unidade
        real tolerancia_inferior
        real tolerancia_superior
        text incerteza
        real valor_minimo
        real valor_maximo
        text excluido_em
    }
    equipamentos {
        int id PK
        text codigo
        text descricao
        int tipo_instrumento_id FK
        int plano_id FK
        text fabricante
        text modelo
        text localizacao
        text responsavel
        int periodicidade_meses
        text data_proxima_calibracao
        text excluido_em
    }
    calibracoes {
        int id PK
        int equipamento_id FK
        text data_calibracao
        text data_proxima_calibracao
        text laboratorio
        text certificado
        text resultado_final
        text responsavel
        text excluido_em
    }
    pontos_calibracao {
        int id PK
        int calibracao_id FK
        int ponto_plano_id FK
        real valor_nominal
        real valor_encontrado
        text incerteza
        text resultado
    }
```

> [!TIP]
> The `excluido_em` and `motivo_exclusao` columns (equipment, calibrations, plans and plan points) implement the
> recycle bin through **soft delete**.
</details>

<details>
<summary><b>🧺 Prototype recycle bin (rules, migration and backup)</b></summary>

> [!IMPORTANT]
> **Update: recycle bin and visual results.** Soft delete, safe restore, protected permanent deletion, colored
> results and schedule improvements. The migration creates an **automatic backup** before adding the recycle bin
> fields.
>
> See [the rules, modified files and validation](docs/ATUALIZACAO_LIXEIRA.md) (in Portuguese).

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
stateDiagram-v2
    [*] --> Active
    Active --> RecycleBin: Send to recycle bin (confirmation + optional reason)
    RecycleBin --> Active: Restore (parent must be active)
    RecycleBin --> Deleted: Type EXCLUIR (no dependencies)
    Deleted --> [*]
```

<details>
<summary><b>📜 Recycle bin rules</b> (click to expand)</summary>

- The **Send to recycle bin** actions appear in equipment editing, in plan and point registration/editing and in
  the calibration details. They require confirmation and accept an optional reason.
- Deleting a parent does not send its children individually to the recycle bin; links and historical snapshots
  remain stored.
- Deleted equipment hides its calibrations from operations; a deleted plan prevents new calibrations and hides its
  operational points. Past history remains available for lookup.
- Restore the plan first (to restore points/equipment) and the equipment (to restore its calibrations). Restoring
  does not reactivate a record that was already inactive.
- Permanent deletion requires typing **EXCLUIR** ("delete"). Calibrations are never permanently deleted in this
  version; records with history or dependencies cannot be deleted. There is no cascade deletion.
- The overdue indicators use the last **visible** calibration of each piece of equipment; the original stored
  dates are not overwritten by the recycle bin.

</details>

<details>
<summary><b>🛡️ Migration and backup</b></summary>

- Adds `excluido_em TEXT` and `motivo_exclusao TEXT` and creates indexes; it is transactional and can be run again.
- Before the first migration, the application checks integrity and foreign keys and saves a copy in
  `data/backups/calibracao_antes_lixeira_<date_time>.db`. If the copy fails, the migration does not proceed.
- The database stays in `data/calibracao.db`.

</details>
</details>

<details>
<summary><b>🧪 Prototype tests</b></summary>

The tests copy the database to temporary directories in `tests`, never run deletions on the original and check:

- preservation of all previous fields, including uncertainties, and idempotent migration;
- deletion/restoration of the four types and the original links;
- restoration blocked when the parent is deleted;
- blocking of permanent deletions with history/dependencies;
- confirmation, cancellation and allowed permanent deletion;
- filters, search, messages and application restart;
- colors sent to the result cells, the schedule and chart generation;
- database integrity with no foreign key violations.
</details>

<img width="100%" src="docs/img/gc_en_sec_12.svg" alt=""/>

## 📁 Repository Structure

```text
SistemaCalibracao/
├── src/calibracao/             # 🟢 final program (PySide6)
│   ├── interface/              #    window, tabs, components, charts, PDF reports, themes, icons
│   ├── regras/                 #    evaluation, schedule, status, recycle bin, lock, KPIs, report
│   ├── dados/                  #    repository, database schema, backup, official location, certificates
│   ├── importacao/             #    reading and interpreting the original spreadsheet
│   └── lancador.py             #    lightweight .exe that opens the program over the network
├── tests/                      # 410 automated tests (pytest, fictitious data)
├── empacotamento/              # building the .exe and assembling the delivery package
├── docs/
│   ├── decisoes/               # ADRs: architecture decisions (in Portuguese)
│   └── telas/                  # screenshots (fictitious data)
├── pyproject.toml              # version, dependencies, pytest and ruff
│
│   # 🧪 Streamlit prototype (historical record)
├── app/                        # prototype database, services and interface
│   ├── database/db.py          # connection, database creation, migrations and backup
│   ├── services/               # calibrations, recycle bin and reference uncertainties
│   └── interface.py            # semantic colors and recycle bin screens
├── assets/                     # interface resources (logo)
├── scripts/                    # administrative utilities (import, validation, cleanup)
├── main.py                     # prototype entry point
├── iniciar_calib.py            # prototype executable launcher
├── Abrir_CALIB.bat             # prototype shortcut on Windows
├── Sistema_de_Calibracao.spec  # prototype PyInstaller configuration
├── requirements.txt            # prototype dependencies
├── .vscode/                    # run configuration in VS Code
├── README.en.md                   # this page (English)
└── README.md             # this page (Portuguese)
```

> [!CAUTION]
> The old fix/import/cleanup scripts are earlier administrative utilities and **must not** be used in the normal
> deletion flow, which is now the Recycle bin.

<img width="100%" src="docs/img/gc_en_sec_13.svg" alt=""/>

## 🏅 Applications and Skills Demonstrated

| | Skill |
|---|---|
| 🐍 | Application development in Python. |
| 🖥️ | Building interfaces with Streamlit (prototype) and desktop with PySide6 (final program). |
| 🌐 | Simultaneous use from a network folder without a server: edit lock and a network-ready database. |
| 📈 | Visualization of technical data (trend chart with uncertainty and tolerance). |
| 📊 | User-configurable KPI dashboard and automatic PDF reports. |
| 🎨 | Interface with light and dark themes switched in real time and standardized icons. |
| 🗃️ | Relational data modeling and persistence, with automatic schema migration. |
| 📐 | Applied metrology: conformity assessment taking measurement uncertainty into account. |
| 🧪 | Automated tests and layered architecture, with rules independent of the screen. |
| 📥 | Data migration from a legacy spreadsheet, faithful to the source and with a checking report. |
| 📋 | Digitization of quality processes. |
| 🔗 | Organization and traceability of technical information. |
| 🧩 | Structuring software to solve operational problems. |
| 🤖 | Use of AI (Claude Code) as a development tool, with the author in control of the rules. |

---

<p align="center">
  <b>Software development project applied to quality management, focused on data organization, process
  digitization and improved operational efficiency.</b>
</p>

<p align="center">
  🌐 <a href="README.md">Ler esta página em português</a>
</p>

<p align="center">
  <img width="100%" src="docs/img/gc_rodape.svg" alt=""/>
</p>
