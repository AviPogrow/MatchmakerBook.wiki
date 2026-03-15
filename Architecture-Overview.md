# Architecture Overview

MatchmakerBook is part of a broader matchmaking platform designed to help professional matchmakers manage candidate profiles and reduce manual data entry.

The system combines an iOS application, Firebase backend services, and external data ingestion pipelines to convert resumes and candidate information into structured, searchable profiles.

---

## High-Level Architecture

The platform consists of several core layers:

iOS Application  
↓  
Data Ingestion Layer  
↓  
Parsing & Normalization  
↓  
Firebase Realtime Database  
↓  
Profile Search & Matchmaking Tools

---

## Main System Components

### iOS App

The MatchmakerBook iOS application is the primary interface used by professional matchmakers. It allows users to:

• Create and edit candidate profiles  
• Scan paper resumes using the device camera  
• Import resumes through the Share Extension  
• Search and filter large candidate datasets  
• Contact references directly from the app  

The app is built using UIKit and integrates with Firebase Realtime Database for data synchronization.

---

### Resume Intake Layer

Candidate information enters the system through multiple ingestion workflows:

• Camera scanning of physical resumes  
• Importing files from other apps via Share Extension  
• Structured data imported from external pipelines  

These workflows convert raw resume information into a standardized profile format.

---

### Parsing Layer

After resume data is captured, the system extracts and structures relevant candidate attributes such as:

• Name  
• Age  
• Height  
• Location  
• Education  
• References  

The parsing layer converts unstructured text into structured data fields that populate the candidate profile.

---

### Firebase Realtime Database

All candidate profiles are stored and synchronized through Firebase Realtime Database.

This allows:

• Real-time updates across devices  
• Efficient querying and filtering  
• Scalable storage for large candidate datasets  

---

## System Goals

The architecture is designed to:

• Minimize manual data entry for matchmakers  
• Standardize candidate information  
• Enable fast search and filtering of profiles  
• Integrate multiple resume ingestion workflows into a single system