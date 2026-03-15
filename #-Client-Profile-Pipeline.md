
In addition to direct resume imports, MatchmakerBook also supports a workflow where candidate profiles are created outside the app and delivered into the system through an operational pipeline.

This allows matchmakers to access hundreds of pre-built profiles that have already been reviewed and refined.

---

## Pipeline Overview

```text
Single / Advocate
        ↓
Web Portal Entry
        ↓
Google Sheets
(Account Manager Review)
        ↓
Data Refinement
        ↓
Firebase Sync
        ↓
Read-Only Client Profiles in iOS App
        ↓
Matchmaker Actions
(Text / Email / Call References)
```

---

## Step 1: Profile Submission

A single candidate or an advocate submits candidate information through a web portal.

The submitted information may include:

- personal background
- education
- location
- references
- resume details

---

## Step 2: Operational Review

The submitted information is collected in Google Sheets, where an account manager reviews and refines the profile data.

This step helps ensure that profiles are accurate, consistent, and formatted correctly before entering the main system.

---

## Step 3: Data Refinement

During the review process, the account manager may:

- clean up inconsistent data
- standardize fields
- add missing information
- verify references

This improves the quality of the candidate data before it becomes searchable in the system.

---

## Step 4: Firebase Synchronization

Once the profile data is finalized, it is synchronized into Firebase Realtime Database.

Firebase acts as the central storage layer used by the iOS application.

---

## Step 5: Read-Only Client Profiles

The iOS app includes a dedicated read-only module that displays these profiles.

Matchmakers can browse these profiles without editing them.

---

## Matchmaker Actions

From the client profile screen, matchmakers can:

- send profiles via text message
- send profiles via email
- tap to call references

This allows matchmakers to quickly communicate candidate information without manual copying or lookup.

---

## Why This Pipeline Matters

This workflow gives matchmakers access to a large set of ready-made candidate profiles without requiring manual data entry inside the app.

It also separates data preparation from profile consumption, allowing operational teams to maintain data quality while matchmakers focus on matching candidates.