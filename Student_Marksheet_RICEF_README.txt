
Project: Student Marksheet Mini Project
======================================

Overview
--------
Generates student marksheets using ABAP and SAP SmartForms. Reads student header and marks from custom tables, computes grades, totals, average and percentage, and renders a styled SmartForm with watermark, footer, and signature. Output is via SAP print preview / spool (no PDF export).

RICEF Breakdown
---------------
Reports
- ZPRINT_MARKSHEET
  - Purpose: Main driver report. Selects student header and marks, computes per-subject grades, totals, average and percentage, builds display table (ZMARKS_DISP), and calls SmartForm ZSTUDENT_MARKSHEET.
  - Key logic: grade calculation, aggregation, LV_RESULT determination, LV_ISSUE_DATE formatting, passes data to SmartForm FM.

Interfaces
- SmartForm interface (ZSTUDENT_MARKSHEET FM)
  - Table parameter: IT_MARKS  → Type = ZTT_MARKS_DISP
  - Import parameters: WA_HEADER TYPE ZSTUDENT_SP; LV_TOTAL TYPE I; LV_AVG TYPE P DECIMALS 2; LV_PERCENT TYPE P DECIMALS 2; LV_RESULT TYPE CHAR10; LV_ISSUE_DATE TYPE CHAR20
  - Note: Re-generate FM after SmartForm activation (SSF_FUNCTION_MODULE_NAME).

Conversions
- No external file imports/exports implemented.
- Internal formatting: numeric to formatted char for LV_ISSUE_DATE; percentage computed as P with 2 decimals.

Enhancements
- Defensive logic: graceful handling for missing student / missing marks.
- Recommend TRY/CATCH around SmartForm call during testing.
- Modular grade logic for future configurable thresholds.

Forms
- SmartForm: ZSTUDENT_MARKSHEET
  - Layout windows: HEADER, BACKGROUND (watermark), STUDENT, MARKS (table), FOOTER
  - Work area for table: WA_MARK TYPE ZMARKS_DISP
  - Style assigned: ZMARKSHEET_STYLE (paragraph tags: PH, PS, PM, TD, TB, TN; P_WATERMARK; char formats: C_PASS, C_FAIL)
  - SE78 graphics (optional): Z_SCHOOL_LOGO, Z_WATERMARK, Z_SIGNATURE

DDIC Objects (required)
- ZMARKS_DISP — Structure
  - SUBJECT    CHAR40
  - MARKS      I or DEC(3)
  - GRADE      CHAR2

- ZTT_MARKS_DISP — Table type
  - Standard table of ZMARKS_DISP

Custom tables used (source data)
- ZSTUDENT_SP — student header / master
  Recommended fields:
  - STUDENT_ID   CHAR10  (PK)
  - NAME         CHAR60
  - CLASS        CHAR10
  - DOB          DATS
  - SESSION      CHAR9
  - SCHOOL       CHAR80

- ZMARKS_SP — marks detail (one row per student per subject)
  Recommended fields:
  - STUDENT_ID   CHAR10  (FK → ZSTUDENT_SP-STUDENT_ID)
  - SUBJECT_ID   CHAR10
  - SUBJECT      CHAR40
  - MARKS        I or DEC(3)
  - MAX_MARKS    I (optional; default 100)
  - EXAM_TYPE    CHAR10 (optional)
  - GRADE        CHAR2  (optional)

Example SELECTs (report)
- Fetch student header:
  SELECT SINGLE * FROM zstudent_sp INTO wa_header WHERE student_id = p_sid.

- Fetch marks:
  SELECT * FROM zmarks_sp INTO TABLE it_marks WHERE student_id = p_sid.

Activation & Deployment Steps
-----------------------------
1. Create and activate DDIC objects: ZMARKS_DISP, ZTT_MARKS_DISP, ZSTUDENT_SP, ZMARKS_SP.
2. Create SmartStyle ZMARKSHEET_STYLE and paragraph/character formats (PH, PS, PM, TD, TB, TN, P_WATERMARK, C_PASS, C_FAIL).
3. Create/activate SmartForm ZSTUDENT_MARKSHEET:
   - Set Form Attributes → Style = ZMARKSHEET_STYLE.
   - Form Interface → Tables: IT_MARKS = ZTT_MARKS_DISP.
   - Form Interface → Imports: WA_HEADER, LV_TOTAL, LV_AVG, LV_PERCENT, LV_RESULT, LV_ISSUE_DATE.
   - Global Data: WA_MARK TYPE ZMARKS_DISP.
   - Layout: configure BACKGROUND (watermark), MARKS table (IT_MARKS/WA_MARK), FOOTER (issue date + signature).
   - Activate SmartForm and regenerate FM (SSF_FUNCTION_MODULE_NAME).
4. Activate ABAP program ZPRINT_MARKSHEET (ensure formname matches SmartForm).
5. Upload graphics to SE78: Z_SCHOOL_LOGO, Z_WATERMARK, Z_SIGNATURE (if used).
6. Transport all objects together to QA/Prod as required.

Test Cases (minimum)
--------------------
- Normal case: valid student with marks → preview shows header, table, totals, percentage, pass, watermark, footer signature.
- No marks: student exists but no marks rows → program shows “No marks found”.
- Fail case: failing marks → Result = Fail and C_FAIL formatting applied.
- Long subject names: verify wrapping/truncation behavior.
- Multi-page output: verify BACKGROUND and FOOTER render on each page.

Known Limitations
-----------------
- No PDF export implemented; output via print preview/spool only.
- Watermark translucency depends on renderer; use pre-faded graphic in SE78 for consistent results.
- Server-side printing requires SPAD configuration (BASIS) — not part of this project.

Object List for Transport
-------------------------
- ZPRINT_MARKSHEET (Program)
- ZSTUDENT_MARKSHEET (SmartForm)
- ZMARKSHEET_STYLE (SmartStyle)
- ZMARKS_DISP (DDIC structure)
- ZTT_MARKS_DISP (DDIC table type)
- ZSTUDENT_SP, ZMARKS_SP (source tables)
- SE78 graphics: Z_SCHOOL_LOGO, Z_WATERMARK, Z_SIGNATURE (if used)

Handover Notes
--------------
- After import, re-activate SmartForm and re-run SSF_FUNCTION_MODULE_NAME to regenerate FM before running report.
- Provide a sample student id to QA.
- If spool/printer issues occur, coordinate with BASIS for SPAD device creation and permissions.

Contact / Maintainer
--------------------
Praveen Kumar V



--- End of file ---
