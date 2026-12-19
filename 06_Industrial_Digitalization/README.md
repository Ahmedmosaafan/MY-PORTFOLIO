# Industrial Spare-Parts Catalog & AI Lookup System

**A mobile-first, bilingual (EN/AR) spare-parts catalog with Gemini-powered semantic and photo search, built to cut part-identification time during machine breakdowns.**

![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-blue)
![Built With](https://img.shields.io/badge/Built%20With-Google%20AppSheet-4285F4)
![AI](https://img.shields.io/badge/AI-Gemini%20API%20(Vision%20%2B%20Text)-8E75B2)
![Automation](https://img.shields.io/badge/Automation-Google%20Apps%20Script-34A853)
![Database](https://img.shields.io/badge/Database-Google%20Sheets-0F9D58)
![Storage](https://img.shields.io/badge/Asset%20Storage-Google%20Drive-FBBC04)
![Status](https://img.shields.io/badge/Status-Deployed-success)

**Author:** Ahmed M. Saafan, B.Sc. Mechatronics Engineering, Fayoum University (Class of 2026)
**Context:** Industrial Maintenance & Automation Internship, Edita Food Industries
**Portfolio path:** `MY-PORTFOLIO / 06_Industrial_Digitalization`

---

## At a Glance

| | |
|---|---|
| **Problem** | Technicians searched paper files or waited for the storekeeper to look up a part code, at least ~20 minutes per request. That time counts directly toward machine repair time (MTTR). |
| **Solution** | A photo-backed, bilingual spare-parts catalog with search, filtering, offline access, and an **AI Smart Search** that understands shop-floor language and even a photo of the part or its nameplate. |
| **Result** | Part identification from the technician's own phone in seconds, with no dependency on paper files or on the storekeeper's computer. |

| Metric | Value |
|---|---|
| Active users | 6 maintenance technicians |
| Catalog size | ~500 parts, expandable at any time through in-app entry |
| Classic lookup | < 10 seconds (search or category filter) |
| **AI lookup** | **Describe the part in plain words, or snap a photo/nameplate, and get ranked matching catalog codes** |
| Platforms | iOS and Android |
| Delivery | Designed, built, and deployed solo within a 2-month internship |

---

## Table of Contents

1. [Executive Overview](#executive-overview)
2. [The Problem](#the-problem-a-shop-floor-bottleneck)
3. [The Solution](#the-solution)
4. [Live Demo](#live-demo)
5. [AI Smart Search (New)](#ai-smart-search-new)
6. [Key Features](#key-features)
7. [User Workflow](#user-workflow-step-by-step)
8. [System Architecture](#system-architecture)
9. [Data Schema](#data-schema)
10. [Key Engineering Decisions](#key-engineering-decisions)
11. [Operational Impact](#operational-impact)
12. [Skills Demonstrated](#skills-demonstrated)
13. [Confidentiality Disclaimer](#confidentiality-disclaimer)

---

## Executive Overview

During my 2-month Industrial Maintenance & Automation internship at Edita Food Industries, I independently designed, built, and deployed a mobile Spare-Parts Catalog for maintenance technicians. It replaces paper files and storekeeper lookups with a single searchable, photo-backed, bilingual catalog that works on any phone, including production halls with weak coverage.

After the first release, I extended it with an **AI layer**: technicians can now describe a part in their own words (Arabic or English, slang or workshop terms) or **photograph the part or its nameplate**, and a Gemini-powered backend matches it to the official catalog codes.

> **In one sentence:** I turned a slow, paper-and-person-dependent spare-parts lookup into a mobile, AI-assisted identification system, designed, built, and deployed end to end as a solo intern project.

| | |
|---|---|
| **Role** | Sole designer, developer, and deployer |
| **Duration** | 2-month internship |
| **Domain** | Industrial maintenance, digitalization, CMMS-adjacent tooling, applied AI |
| **Approach** | Low-code 3-tier core + serverless AI layer, rapid iteration with end users |

---

## The Problem: A Shop-Floor Bottleneck

During urgent breakdowns and preventive maintenance, technicians lost valuable time identifying the right spare part and its code. They had two options, both slow:

- Search through paper files by hand, or
- Ask the storekeeper to look it up on his computer, with an answer taking at least ~20 minutes.

On top of the delay:

- Specifications, models, and references were scattered across files and individuals.
- Without a visual reference, there was a real risk of installing the wrong part.
- **Technicians rarely remember official names.** They say "the small blue sensor" or "the throttle thing", and keyword search fails on that language.

Because this waiting happens while the machine is down, those minutes are part of **Mean Time To Repair (MTTR)**.

---

## The Solution

A mobile-first catalog built around one goal: get a technician from "what part do I need?" to a verified answer in seconds, on the shop floor, with one hand.

Two complementary ways to find a part:

1. **Classic catalog:** photo card grid, search, and category filters for technicians who know what they are looking for.
2. **AI Smart Search:** for technicians who do *not* know the code or official name. They describe it or photograph it, and the AI does the matching.

---

## Live Demo

Short walkthrough: search → open item → verify photo → add / edit a part.

[Open the demo video directly](https://github.com/Ahmedmosaafan/MY-PORTFOLIO/raw/main/06_Industrial_Digitalization/assets/spare_parts_app_demo.mp4)

---

## AI Smart Search (New)

### 1. Semantic Text Search

Technicians type a description the way they actually talk: plain Arabic or English, slang, or workshop shorthand. A Google Apps Script backend sends the query to the **Gemini API** (`gemini-3.5-flash-lite`), which interprets the *intent* and matches it against the official catalog `Code` values. It returns matching or **alternative** codes, **ranked from closest to furthest match**.

### 2. Multimodal Search (Vision + Text)

An `Image` column added to the `AI_Chat` table lets the technician:

- photograph the **part itself**, or
- photograph its **metal nameplate / label** (for example, a DATALOGIC sensor), straight from the phone camera inside AppSheet, or
- **combine** a photo with a text description for a better match.

The Apps Script reads the image from Google Drive, converts it to **Base64** (`inline_data`), and sends it to Gemini. Gemini reads model numbers, brands, and specifications off the image and maps them to the matching catalog code.

### AI Search Flow

```
 Technician                AppSheet                 Apps Script               Gemini API
     │                         │                         │                        │
     │  text and/or photo      │                         │                        │
     │────────────────────────▶│  new row in AI_Chat     │                        │
     │                         │────────────────────────▶│                        │
     │                         │                         │ read image from Drive  │
     │                         │                         │ → Base64 inline_data   │
     │                         │                         │───────────────────────▶│
     │                         │                         │   read brand / model / │
     │                         │                         │   specs, match catalog │
     │                         │                         │◀───────────────────────│
     │                         │  ranked matching codes  │                        │
     │   AI-matched part cards │◀────────────────────────│                        │
     │◀────────────────────────│                         │                        │
```

---

## Key Features

| Feature | What it does | Why it matters |
|---|---|---|
| **AI Semantic Search** | Understands plain, slang, or shop-floor descriptions (AR/EN) and returns official codes ranked by closeness | Finds parts even when the technician doesn't know the official name |
| **Photo & Nameplate Search** | Camera capture of the part or its label; Gemini Vision reads brand, model, and specs and maps them to a catalog code | Identifies a part from what the technician is holding |
| **Text + Photo Fusion** | Combine a description and an image in one query | Higher-quality matches on ambiguous parts |
| **Live Search Status** | An in-form status field shows progress while the AI works | Clear feedback, no guessing |
| Fast Catalog Lookup (< 10 seconds) | Instant search and filtering by name, description, or category (Sensors, Pneumatics, Temperature Controllers, Valves, Motors, PLC Modules) | Removes the ~20-minute wait for a part code |
| Visual Verification | A reference photo is attached to every component | Prevents wrong-part selection and installation errors |
| Bilingual Records (EN / AR) | Every field labeled in both languages; each part has English and Arabic names | Usable by the whole maintenance crew |
| Field Data Entry | Quick-add via the **+** button, with real-time cloud sync | The catalog keeps growing without a separate admin step |
| In-App Editing | Any field can be corrected from the detail screen, including retaking the photo | Errors fixed at the source |
| Source Traceability | Each record stores the manufacturer catalog file and page | Every entry can be audited |
| Mandatory-Field Validation | Item Code and Image required before saving | Prevents incomplete, unverifiable entries |
| Offline Caching | Part photos and details cached for weak-signal areas | Reliable inside production halls |

---

## User Workflow (Step by Step)

### Part A: AI Smart Search by Text or Photo

<table>
<tr>
<td align="center" valign="top"><img src="assets/ai_1_catalog_marked.png" alt="Catalog with the AI Smart Search tab highlighted" width="175"><br><sub><b>1. Open AI Smart Search</b></sub></td>
<td align="center" valign="top"><img src="assets/ai_2_form_marked.png" alt="AI search form" width="175"><br><sub><b>2. Describe or photograph</b></sub></td>
<td align="center" valign="top"><img src="assets/ai_3_photo_source_marked.png" alt="Photo source selection" width="175"><br><sub><b>3. Choose photo source</b></sub></td>
<td align="center" valign="top"><img src="assets/ai_4_photo_added_marked.png" alt="Photo added, ready to search" width="175"><br><sub><b>4. Review and Save</b></sub></td>
<td align="center" valign="top"><img src="assets/ai_5_results_marked.png" alt="AI-matched result" width="175"><br><sub><b>5. Open the match</b></sub></td>
</tr>
</table>

1. **Open AI Smart Search.** From the main catalog grid, tap the **AI Smart Search** tab (Arabic label *بحث ذكي*) in the bottom navigation. The **+** button stays available for adding new parts.
2. **Describe the part or take a photo.** Type a description in plain shop-floor words (AR or EN), or tap the camera icon to photograph the part or its nameplate. A **Status** field shows live progress while the AI searches.
3. **Choose the photo source.** Take a new photo on the spot, or pick an existing one from the phone.
4. **Review the photo and search.** The photo can be removed or retaken. The text box is optional, and adding a description improves the match. Tap **Save** to submit the query to the AI backend.
5. **Open the AI-matched part.** Matching parts appear as cards. If the result has not appeared yet, tap **Refresh**. Tapping a card opens the full item detail, where the technician verifies photo, description, and source page.

*Part identifiers and labels in the screenshots are redacted for confidentiality.*

### Part B: Classic Catalog Workflow

<table>
<tr>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/Ahmedmosaafan/MY-PORTFOLIO/main/06_Industrial_Digitalization/assets/spare_parts_catalog_marked.png" alt="Main catalog grid" width="210"><br><sub><b>1. Browse and filter</b></sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/Ahmedmosaafan/MY-PORTFOLIO/main/06_Industrial_Digitalization/assets/item_details_marked_.png" alt="Item detail view" width="210"><br><sub><b>2. Verify the part</b></sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/Ahmedmosaafan/MY-PORTFOLIO/main/06_Industrial_Digitalization/assets/add_form_marked.png" alt="Add new item form" width="210"><br><sub><b>3. Add from the field</b></sub></td>
<td align="center" valign="top"><img src="https://raw.githubusercontent.com/Ahmedmosaafan/MY-PORTFOLIO/main/06_Industrial_Digitalization/assets/edit_form_marked.png" alt="Edit item form" width="210"><br><sub><b>4. Edit or correct</b></sub></td>
</tr>
</table>

1. **Browse, search & filter the catalog.** Every component appears as a photo card, so parts are recognized at a glance. Use the search icon or filter by category. The highlighted **+** button opens the quick-add workflow.
2. **Open the item detail view and verify the part.** See the reference photo, English and Arabic name, item code, technical description, category, and source catalog page. Authorized users can edit any field via the highlighted button. *(Identifiers redacted for confidentiality.)*
3. **Add a new part from the field.** Tap **+** to open a streamlined form. Item Code and Image are mandatory. The camera button captures the photo on the spot, and Save syncs the record to the cloud so every technician sees it.
4. **Edit or correct an existing part.** The edit action reopens the same form pre-filled. Amend any field, remove or retake the photo, and Save applies the changes across the shared catalog.


### Workflow at a Glance

```
 Breakdown / PM task
        │
        ▼
 Know the part?
   ├── Yes ──▶ Search / filter by category ──┐
   │                                          ▼
   └── No ───▶ AI Smart Search ─────▶ Open item detail
               (describe it or                 │
                photo of part/nameplate)       ▼
                                      Verify photo + description
                                      + source page
                                               │
                         Part missing /        ▼
                         data wrong?    Retrieve & install the correct part
                  ┌────────────────────┐
                  │ "+" add or edit    │
                  │ entry (auto-synced)│
                  └────────────────────┘
```

---

## System Architecture

A clean 3-tier core, maintainable by plant personnel, plus a serverless AI layer.

| Tier | Layer | Technology | Responsibility |
|---|---|---|---|
| 1 | Presentation / Mobile UI | Google AppSheet (iOS/Android) | Search, filtering, detail views, add/edit forms, camera capture, offline cache, AI search form and results |
| 2 | Database Engine | Google Sheets (structured tables: `Spare_Parts`, `AI_Chat`) | Part records, AI queries, and results |
| 3 | Asset Storage | Google Drive (indexed image repository) | Component reference photos and AI-query photos |
| **AI** | **Intelligence Layer** | **Google Apps Script + Gemini API (`gemini-3.5-flash-lite`)** | **Reads text/photos, calls Gemini (text + vision), matches against catalog `Code`, returns ranked results** |

```
┌─────────────────────────────────────────────────────────────┐
│  TIER 1: PRESENTATION  ·  Google AppSheet (iOS / Android)   │
│  Search · Filter · Detail · Add/Edit · Camera · Offline     │
│  AI Smart Search form + results                             │
└───────────────┬─────────────────────────────┬───────────────┘
                │ real-time sync              │ AI query (text / photo)
                ▼                             ▼
┌───────────────────────────┐   ┌─────────────────────────────┐
│ TIER 2: DATABASE          │   │ AI LAYER                    │
│ Google Sheets             │◀──│ Apps Script ⇄ Gemini API    │
│ Spare_Parts · AI_Chat     │   │ Text + Vision matching      │
└───────────────┬───────────┘   └──────────────┬──────────────┘
                │ Image reference               │ reads image
                ▼                               ▼
┌─────────────────────────────────────────────────────────────┐
│  TIER 3: ASSET STORAGE  ·  Google Drive (image repository)  │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Schema

### `Spare_Parts` (catalog table)

| Field | Type | Description |
|---|---|---|
| **[PK] Item_Code** (req.) | Text | Unique part identifier |
| Part_Name_EN | Text | English component name |
| Part_Name_AR | Text | Arabic component name |
| Part_Description_EN | Text | Technical description / manufacturer part no. |
| Category_Type | Enum | Sensors, Pneumatics, Temp. Controllers, Valves, Motors, PLC Modules |
| Source_File_Page | Text | Origin catalog file and page |
| Image (req.) | Image | Link to Google Drive file |

### `AI_Chat` (AI query table)

| Field | Type | Description |
|---|---|---|
| ID | Text | Unique row identifier |
| Question | Text (optional) | Free-text description of the part, AR or EN |
| Image | Image (optional) | Photo of the part or its nameplate, stored in Google Drive |
| Status | Text | Live progress shown to the user while the AI searches |
| AI_Codes | Text | Ranked matching catalog codes returned by the AI |

Field names reflect the real schema. All values in this repository are sanitized placeholders.

---

## Key Engineering Decisions

1. **Offline-first catalog.** Production halls are often network dead zones, so part details and photos are cached and changes sync when the connection returns. (The AI search naturally needs connectivity, so the classic catalog remains the fallback.)
2. **Standardized naming taxonomy.** A consistent naming convention and fixed category list keep the same component from appearing under multiple names, keep filtering predictable, and give the AI a clean set of official codes to match against.
3. **Bilingual data model (EN/AR).** Separate English and Arabic fields and bilingual UI labels make searches succeed in either language.
4. **Visual verification as error prevention.** A reference photo on every entry adds a second check against wrong-part selection.
5. **Traceability and data quality by design.** A source field links each entry to manufacturer documentation, and mandatory fields block incomplete records.
6. **Right-sized tooling.** AppSheet + Google Sheets + Google Drive was chosen for fast deployment, cross-platform support, and maintainability by plant staff. The engineering value is in the data model, taxonomy, and workflow design.
7. **Controlled field data entry.** Add, edit, and delete actions are available only to authorized engineers and technicians.
8. **AI grounded in the official catalog.** The model does not invent part numbers. It maps a query to existing catalog `Code` values and returns alternatives ranked by closeness, so every AI result can be opened and verified against the part photo and source page. The AI suggests and the technician confirms.
9. **Multimodal input for real shop-floor conditions.** Technicians often cannot read or type a long model number, and nameplates are often dirty or at odd angles. Letting them photograph the part or its label, alone or with text, removes manual typing from the loop.
10. **Serverless AI integration.** Google Apps Script bridges AppSheet and the Gemini API with no extra server to host or maintain. The image is read from Drive and sent as Base64 `inline_data`. A lightweight `flash-lite` model was chosen to keep responses fast and costs low for a small user base.
11. **Secrets management.** The Gemini API key stays in the Apps Script project's protected properties, never in the sheet, the app, or this repository.
12. **Asynchronous UX with live status.** Because AI calls take a moment, the form shows a live **Status** field and a **Refresh** button, so the user always knows what is happening.

---

## Operational Impact

Part identification sits inside the repair timeline, so every minute spent finding a part code adds to MTTR. This project targets the **Mean Time to Identify (MTTI)** the correct part.

| Before | After |
|---|---|
| Search paper files, or ask the storekeeper | Search the catalog from the technician's own phone |
| Part code retrieval took at least ~20 minutes (approximate) | Catalog lookup in seconds |
| Needed the exact official name or code | **Describe it in plain words, or photograph the part/nameplate, and the AI finds the code** |
| Dependent on file access or the storekeeper's availability | Self-service, available to all 6 technicians at any time |
| No visual confirmation, risk of wrong part | Reference photo on every item and every AI result |
| English-only or paper references | Bilingual EN/AR records and queries |
| Knowledge held by individuals | Shared catalog of ~500 parts that grows with use |

**Outcomes**

- Reduced MTTI and MTTR contribution: identification drops from a ~20+ minute wait to a few seconds. These timings are approximate figures from shop-floor practice, not a formal controlled study.
- Parts can be identified even when the technician has no code and no official name.
- Fewer identification and installation errors through visual verification.
- A living catalog that grows as technicians add and correct parts from the field.
- A practical step toward industrial digitalization and applied AI at the point of work, built with low-cost tooling.

---

## Skills Demonstrated

Industrial Digitalization · Maintenance Engineering · MTTR / MTTI Analysis · Applied AI / LLM Integration · Multimodal (Vision + Text) Prompting · Gemini API · Google Apps Script · Mobile App Development (No-Code) · Relational Data Modeling · Systems Architecture · Bilingual UX for Industrial Environments · Offline-First Design · Data Validation & Traceability · Independent Project Delivery

---

## Confidentiality Disclaimer

This repository is public. All records, part names, item codes, descriptions, and images in the screenshots and examples use sanitized or placeholder data, and identifying codes have been redacted. No real ERP codes, internal inventory quantities, prices, or sensitive warehouse information are included. Catalog size and user count are stated only as general project scale. This case study documents the engineering approach and system design only.

---


<div align="center">

**Ahmed M. Saafan** · Mechatronics Engineer · [GitHub: @Ahmedmosaafan](https://github.com/Ahmedmosaafan)

## 📩 Contact

📧 **Email:** Ahmed.saafan.eng@gmail.com  
🔗 **LinkedIn:** [Ahmed M. Saafan](https://www.linkedin.com/in/ahmed-saafan-a37401320)

[⬆ Back to top](#-industrial-spare-parts-catalog--lookup-system)

</div>
