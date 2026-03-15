
MatchmakerBook includes an iOS Share Extension that allows matchmakers to import resumes directly from other apps such as Mail, WhatsApp, Photos, or Files.

This allows resumes received through messaging apps or email to be quickly imported into the profile creation workflow.

---

## Flow Overview

```text
External App
(WhatsApp / Mail / Photos / Files)
            ↓
        Share Extension
            ↓
      Extract Shared Data
            ↓
        App Group Storage
            ↓
      Deep Link to Main App
            ↓
        Resume Parsing
            ↓
      Parsed Field Review
            ↓
      Prefilled Profile Form
```

---

## Step 1: Share Extension Activation

When a matchmaker receives a resume through another app, they can select the **Share** action and choose the MatchmakerBook extension.

The extension receives the shared content which may include:

- PDF files
- images
- text content

---

## Step 2: Data Extraction

The Share Extension extracts the shared content and prepares it for processing.

Because extensions run in a separate process from the main app, the extracted data must be transferred using a shared container.

---

## Step 3: App Group Transfer

The extension writes the extracted data into a shared container using **App Groups**.

This allows the main app to access the shared data once it launches.

---

## Step 4: Deep Link Routing

After storing the payload, the extension triggers a **deep link** into the main app.

The app's router receives the deep link and navigates to the correct screen in the profile creation workflow.

This routing is handled by the `ResumeImportRouter`.

---

## Step 5: Resume Parsing

Once the app opens, the imported resume content goes through the same parsing pipeline used for scanned resumes.

The matchmaker can review the parsed fields and finalize the candidate profile.

---

## Why This Integration Matters

Matchmakers often receive resumes through messaging apps or email.

The Share Extension removes the need to manually download and re-upload files, allowing resumes to be imported directly into the profile creation workflow.