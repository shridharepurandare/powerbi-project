# Power BI Visual Calculations Project (`BI Visulazation Data`)

A Power BI Desktop project focused on building and using **Visual Calculations** directly on report visuals—comparing a blank starter workbook with a completed reference workbook.

## What This Project Does

- Demonstrates how to create **Visual Calculations** in Power BI Desktop without needing to modify the underlying semantic model for every visual-level metric.
- Provides a side-by-side learning workflow:
  - **`LWTN Visual Calculations Start File.pbix`** — The starting workbook with the base report and data ready for adding visual calculations.
  - **`LWTN Visual Calculations Completed File.pbix`** — The finished workbook showing the completed visual calculations and report visuals.

## Repository Structure

```text
.
├── LWTN Visual Calculations Start File.pbix       # Starter Power BI workbook
├── LWTN Visual Calculations Completed File.pbix   # Completed Power BI workbook
├── .gitignore                                     # Excludes secrets, lock files, and demo/slide files
└── README.md
```

## Prerequisites

- **OS:** Windows 10 or Windows 11 (required to run Power BI Desktop natively)
- **Software:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (a recent version supporting Visual Calculations—2024 or later recommended)
- **Git** (optional, if cloning from GitHub)

## Setup & How to Start

1. **Clone the repository** (or download it as a ZIP from GitHub):
   ```bash
   git clone https://github.com/shridharepurandare/powerbi-project.git
   cd powerbi-project
   ```
2. **Open the starter workbook** to practice from scratch:
   - Launch **Power BI Desktop**.
   - Open `LWTN Visual Calculations Start File.pbix`.
   - Ensure **Visual calculations** is enabled if using an older release (*File → Options and settings → Options → Preview features → Visual calculations*).
   - Select a visual on the report canvas and choose **New calculation** from the ribbon or visual context menu to build your visual-level calculations.
3. **Review the completed solution**:
   - Open `LWTN Visual Calculations Completed File.pbix` in Power BI Desktop to inspect the finished calculations, expressions, and visual formatting.

## Notes

- Temporary Power BI lock files (`~$*.pbix`), secrets (`.env`, keys, credentials), and non-project files are ignored via `.gitignore`.
