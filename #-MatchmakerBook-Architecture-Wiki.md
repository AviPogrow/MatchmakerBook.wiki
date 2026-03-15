
This wiki documents the architecture and key workflows of the MatchmakerBook platform.

The system is designed to help professional matchmakers convert resumes and candidate information into structured, searchable profiles while minimizing manual data entry.

---

# Architecture Pages

## System Architecture

- [Architecture Overview](Architecture-Overview)

Explains the overall system structure including the iOS app, Firebase backend, and external data pipelines.

---

## Data Ingestion Pipelines

- [Resume OCR Pipeline](Resume-OCR-Pipeline)

Describes how scanned paper resumes are converted into structured profile data using Vision OCR and text parsing.

- [Share Extension Flow](Share-Extension-Flow)

Explains how resumes can be imported directly from other apps using an iOS Share Extension, App Groups, and deep linking.

---

## Additional Pipelines

Additional workflows will be documented here:

- Client Profile Pipeline (Web Portal → Google Sheets → Firebase)
- Autosave & Profile Editing Architecture