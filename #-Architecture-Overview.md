# Architecture Overview

MatchmakerBook is part of a broader matchmaking platform designed to help professional matchmakers manage candidate profiles and reduce manual data entry.

The system combines an iOS application, Firebase backend services, and external data ingestion pipelines to convert resumes and candidate information into structured, searchable profiles.

---

## High Level System Flow

```text
iOS App
   ↓
Data Ingestion Layer
   ↓
Parsing & Normalization
   ↓
Firebase Realtime Database
   ↓
Profile Search & Matchmaking Tools
```

---

## Main System Components

### iOS App

The MatchmakerBook iOS application is the primary interface used by professional matchmakers. It allows users to:

- create and edit candidate profiles
- scan paper resumes using the device camera
- import resumes through the Share Extension
- search and filter large candidate datasets
- contact references directly from the app

The app is built with UIKit and integrates with Firebase Realtime Database for profile storage and synchronization.

---

### Data Ingestion Layer

Candidate information enters the system through multiple ingestion workflows:

- paper resume scanning
- digital resume import through the iOS Share Extension
- candidate details imported from the Contacts app
- externally prepared profile data synced into Firebase

These workflows allow matchmakers to convert real-world input sources into structured data inside the app.

---

### Parsing & Normalization

After resume or profile data is captured, the system extracts and structures relevant candidate attributes such as:

- name
- age
- height
- location
- education
- references
- other searchable profile details

This layer transforms unstructured or semi-structured data into normalized fields that can populate profile models and be searched consistently.

---

### Firebase Realtime Database

Firebase Realtime Database acts as the central storage and synchronization layer for candidate profiles.

It supports:

- persistent profile storage
- real-time synchronization across workflows
- a shared backend for multiple data ingestion sources
- efficient retrieval of candidate data for search and display

---

### Profile Search & Matchmaking Tools

Once candidate information has been structured and stored, matchmakers can use the app to:

- browse candidate profiles
- search and filter profiles
- review candidate details
- send profiles by text or email
- tap to call references directly

This turns the app into a practical daily tool for matchmakers rather than just a data-entry interface.

---

## Architectural Goals

The system architecture is designed to:

- reduce manual data entry
- support multiple profile ingestion workflows
- standardize candidate data across different sources
- make candidate profiles searchable and easy to review
- support real-world communication workflows for matchmakers

---

## Why This Architecture Matters

Professional matchmakers often receive candidate information in inconsistent formats such as paper resumes, shared files, text messages, and externally prepared submissions.

MatchmakerBook is designed to unify those inputs into a single structured system that supports profile creation, review, search, and communication.

This makes the app more than a simple CRUD interface — it functions as the iOS client for a broader candidate data pipeline.