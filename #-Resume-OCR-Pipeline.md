
One of the core features of MatchmakerBook is the ability to convert a paper resume into structured candidate profile data using OCR and text parsing.

This feature allows matchmakers to quickly create profiles from physical resumes without manually entering large amounts of information.

---

## Pipeline Overview

```text
Camera Scan
    ↓
Vision OCR
    ↓
Raw Text Extraction
    ↓
Resume Parsing
    ↓
Field Mapping
    ↓
Parsed Field Review
    ↓
Prefilled Profile Form
    ↓
Save to Firebase
```

---

## Step 1: Resume Capture

A matchmaker scans a physical resume using the device camera.

The captured image is passed to Apple's Vision framework for optical character recognition.

---

## Step 2: Vision OCR

The Vision framework extracts text from the scanned resume image.

This produces a block of raw text that may contain information such as:

- name
- age
- height
- city
- education
- references
- personal background

Because resumes are unstructured, the text must be processed further before it can populate structured fields.

---

## Step 3: Resume Parsing

The parsing layer analyzes the extracted text and attempts to identify candidate attributes.

Examples of parsed fields include:

- Name
- Age
- Height
- Location
- School / Seminary
- References
- Additional profile details

This parsing logic is intentionally separated from the UI layer so the extracted data can be validated before being saved.

---

## Step 4: Parsed Field Review

Before saving the data, the matchmaker is shown a review screen that displays the parsed fields.

This allows the user to:

- confirm correct values
- edit incorrect fields
- add missing information

This step is important because resumes are inconsistent in structure.

---

## Step 5: Prefilled Profile Form

Once the parsed data is confirmed, the profile creation form is automatically prefilled.

The matchmaker can then finalize the profile and save it to the database.

---

## Why This Pipeline Matters

Matchmakers often receive large volumes of resumes in different formats.

The OCR pipeline significantly reduces manual data entry by transforming unstructured resume text into structured candidate profiles.

This improves workflow efficiency and allows matchmakers to quickly build searchable candidate databases.