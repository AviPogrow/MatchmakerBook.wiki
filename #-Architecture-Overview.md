

MatchmakerBook is part of a broader matchmaking platform that helps professional matchmakers manage candidate profiles and reduce manual data entry.

The system supports multiple profile ingestion workflows and delivers structured candidate data into the iOS app for profile review, search, and communication.

---

## Platform Overview

The platform has two primary profile ingestion paths:

1. **Direct resume intake**
   - Paper resumes scanned in the app
   - Digital resumes imported through the Share Extension
   - Candidate details imported from the iOS Contacts app

2. **Client profile pipeline**
   - A single or advocate submits profile information through a web portal
   - An account manager reviews and refines the data in Google Sheets
   - Finalized data is synced into Firebase
   - The iOS app displays these profiles in a read-only client module

---

## High-Level Architecture

```text
                          Matchmaker Platform

Direct Resume Intake
Paper Resume / Share Extension / Contacts
                    ↓
        OCR / Extraction / Parsing
                    ↓
          Structured Profile Data
                    ↓
                Firebase
                    ↓
          Editable Profile Workflows
                    ↓
            Search & Profile UI


Client Profile Pipeline
Web Portal → Google Sheets → Firebase → Read-Only Client Profiles
```

---

## Main System Components

### iOS App
The iOS app is the primary tool used by matchmakers. It supports profile creation, editing, search, and communication workflows.

Key responsibilities:
- importing candidate data from multiple sources
- reviewing parsed data before saving
- editing and managing candidate profiles
- searching across profiles
- sending profiles by text or email
- calling references directly from the app

### Resume Intake Layer
This layer handles candidate data coming from:
- camera-based paper resume scans
- Share Extension imports from external apps
- iOS Contacts imports

Its role is to convert incoming raw data into structured profile fields.

### Parsing Layer
The parsing layer transforms extracted text into candidate attributes such as:
- name
- age
- height
- location
- school / seminary
- references
- other searchable profile fields

This layer is intentionally separated from the UI so parsed data can be reviewed before it is committed to the database.

### Firebase Realtime Database
Firebase acts as the central storage and synchronization layer for profile data.

It supports:
- persistence of candidate profiles
- synchronization across app sessions
- distribution of finalized profile data into the app

### Client Profile Module
This is a separate read-only module that displays profiles coming from the external client data pipeline.

These profiles are prepared outside the app and synced into Firebase after operational review.

The module gives matchmakers access to hundreds of ready-made profiles and supports quick actions such as:
- send via text
- send via email
- tap to call references

---

## Architectural Themes

A few important architectural ideas shape the system:

- **Multiple ingestion pipelines** feed a shared candidate profile model
- **Parsing is separated from UI**, so extracted data can be reviewed before save
- **Firebase acts as a central sync layer** across workflows
- The iOS app supports both **editable workflows** and **read-only consumption workflows**
- Platform integrations such as **Share Extensions, App Groups, deep linking, OCR, and Contacts** are used to reduce manual data entry

---

## Why This Architecture Matters

Professional matchmakers often receive candidate information in inconsistent formats.  
The architecture of MatchmakerBook is designed to turn those real-world inputs into structured, searchable profile data while keeping the workflow fast and practical for daily use.

This makes the app more than a simple CRUD interface — it functions as the mobile client for a broader profile ingestion and distribution system.