# Resume OCR Pipeline

One of the core features of MatchmakerBook is the ability to convert a paper resume into structured candidate profile data using OCR and text parsing.

This allows matchmakers to create profiles from physical resumes without manually entering large amounts of information.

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

The captured image is then passed into Apple’s Vision framework for optical character recognition.

---

## Step 2: Vision OCR

The Vision framework extracts text from the scanned resume image.

This produces a block of raw text that may contain candidate information such as:

- name
- age
- height
- city
- education
- references
- personal background

Because resumes are often inconsistent in format, the extracted text must be processed further before it can populate structured fields.

---

## Step 3: Resume Parsing

After OCR, the raw text is passed into a parsing layer that attempts to identify candidate attributes.

Examples of parsed fields include:

- Name
- Age
- Height
- Location
- School / Seminary
- References
- Additional profile details

This parsing logic is intentionally separated from the UI so extracted data can be validated before being committed to the database.

---

## Step 4: Field Mapping

Once candidate attributes are identified, the system maps the parsed values into the corresponding profile fields used by the app.

This creates a structured representation of the candidate that can be reviewed and edited before saving.

---

## Step 5: Parsed Field Review

Before saving the profile, the matchmaker is shown a review screen that displays the parsed fields.

This step allows the user to:

- confirm correct values
- edit incorrect fields
- fill in missing information

This is important because resumes are unstructured and OCR results are not always perfect.

---

## Step 6: Prefilled Profile Form

Once the parsed data is confirmed, the profile creation form is automatically prefilled.

The matchmaker can then finalize the profile and save it to Firebase.

---

## Why This Pipeline Matters

Matchmakers often receive large volumes of resumes in physical form.

The OCR pipeline reduces manual data entry by transforming unstructured resume text into structured candidate profiles that can be searched, edited, and shared inside the app.

This improves workflow efficiency and helps matchmakers build candidate databases more quickly.